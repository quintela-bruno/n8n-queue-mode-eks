# 09 — Decisões e aprendizados

## 1. Evolução por fases

O ambiente de testes foi construído em março de 2026, a maior parte em dois dias de trabalho intenso, com o Claude
Code como par de programação.

| Quando | Fase | O que aconteceu |
|---|---|---|
| primeiro dia de trabalho | Fase 1 — estrutura | Terraform da VPC e do EKS com um node group `t3.xlarge`; chart Helm com todos os manifestos; Application do Argo CD; segredos lidos de Kubernetes Secrets via `secretKeyRef` |
| primeiro dia de trabalho | Fase 1 — persistência | armazenamento persistente do PostgreSQL: StorageClass do EBS CSI, `PGDATA` em subdiretório |
| primeiro dia de trabalho | Fase 1 — marco | "projeto 100% funcional, MCP funcionando" |
| segundo dia de trabalho | Fase 1 — endurecimento | `nodeAffinity` do PostgreSQL na AZ do volume; `N8N_TRUST_PROXY`; n8n 2.10.4; CronJob de backup para S3; allowlist no editor; ingress dedicado para MCP com a faixa da Anthropic |
| segundo dia de trabalho | fechamento da fase 1 | registro do plano da fase 2: Karpenter, NodePool Spot, workers para lá, on-demand só com o que é crítico |
| segundo dia de trabalho | Fase 2 — Spot | IRSA para EBS CSI e Load Balancer Controller; EBS CSI como add-on gerenciado; módulo do Karpenter com fila de interrupção; tags de descoberta; `nodeSelector`, taint e toleration; EC2NodeClass e NodePool no chart; scripts de bootstrap em ordem; `ServerSideApply` |
| segundo dia de trabalho | Fase 2 — integração | access entry de administrador no Terraform; StorageClass dentro do chart; nome do papel dos nós do Karpenter vindo dos outputs; Proxy Protocol no ingress-nginx; `progressDeadlineSeconds` do worker |
| fechamento, ainda em março | documentação | allowlist do editor refinada; resumo técnico da infraestrutura para avaliação do time de infra |
| agosto de 2026 | produção | auditoria de governança e otimização de capacidade da instância de produção ([10](10-auditoria-e-custos.md)) |
| depois de agosto de 2026 | endurecimento e encerramento | recomendações da auditoria aplicadas; ambiente de testes encerrado, com os recursos removidos |

## 2. Decisões (ADRs resumidos)

### ADR-01 — Queue mode desde o primeiro dia
- **Contexto:** o ambiente devia reproduzir a arquitetura recomendada para produção, não um atalho.
- **Decisão:** main, webhook e worker em Deployments separados; Redis como fila; PostgreSQL como banco.
- **Consequência:** três processos com a mesma chave de criptografia e o mesmo ConfigMap; o worker pôde ir
  para Spot na fase 2 sem mudar nada no n8n.

### ADR-02 — Spot só para o worker
- **Contexto:** Spot custa uma fração do on-demand, mas a instância pode ser retomada com dois minutos de aviso.
- **Decisão:** só o worker vai para Spot, isolado por taint e toleration. Banco, fila, editor e webhooks ficam
  no on-demand.
- **Consequência:** uma interrupção Spot afeta só execuções em andamento naquele worker; editor, entrada de
  webhooks e fila continuam de pé. O compute do worker sai a uma fração do preço on-demand.

### ADR-03 — Karpenter em vez de node group Spot
- **Contexto:** um node group Spot fixa tipos e escala devagar.
- **Decisão:** Karpenter 1.1.1 com 10 tipos de instância em duas AZs, consolidação após 5 minutos, teto de
  16 vCPU e 32 GiB e fila de interrupção.
- **Consequência:** nó Spot criado sob demanda e removido quando ocioso; tratamento de interrupção nativo.
  Exigiu ordem de instalação (CRDs antes da Application) e `ServerSideApply`.

### ADR-04 — Um NLB, allowlist no nginx, Proxy Protocol v2
- **Contexto:** três hosts lógicos, um deles público.
- **Decisão:** NLB internet-facing com target `ip` e Proxy Protocol v2; filtro por IP no ingress.
- **Consequência:** um único load balancer; filtro por rota; dependência de manter NLB e nginx coerentes.

### ADR-05 — GitOps com chart próprio
- **Contexto:** o objetivo era entender cada peça e recriar o ambiente do zero.
- **Decisão:** um chart próprio com todos os manifestos, inclusive Karpenter e backup, sincronizado pelo Argo CD.
- **Consequência:** deploy e rollback por commit; tudo o que roda está no Git, exceto os Secrets.

### ADR-06 — Segredos fora do Git, criados à mão
- **Contexto:** ambiente de testes, sem cofre de segredos disponível na conta.
- **Decisão:** Kubernetes Secrets criados com `kubectl` a partir de arquivo local ignorado.
- **Consequência:** repositório limpo; o passo manual entra no runbook de bootstrap. Evolução natural:
  External Secrets com um cofre.

## 3. Problemas de engenharia resolvidos

| Problema | Mecanismo envolvido | Solução |
|---|---|---|
| Provisionar o volume do PostgreSQL | nas versões atuais do EKS, volumes EBS são criados pelo driver CSI, que precisa de StorageClass própria | EBS CSI Driver como add-on gerenciado com IRSA + StorageClass `gp2-csi` dentro do chart |
| Inicializar o PostgreSQL no volume novo | o volume EBS formatado traz `lost+found` na raiz, e o `initdb` exige diretório vazio | `PGDATA` apontando para um subdiretório do ponto de montagem |
| Anexar o volume sempre na AZ certa | EBS é zonal e o pod pode ser agendado em qualquer AZ do node group | `nodeAffinity` obrigatória para a AZ do volume + `WaitForFirstConsumer` |
| Allowlist por IP atrás de um NLB | NLB com target `ip` faz SNAT; sem Proxy Protocol, o nginx vê o IP do NLB | Proxy Protocol v2 no target group e no nginx, configurados no mesmo `helm install` |
| Conectar o Claude ao servidor MCP do n8n | o tráfego MCP usa rotas próprias (servidor MCP, OAuth, `/.well-known`) e conexões longas; e os conectores remotos do Claude partem da infraestrutura da Anthropic, não da máquina do usuário | ingress dedicado às rotas MCP, sem buffering, timeouts de 1 h e corpo de 50 MB, com a faixa de saída publicada pela Anthropic na allowlist |
| Rollout do worker enquanto o Karpenter obtém Spot | o prazo padrão de rollout (600 s) pode ser menor que o tempo de obter capacidade Spot | `progressDeadlineSeconds: 900` |
| Instalação do zero com recursos do Karpenter no chart | a Application precisa dos CRDs do Karpenter já instalados | script do Karpenter instala o controller e só então aplica a Application; sync waves 10 e 11 |
| Nome do papel dos nós do Karpenter | o Terraform gera o nome do papel com sufixo | EC2NodeClass recebe o nome real do papel a partir dos outputs do Terraform |
| Acesso de administrador reproduzível | recriar o cluster precisa devolver o acesso ao operador sem passo manual | access entry e política de administrador declaradas no Terraform |
| n8n atrás de proxy reverso | sem `N8N_TRUST_PROXY`, o n8n ignora os cabeçalhos `X-Forwarded-*` do ingress | `N8N_TRUST_PROXY=true` + `WEBHOOK_URL` e `N8N_EDITOR_BASE_URL` explícitos para os dois domínios |

## 4. Lições

1. **Spot é decisão de arquitetura, não de preço.** Só funciona porque o queue mode separa quem tem estado
   (banco, fila) de quem só processa (worker).
2. **Em Kubernetes, quem decide o custo é o `request`, não o número de pods.** A auditoria de produção
   mostrou isso com números: reduzir workers não mudava a conta de nós; reduzir a reserva de CPU tirou dois
   nós.
3. **EBS é zonal, e isso entra no desenho.** Node group em duas AZs com escala a zero pede que o banco fique
   fixado na AZ do volume ou num banco gerenciado; o runbook de religar o ambiente confere a AZ antes do sync.
4. **Desmontar também é deploy.** O encerramento do ambiente seguiu um checklist de desmontagem (registros DNS,
   identidades IAM, volumes, buckets), e o padrão recomendado é que tudo nasça do código, com registros gerenciados
   pelo external-dns e IRSA nos jobs, para que a remoção seja tão reproduzível quanto a criação.
5. **Tag de imagem é sempre fixa.** O n8n roda numa versão fixada (2.10.4), e a mesma regra vale para todas as
   imagens da produção. Vale também para AMI: `latest` gera drift.
6. **Backup se monitora.** Além do job, alarme de falha e de idade do último backup faz parte do padrão aplicado
   na produção.
7. **Documentar para outro time avaliar.** O resumo técnico entregue ao time de infra listou pontos fortes e
   pontos a considerar lado a lado, o que transformou um laboratório do time em insumo para a plataforma.

## 5. Caminho do laboratório para produção

O ambiente de testes foi desenhado com escopo de laboratório e encerrado depois de cumprir esse papel. A lista
abaixo registra o que a passagem para produção acrescenta; na instância de produção, essas práticas fazem parte do
endurecimento aplicado (ver [10](10-auditoria-e-custos.md)).

| Item | Motivo |
|---|---|
| IRSA na service account do CronJob de backup | credenciais temporárias, no mesmo padrão dos controllers |
| Alarme de idade do último backup | monitorar a rotina de recuperação |
| External Secrets + cofre | segredos sincronizados a partir de um cofre, sem passo manual |
| NetworkPolicies e autenticação no Redis | segmentação dentro do cluster |
| Métricas e logs (Prometheus/Grafana ou CloudWatch) | histórico durável de métricas e logs |
| KEDA com scaler da fila do Redis | escalar workers pelo indicador certo |
| Banco gerenciado (RDS) ou node group do banco numa AZ | alta disponibilidade independente de zona |
| Endpoint privado da API do EKS | control plane acessível só pela rede interna |
