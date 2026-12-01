# 05 — Infraestrutura e deploy

Configuração do ambiente de testes em queue mode (retrato do repositório em março de 2026). O ambiente foi
encerrado depois; a configuração fica como referência. Valores transcritos da configuração; nomes de
recursos, domínios, faixas de IP e identificadores de conta foram omitidos.

## 1. Recursos AWS

| Recurso | Configuração | Por quê |
|---|---|---|
| Região | us-west-2 (Oregon) | mesma região dos demais recursos de dados da conta |
| VPC | /16, duas AZs, duas subnets privadas e duas públicas (/24 cada) | nós nas privadas; NLB e NAT nas públicas |
| NAT gateway | **um só** (`single_nat_gateway`) | economia em ambiente de testes, aceitando a AZ do NAT como ponto único de saída |
| Cluster EKS | Kubernetes **1.31**, endpoint da API público, nós em subnets privadas | operação por `kubectl` a partir da máquina do operador, sem VPN |
| Node group gerenciado | `t3.xlarge` (4 vCPU, 16 GiB), mín. 1 / desejado 1 / máx. 2, label `cost-type=ondemand` | hospeda tudo o que não pode ir para Spot |
| NodePool Karpenter | Spot, 10 tipos de instância, duas AZs, teto de 16 vCPU e 32 GiB | capacidade barata e elástica para os workers |
| Fila de interrupção | SQS + regras do EventBridge criadas pelo módulo do Karpenter | o Karpenter recebe o aviso de interrupção Spot e drena o nó antes de ele sumir |
| Load balancer | NLB internet-facing, target type `ip`, Proxy Protocol v2 | um ponto de entrada para três hosts, preservando o IP do cliente |
| EBS | volume gp2 de 10 GiB, criptografado, para o PostgreSQL | persistência do banco |
| S3 | bucket de backup do banco | dumps diários, retenção dos 30 últimos |
| Route 53 | dois registros CNAME apontando para o DNS do NLB | um domínio para o editor, outro para webhooks |
| IAM | papéis IRSA para EBS CSI, Load Balancer Controller e Karpenter; papel dos nós Spot; access entry de administrador | detalhes em [06](06-seguranca-e-privacidade.md) |

Implantação dos recursos na conta:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    r53["Route 53<br/>2 CNAMEs"]
    eks["Control plane EKS 1.31<br/>endpoint da API público"]
    subgraph VPC["VPC /16 em duas AZs   "]
        subgraph PUB["Subnets públicas /24   "]
            nlb["NLB internet-facing<br/>target ip, Proxy Protocol v2"]
            nat["NAT gateway único"]
        end
        subgraph PRIV["Subnets privadas /24   "]
            od["Node group on-demand<br/>t3.xlarge"]
            spot["NodePool Spot<br/>Karpenter, 10 tipos"]
        end
    end
    ebs[("EBS gp2 10 GiB<br/>criptografado, Retain")]
    s3[("S3<br/>30 últimos dumps")]
    sqs["SQS + EventBridge<br/>aviso de interrupção"]
    iam["IAM<br/>IRSA e access entries"]
    r53 --> nlb --> od
    eks -.->|"gerencia os nós"| PRIV
    od --- ebs
    od -->|"pg_dump diário"| s3
    PRIV -->|"saída para a internet"| nat
    sqs -.-> spot
    iam -.-> od
    iam -.-> spot
    class od app
    class ebs,s3 dados
    class r53,eks,nlb,nat,sqs infra
    class iam seg
    class spot destaque
    style VPC fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style PUB fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style PRIV fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

## 2. Infraestrutura como código (Terraform)

Tudo o que é AWS fica em um único diretório Terraform, com módulos oficiais da comunidade:

| Módulo | Versão | O que cria |
|---|---|---|
| provider `hashicorp/aws` | `~> 5.0` | — |
| `terraform-aws-modules/vpc` | `~> 5.0` | VPC, subnets, NAT, tags de descoberta (`kubernetes.io/role/elb`, `internal-elb` e `karpenter.sh/discovery`) |
| `terraform-aws-modules/eks` | `~> 20.0` | cluster, node group gerenciado, add-on do EBS CSI Driver, tag de descoberta no security group dos nós |
| `terraform-aws-modules/iam` (submódulo IRSA) | `~> 5.0` | papel do EBS CSI Driver e papel do AWS Load Balancer Controller |
| `terraform-aws-modules/eks` (submódulo `karpenter`) | `~> 20.0` | papel IRSA do controller, papel dos nós, fila SQS e regras do EventBridge para interrupção Spot |
| recursos avulsos | — | access entry `EC2_LINUX` para os nós do Karpenter; access entry e associação da política de administrador do cluster para o usuário de operação |

O Terraform exporta como *outputs* exatamente o que os scripts de bootstrap precisam: endpoint e nome do
cluster, ARN do papel do Load Balancer Controller, ARN do papel do Karpenter, nome do papel dos nós e nome da
fila de interrupção. Os scripts leem esses valores com `terraform output -raw`, em vez de copiá-los à mão.

Tags comuns: `Environment=test` e `Project=n8n` em todos os recursos.

## 3. Estratégia de nós

### 3.1 Node group on-demand

| Item | Valor |
|---|---|
| Tipo | `t3.xlarge` (4 vCPU, 16 GiB) |
| Tamanho | mín. 1, desejado 1, máx. 2 |
| Labels | `cost-type=ondemand`, `capacity=medium` |
| Hospeda | n8n main, n8n webhook, Redis, PostgreSQL e os controllers da plataforma |

### 3.2 NodePool Spot (Karpenter)

| Item | Valor |
|---|---|
| Versão do Karpenter | 1.1.1, instalado via Helm (chart OCI), CRDs na API `v1` |
| Tipo de capacidade | `spot` apenas |
| Arquitetura | `amd64` |
| Tipos aceitos | c5.large, c5.xlarge, c5a.large, c5a.xlarge, m5.large, m5.xlarge, m5a.large, m5a.xlarge, t3.large, t3.xlarge |
| Zonas | as duas AZs da VPC |
| AMI | Amazon Linux 2023, alias `latest` |
| Descoberta de rede | subnets e security groups pela tag `karpenter.sh/discovery` |
| Taint | `workload=worker:NoSchedule` |
| Consolidação | `WhenEmptyOrUnderutilized`, após 5 minutos |
| Limites do pool | 16 vCPU e 32 GiB no total |
| Tipo observado em uso | c5a.xlarge (varia com o preço Spot) |

**Por que dez tipos de instância.** Spot é cobrado e alocado por *pool* (tipo × AZ). Quanto mais pools
aceitos, maior a chance de haver capacidade e menor o preço que o Karpenter consegue escolher. Misturar
famílias de computação (c5/c5a), uso geral (m5/m5a) e burstable (t3), Intel e AMD, em duas AZs, dá 20 pools
possíveis.

**Política de interrupção.** O módulo do Karpenter no Terraform cria uma fila SQS e as regras do EventBridge
que encaminham os eventos de EC2 para ela (aviso de interrupção Spot com dois minutos de antecedência,
recomendação de rebalanceamento, mudança de estado da instância). O controller é instalado com
`settings.interruptionQueue` apontando para essa fila. Ao receber o aviso, o Karpenter isola e drena o nó e
provisiona um substituto, em vez de deixar o pod morrer junto com a instância.

**Consolidação.** Um nó Spot vazio ou subutilizado por mais de 5 minutos é removido ou trocado por um mais
barato. Como o pool só hospeda o worker, na prática existe um nó Spot enquanto o worker existir.

### 3.3 Margem para o Spot no deploy

O Deployment do worker usa `progressDeadlineSeconds: 900`, acima do prazo padrão de 600 s. Quando ainda não há nó
Spot pronto, o Karpenter tem até 15 minutos para obter capacidade e o rollout converge para saudável no Argo CD.

## 4. Workloads

### 4.1 Imagens, réplicas e comandos

| Workload | Tipo | Imagem | Comando | Réplicas |
|---|---|---|---|---|
| n8n-main | Deployment | `n8nio/n8n:2.10.4` | `n8n start` | 1 |
| n8n-webhook | Deployment | `n8nio/n8n:2.10.4` | `n8n webhook` | 1 |
| n8n-worker | Deployment | `n8nio/n8n:2.10.4` | `n8n worker` | 1 |
| redis | Deployment | `redis:7-alpine` | padrão | 1 |
| postgres | Deployment + PVC | `postgres:15-alpine` | padrão | 1 |
| postgres-backup | CronJob | `postgres:15-alpine` | script de dump e envio | 1 job por dia |

### 4.2 Requests e limits

| Pod | CPU request | CPU limit | Memória request | Memória limit |
|---|---|---|---|---|
| n8n-main | 250m | 1000m | 512Mi | 2Gi |
| n8n-worker | 250m | 1000m | 512Mi | 2Gi |
| n8n-webhook | 100m | 500m | 256Mi | 1Gi |
| redis | 100m | 250m | 128Mi | 256Mi |
| postgres | 250m | 500m | 512Mi | 1Gi |
| **Total (requests)** | **950m** | — | **1,9 GiB** | — |

Os requests somados ocupam menos de um quarto do `t3.xlarge`. Os limits deixam cada processo do n8n usar até
1 vCPU e 2 GiB em pico.

### 4.3 Saúde e ordem de inicialização

- O **main** tem dois *init containers* (`busybox`) que esperam o PostgreSQL (porta 5432) e o Redis
  (porta 6379) responderem antes de iniciar o n8n.
- O **main** tem *readiness probe* HTTP em `/healthz` (porta 5678), atraso inicial de 30 s e período de 10 s.
- Webhook e worker usam a política de reinício padrão do Kubernetes.

### 4.4 Configuração do n8n

Um ConfigMap único, compartilhado pelos três processos do n8n:

| Variável | Valor | Efeito |
|---|---|---|
| `EXECUTIONS_MODE` | `queue` | ativa o queue mode |
| `QUEUE_BULL_REDIS_HOST` / `PORT` / `DB` | Service interno do Redis, 6379, banco 0 | endereço da fila |
| `DB_TYPE` e `DB_POSTGRESDB_*` | `postgresdb`, Service interno do Postgres, schema `public` | banco de dados |
| `N8N_EDITOR_BASE_URL` | domínio do editor | links gerados pela interface |
| `WEBHOOK_URL` | domínio de webhooks | URLs de webhook exibidas nos fluxos apontam para o host público certo |
| `N8N_MCP_ENABLED` | `true` | liga o servidor MCP |
| `N8N_TRUST_PROXY` | `true` | o n8n confia nos cabeçalhos `X-Forwarded-*` do ingress |
| `N8N_COMMUNITY_NODES_ENABLED` | `true` | permite instalar nós da comunidade |
| `N8N_LICENSE_AUTO_RENEW` | `false` | sem licença comercial |

Segredos (chave de criptografia, usuário e senha do banco) entram como variáveis de ambiente lidas de um
Kubernetes Secret, nunca do ConfigMap.

### 4.5 Autoscaling

Não há HPA neste ambiente: cada componente tem réplica fixa. A elasticidade está no nível de **nó**: o
Karpenter cria o nó Spot quando o worker fica pendente e o remove quando ele fica ocioso. A auditoria de
produção ([10](10-auditoria-e-custos.md)) mostra por que a profundidade da fila, e não a CPU, é a métrica certa
para escalar workers do n8n.

## 5. Persistência

| Item | Configuração |
|---|---|
| StorageClass | `gp2-csi`, provisionador `ebs.csi.aws.com`, marcada como padrão do cluster |
| Tipo de volume | gp2, `encrypted: "true"` |
| `volumeBindingMode` | `WaitForFirstConsumer` (o volume nasce na AZ onde o pod foi agendado) |
| `reclaimPolicy` | `Retain` (apagar o PVC não apaga o volume) |
| Expansão | `allowVolumeExpansion: true` |
| PVC do PostgreSQL | 10 GiB, `ReadWriteOnce` |
| `PGDATA` | subdiretório `pgdata` dentro do ponto de montagem |
| Redis | sem volume: a fila é efêmera |

O que é durável (workflows, credenciais criptografadas, histórico de execuções, usuários) vive só no
PostgreSQL. O Redis guarda apenas jobs em trânsito.

## 6. Backup e restauração

| Item | Valor |
|---|---|
| Mecanismo | CronJob do Kubernetes, versionado no chart |
| Agenda | `0 3 * * *` (03:00 UTC, meia-noite em Brasília) |
| Conteúdo | `pg_dump` lógico do banco do n8n |
| Destino | bucket S3 na mesma região, arquivo `backup-AAAAMMDD-HHMM.sql` |
| Retenção | 30 últimos dumps; os mais antigos são apagados pelo próprio job |
| Histórico de jobs | 3 sucessos e 3 falhas guardados; `restartPolicy: OnFailure` |
| Credenciais | usuário IAM dedicado com permissão só de gravar, ler e listar no bucket de backup |

**Restauração.** O dump é SQL puro: baixa-se o arquivo do bucket e aplica-se com `psql` dentro do pod do
PostgreSQL. **Backup sob demanda:** um Job criado a partir do CronJob (`kubectl create job --from=cronjob/…`).
Antes de qualquer atualização de versão do n8n, o runbook pede um dump manual.

**O que o dump não cobre.** A chave de criptografia do n8n não está no banco. Sem ela, as credenciais
restauradas são ilegíveis; por isso ela é guardada fora do cluster junto com os demais segredos.

## 7. Entrada, TLS e DNS

| Item | Configuração |
|---|---|
| Controller de ingress | ingress-nginx via Helm, Service `LoadBalancer` |
| Anotações do Service | `aws-load-balancer-type=external`, `nlb-target-type=ip`, `scheme=internet-facing`, atributo `proxy_protocol_v2.enabled=true` |
| ConfigMap do nginx | `use-proxy-protocol`, `use-forwarded-headers` e `compute-full-forwarded-for` ligados |
| TLS | cert-manager via Helm (CRDs incluídos) + ClusterIssuer de produção do Let's Encrypt, desafio HTTP-01 pelo nginx |
| Certificados | um por ingress (editor, MCP, webhook), renovação automática |
| DNS | dois CNAMEs no Route 53 apontando para o hostname do NLB |

| Ingress | Host | Backend | Acesso | Ajustes |
|---|---|---|---|---|
| editor | domínio do editor, caminho `/` | n8n-main | allowlist por IP | corpo até 16 MB |
| MCP | domínio do editor, rotas MCP, OAuth e `/.well-known` | n8n-main | allowlist por IP | sem buffering, timeouts de 3600 s, corpo até 50 MB |
| webhook | domínio de webhooks, rotas de webhook e MCP | n8n-webhook | público | corpo até 16 MB |

Detalhe operacional: se o cluster for recriado, o NLB ganha um hostname novo e os CNAMEs precisam ser
atualizados. O script de bootstrap imprime o hostname e lembra desse passo.

## 8. Entrega contínua (Argo CD)

| Item | Configuração |
|---|---|
| Instalação | manifests oficiais (canal estável), namespace próprio |
| Application | uma, apontando para o diretório do chart no `HEAD` da `main` |
| Sync | automático, com `prune` e `selfHeal` |
| Opções | `CreateNamespace=true`, `ServerSideApply=true` (necessário para os recursos cluster-scoped do Karpenter) |
| Ordem interna | *sync waves* 10 (EC2NodeClass) e 11 (NodePool) |
| Acesso à UI | sem ingress; só por `port-forward` local |
| Latência de deploy | cerca de 30 s entre o push e o início do sync |

Esteira de entrega de uma mudança no chart:

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    dump["Dump manual do banco<br/>antes de trocar a versão"] -.-> op["Operador<br/>troca a tag no values.yaml"]
    op -->|"commit e push"| git["Repositório Git<br/>main"]
    git -->|"cerca de 30 s"| argo["Argo CD<br/>sync automático, prune, self-heal"]
    argo -->|"ServerSideApply<br/>sync waves 10 e 11"| k8s["API do Kubernetes"]
    k8s --> roll["Rolling update<br/>main, webhook e worker"]
    roll -->|"worker Pending"| karp["Karpenter cria nó Spot<br/>até 900 s de margem"]
    karp --> ok["Aplicação sincronizada<br/>e saudável"]
    op -.->|"rollback: git revert e push"| git
    class op canal
    class git app
    class dump dados
    class k8s,roll,karp infra
    class ok obs
    class argo destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

**Rollback** é um `git revert` seguido de push: o Argo CD reaplica o estado anterior.

## 9. Bootstrap do zero

| Passo | Ferramenta | O que faz | Tempo |
|---|---|---|---|
| 1 | Terraform | VPC, EKS, node group, IRSA, fila de interrupção, access entries | cerca de 15 min |
| 2 | script de bootstrap | lê os outputs do Terraform; instala, nesta ordem: AWS Load Balancer Controller, ingress-nginx com Proxy Protocol, cert-manager, ClusterIssuer e Argo CD | minutos |
| 3 | console / Route 53 | cria os CNAMEs para o hostname do NLB | manual |
| 4 | script do Karpenter | instala o controller (com IRSA, endpoint do cluster e fila de interrupção) e só então aplica a Application do Argo CD | minutos |
| 5 | `kubectl` | cria os dois Secrets (aplicação e backup) com valores guardados fora do Git | manual |
| 6 | Argo CD | sincroniza o chart; o worker fica pendente até o Karpenter criar o primeiro nó Spot | minutos |

Os dois scripts usam `helm upgrade --install` e `kubectl apply` com `--dry-run=client` para namespaces, então
podem ser reexecutados sem efeito colateral.

## 10. Atualização de versão do n8n

1. Dump manual do banco.
2. Troca da tag da imagem no `values.yaml`, commit e push.
3. O Argo CD aplica o rolling update; acompanha-se o rollout do main.

Regra registrada no runbook: dentro da mesma série (2.8 → 2.10) pode-se ir direto; entre versões major com
dados, ir em etapas, porque o n8n roda migrações de schema na subida e pular muitas versões pode quebrá-las.
Com o banco vazio, o salto direto é permitido.

A tag é sempre fixa: o ambiente roda a **2.10.4**, e o salto de major (a partir da 1.85.4) foi feito com o banco
ainda sem fluxos.

## 11. Ligar e desligar

Para economizar, o ambiente pode ser "desligado" reduzindo o node group on-demand a zero no console. O cluster,
o NLB, o volume e o bucket continuam existindo.

Para religar há um cuidado específico: o node group cobre as duas AZs, e o volume do PostgreSQL é zonal. O
runbook confere a AZ do nó e a do volume antes do sync e, se forem diferentes, recria o volume na AZ do nó a partir
do último dump. O desenho recomendado para produção (banco fixado na AZ do volume ou banco gerenciado) está em
[09](09-decisoes-e-aprendizados.md).

A destruição completa é `terraform destroy`.

## 12. Otimização de custo

O custo ficou bem abaixo da média de mercado para uma ferramenta desse tipo. As técnicas usadas:

| Técnica | Onde | Efeito |
|---|---|---|
| Spot só para o worker | NodePool do Karpenter, isolado por taint | o processo que executa os fluxos roda em capacidade Spot, cobrada a uma fração do on-demand |
| Diversificação de pools Spot | 10 tipos de instância em duas AZs (20 pools) | o Karpenter escolhe o pool disponível de menor preço a cada nó |
| Consolidação automática | `WhenEmptyOrUnderutilized`, após 5 minutos | nó Spot ocioso ou subutilizado é removido ou trocado por um menor |
| Right-sizing por `requests` | soma dos requests em menos de um quarto do `t3.xlarge` | um único nó on-demand hospeda tudo o que tem estado |
| NAT gateway único | `single_nat_gateway` | um NAT em vez de um por AZ, aceitando o ponto único de saída num ambiente de testes |
| Escala a zero | node group on-demand a zero quando o ambiente não está em uso (§11) | o compute deixa de existir fora do horário de uso |
| Retenção limitada de backup | 30 últimos dumps no S3, limpeza pelo próprio job | armazenamento de backup com teto, sem crescer indefinidamente |
| Volume pequeno | EBS de 10 GiB, expansível | paga-se pelo tamanho necessário, com `allowVolumeExpansion` para crescer |

Na instância de produção, a mesma lógica (reserva de CPU ajustada ao uso medido) consolidou o pool de 4 para 2
nós sem mudar réplicas nem limits ([10](10-auditoria-e-custos.md)).
