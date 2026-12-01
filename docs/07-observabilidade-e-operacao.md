# 07 — Observabilidade e operação

## 1. O que existe

No ambiente de testes, a visibilidade vem das fontes nativas do Kubernetes, do Argo CD e do n8n:

| Fonte | O que mostra | Como consultar |
|---|---|---|
| Argo CD | estado de sync e saúde de cada recurso do chart (Synced, OutOfSync, Healthy, Degraded) | `kubectl get application` ou UI por port-forward |
| Readiness probe do main | se o editor está pronto para receber tráfego | status do pod |
| Histórico do CronJob | 3 últimos jobs de backup com sucesso e 3 com falha | `kubectl get jobs` no namespace |
| Logs dos pods | main, webhook, worker, controllers | `kubectl logs` por label (`role=main`, `role=worker`) |
| Eventos do Karpenter | criação, consolidação e interrupção de nós Spot | `kubectl get nodeclaim`, logs do controller |
| Execuções do n8n | sucesso e falha de cada fluxo | interface do n8n |

Para um laboratório, essas fontes bastaram; o resumo técnico registrou a stack dedicada (Prometheus e Grafana ou
CloudWatch, com coleta de logs) como camada de produção. Na instância de produção, logs em destino durável e
alarmes fazem parte do endurecimento aplicado ([10](10-auditoria-e-custos.md)).

## 2. Runbooks

### 2.1 Deploy de qualquer mudança

1. Editar o chart ou o `values.yaml`.
2. Commit e push na `main`.
3. O Argo CD sincroniza em cerca de 30 s; não há sync manual.
4. Se for preciso forçar, um patch na Application dispara a operação de sync.

### 2.2 Atualizar o n8n

1. Dump manual do banco (obrigatório).
2. Trocar a tag no `values.yaml` e fazer push.
3. Acompanhar `kubectl rollout status` do main e conferir os pods.
4. Rollback: `git revert` do commit e push.

Regra de migração: mesma série pode ir direto; entre versões major com dados, em etapas.

### 2.3 Backup e restauração

| Situação | Ação |
|---|---|
| Backup sob demanda | criar um Job a partir do CronJob e acompanhar o log |
| Backup rápido sem o CronJob | `pg_dump` executado dentro do pod do PostgreSQL, saída redirecionada para arquivo local |
| Restaurar | baixar o dump do bucket e aplicar com `psql` dentro do pod do PostgreSQL |
| Conferir a rotina | listar CronJobs e Jobs; conferir o Secret de backup |

### 2.4 Desligar e religar

| Passo | Desligar | Religar |
|---|---|---|
| 1 | node group on-demand para mínimo 0 e desejado 0 | node group para mínimo 1 e desejado 1; aguardar o nó ficar `Ready` (cerca de 3 min) |
| 2 | — | conferir a AZ do nó |
| 3 | — | se o nó estiver em outra AZ, conferir a AZ do volume do PostgreSQL |
| 4 | — | AZ igual: forçar sync no Argo CD. AZ diferente: recriar o PVC na AZ do nó e restaurar o último dump |
| 5 | — | aguardar todos os pods `1/1 Running` e testar o acesso ao editor |

O Spot não precisa de passo próprio: quando o worker volta a existir, o Karpenter cria o nó; quando some, a
consolidação remove o nó em 5 minutos.

### 2.5 Recriar o cluster

`terraform destroy` remove EKS e VPC. `terraform apply` + os dois scripts de bootstrap + os Secrets + os CNAMEs
(o hostname do NLB muda) refazem o ambiente. Ver a ordem em [05 §9](05-infraestrutura-e-deploy.md).

## 3. Diagnóstico rápido

| Sintoma | Primeira verificação | Causa mais provável |
|---|---|---|
| Pod em CrashLoopBackOff | `describe` e `logs` do pod | variável ou Secret ausente; banco ainda subindo |
| Ingress não responde | ingresses do namespace e listeners do NLB | NLB recriado sem atualizar o DNS |
| Certificado não emite | `describe certificate`, logs do cert-manager | DNS ainda não aponta para o NLB; HTTP-01 sem caminho |
| HTTP 403 em tudo | IP de origem nos logs do ingress-nginx | Proxy Protocol desligado em um dos lados; o nginx vê o IP do NLB |
| Worker não sobe | `get nodeclaim`, `describe nodeclaim` | sem capacidade Spot nos tipos aceitos; limite do NodePool; papel do nó errado no EC2NodeClass |
| Argo CD "Degraded" logo após deploy | status do Deployment do worker | Karpenter ainda provisionando; margem de 900 s |
| Sync falha com "no matches for kind" | CRDs instalados | Application aplicada antes do Karpenter |
| PVC do Postgres em Pending | StorageClass e add-on do EBS CSI | StorageClass ausente ou provisionador legado |
| DNS não resolve | consulta DNS ao domínio | CNAME apontando para um NLB que não existe mais |
| Backup não roda | CronJobs, Jobs e Secret de backup | Secret ausente ou credencial sem permissão |

Observação para quem opera de Windows com Git Bash: comandos `kubectl exec` com caminhos absolutos precisam de
`MSYS_NO_PATHCONV=1`, senão o shell reescreve o caminho.

## 4. Rotina

| Frequência | O quê |
|---|---|
| Diária, automática | dump do banco às 03:00 UTC, limpeza dos dumps além dos 30 últimos |
| A cada push | sync do Argo CD |
| Contínua, automática | consolidação e troca de nós Spot pelo Karpenter |
| Antes de cada atualização | dump manual |
| Quando o ambiente não está em uso | node group on-demand a zero |
