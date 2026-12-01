# 02 — Arquitetura

Este documento descreve o ambiente de testes em queue mode construído em março de 2026 e encerrado depois
de cumprir o papel de laboratório. A arquitetura da instância de produção, levantada na auditoria de
agosto de 2026, está em [10](10-auditoria-e-custos.md).

## 1. Visão de contexto

Quem fala com o sistema e por onde entra.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph Usuarios["Usuários e clientes   "]
        DEV["Time de dados<br/>(editor web)"]
        CL["Claude Desktop e conectores<br/>(cliente MCP)"]
        svc["Serviços externos<br/>(chamadas de webhook)"]
    end

    subgraph AWS["Conta AWS — us-west-2   "]
        NLB["NLB internet-facing"]
        N8N["n8n em queue mode<br/>no cluster EKS"]
        S3[("Bucket S3 de backup")]
        R53["Route 53<br/>(2 registros CNAME)"]
    end

    subgraph Externos["Serviços de terceiros   "]
        LE["Let's Encrypt<br/>(emissão de certificado)"]
        GH["Repositório Git privado<br/>(fonte do GitOps)"]
        HUB["Docker Hub<br/>(imagens n8n, Redis, Postgres)"]
    end

    DEV -->|"HTTPS, IP na allowlist"| NLB
    CL -->|"HTTPS, faixa da Anthropic na allowlist"| NLB
    svc -->|"HTTPS público"| NLB
    R53 -.->|"resolve os dois domínios"| NLB
    NLB --> N8N
    N8N -->|"pg_dump diário"| S3
    N8N -.->|"desafio HTTP-01"| LE
    N8N -.->|"Argo CD lê o chart"| GH
    N8N -.->|"pull de imagens"| HUB
    class DEV canal
    class S3 dados
    class CL ia
    class NLB,R53 infra
    class svc,LE,GH,HUB ext
    class N8N destaque
    style Usuarios fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style AWS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style Externos fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O editor e os webhooks usam **dois domínios distintos** sob um subdomínio de dados da empresa: um para a
interface (com allowlist) e outro para os webhooks públicos. Os dois apontam, por CNAME no Route 53, para o
mesmo NLB.

## 2. Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Entrada["Camada de entrada   "]
        NLB["NLB (AWS Load Balancer Controller)<br/>target type ip, Proxy Protocol v2"]
        NGX["ingress-nginx<br/>use-proxy-protocol, TLS"]
        CM["cert-manager<br/>ClusterIssuer Let's Encrypt"]
    end

    subgraph g_app["Namespace n8n — aplicação   "]
        ING1["Ingress editor<br/>allowlist por IP"]
        ING2["Ingress MCP<br/>allowlist, sem buffering, timeout 1 h"]
        ING3["Ingress webhook<br/>público"]
        MAIN["n8n main<br/>editor, API, MCP, agendador"]
        WH["n8n webhook<br/>recebe chamadas externas"]
        WK["n8n worker<br/>executa os jobs da fila"]
        CFG["ConfigMap n8n-config<br/>+ Secrets fora do Git"]
    end

    subgraph g_dados["Camada de dados   "]
        RD[("Redis 7<br/>fila Bull")]
        PG[("PostgreSQL 15<br/>PVC EBS gp2 10 GiB")]
        CJ["CronJob de backup<br/>03:00 UTC"]
    end

    subgraph Plataforma["Plataforma do cluster   "]
        ARGO["Argo CD<br/>auto-sync, prune, self-heal"]
        KARP["Karpenter 1.1.1<br/>NodePool Spot"]
        EBS["EBS CSI Driver<br/>(add-on gerenciado)"]
        LBC["AWS Load Balancer Controller"]
    end

    NLB --> NGX
    NGX --> ING1 --> MAIN
    NGX --> ING2 --> MAIN
    NGX --> ING3 --> WH
    CM -.-> ING1
    CM -.-> ING2
    CM -.-> ING3
    MAIN -->|"enfileira execução"| RD
    WH -->|"enfileira execução"| RD
    RD -->|"job"| WK
    MAIN --> PG
    WH --> PG
    WK --> PG
    CJ -->|"pg_dump"| PG
    CFG -.-> MAIN
    CFG -.-> WH
    CFG -.-> WK
    ARGO -.->|"aplica o chart"| g_app
    KARP -.->|"cria nó Spot para"| WK
    EBS -.->|"provisiona volume"| PG
    LBC -.->|"cria e mantém"| NLB
    class MAIN,WH app
    class RD,PG,CJ dados
    class NLB,ARGO,KARP,EBS,LBC infra
    class NGX,CM,ING1,ING2,ING3,CFG seg
    class WK destaque
    style Entrada fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style g_app fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style g_dados fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style Plataforma fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Componente | Papel | Réplicas | Onde roda |
|---|---|---|---|
| n8n **main** | editor web, API REST do editor, servidor MCP, agendador de gatilhos | 1 | nó on-demand |
| n8n **webhook** | recebe as chamadas de webhook dos fluxos e as enfileira | 1 | nó on-demand |
| n8n **worker** | consome a fila e executa os fluxos | 1 | nó Spot (Karpenter) |
| **Redis 7** (alpine) | fila de execuções (Bull) do queue mode | 1 | nó on-demand |
| **PostgreSQL 15** (alpine) | workflows, credenciais criptografadas, histórico de execuções | 1 | nó on-demand, fixado na AZ do volume |
| CronJob **postgres-backup** | dump lógico diário para S3, mantém os 30 últimos | sob demanda | qualquer nó elegível |
| ingress-nginx | terminação TLS, roteamento por host e caminho, allowlist | 1 (padrão do chart) | nó on-demand |
| cert-manager | emite e renova os certificados (HTTP-01) | padrão do chart | nó on-demand |
| AWS Load Balancer Controller | cria o NLB a partir do Service do ingress-nginx | padrão do chart | nó on-demand |
| Karpenter | provisiona e consolida os nós Spot; trata avisos de interrupção | padrão do chart | nó on-demand |
| Argo CD | sincroniza o chart do repositório com o cluster | manifests oficiais | nó on-demand |

## 3. Por que queue mode

No modo padrão, um único processo do n8n serve o editor, recebe webhooks e executa os fluxos. Uma execução
pesada disputa CPU e memória com a interface, e escalar significa escalar tudo junto.

No **queue mode** (`EXECUTIONS_MODE=queue`):

- o **main** e o **webhook** só recebem o gatilho e gravam um job na fila do Redis;
- os **workers** retiram jobs da fila, executam e gravam o resultado no PostgreSQL;
- os três processos usam a mesma imagem e a mesma configuração, mudando só o comando de entrada
  (`start`, `webhook` e `worker`);
- todos compartilham a mesma chave de criptografia do n8n, sem a qual um processo não
  consegue ler as credenciais gravadas por outro.

Isso separa as responsabilidades: o editor continua responsivo durante picos de execução, os webhooks têm
um ponto de entrada próprio e os workers podem ir para um tipo de nó diferente — no caso, Spot.

## 4. Fluxos principais

### 4.1 Execução disparada por webhook

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(245,245,244) Fora da AWS
        participant EXT as Serviço externo
    end
    box rgb(226,232,240) Borda
        participant NLB as NLB
        participant NGX as ingress-nginx
    end
    box rgb(220,252,231) Namespace n8n
        participant WH as n8n webhook
        participant RD as Redis
        participant WK as n8n worker em Spot
        participant PG as PostgreSQL
    end

    EXT->>NLB: POST no domínio de webhooks
    NLB->>NGX: conexão TCP com cabeçalho Proxy Protocol v2
    NGX->>NGX: termina TLS e lê o IP real do cliente
    NGX->>WH: encaminha a rota de webhook
    WH->>PG: carrega a definição do fluxo
    WH->>RD: grava o job na fila
    WH-->>EXT: resposta HTTP
    RD-->>WK: worker retira o job
    WK->>PG: lê credenciais e executa o fluxo
    WK->>PG: grava status e dados da execução
```

### 4.2 Cliente MCP (Claude)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(243,232,255) Cliente MCP
        participant CL as Claude
    end
    box rgb(226,232,240) Borda
        participant NGX as ingress-nginx
    end
    box rgb(220,252,231) Namespace n8n
        participant MAIN as n8n main
        participant RD as Redis
        participant WK as n8n worker
    end

    CL->>NGX: HTTPS nas rotas MCP do domínio do editor
    NGX->>NGX: confere o IP de origem na allowlist (faixa publicada pela Anthropic)
    NGX->>MAIN: proxy sem buffering, timeout de 3600 s (streaming)
    MAIN-->>CL: descoberta de ferramentas e metadados OAuth
    CL->>MAIN: chamada de ferramenta (acionar um fluxo)
    MAIN->>RD: enfileira a execução
    RD-->>WK: worker executa
    WK-->>MAIN: resultado gravado no banco
    MAIN-->>CL: resposta da ferramenta
```

O ingress das rotas MCP é separado do ingress do editor porque precisa de ajustes que o editor não precisa:
`proxy-buffering` desligado (respostas em streaming), `proxy-read-timeout` e `proxy-send-timeout` de 3600 s e
corpo de até 50 MB. O ingress do editor fica com 16 MB.

### 4.3 Entrega contínua (GitOps)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(224,242,254) Time de dados
        participant OP as Operador
    end
    box rgb(220,252,231) Entrega
        participant GIT as Repositório Git
        participant ARGO as Argo CD
    end
    box rgb(226,232,240) Cluster EKS
        participant K8S as API do Kubernetes
        participant KARP as Karpenter
    end
    box rgb(245,245,244) Capacidade AWS
        participant EC2 as EC2 Spot
    end

    OP->>GIT: commit no chart (ex.: nova tag do n8n)
    ARGO->>GIT: verifica mudanças (cerca de 30 s)
    ARGO->>K8S: sync automático com ServerSideApply
    K8S->>K8S: rolling update de main, webhook e worker
    K8S-->>KARP: pod do worker Pending (só cabe em nó Spot)
    KARP->>EC2: cria NodeClaim com o tipo Spot mais barato disponível
    EC2-->>K8S: nó entra no cluster com o taint de worker
    K8S->>K8S: worker agendado no nó novo
```

O Deployment do worker tem `progressDeadlineSeconds: 900`: até 15 minutos para o Karpenter conseguir
capacidade Spot antes de o Argo CD marcar a aplicação como degradada.

### 4.4 Backup diário

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
sequenceDiagram
    autonumber
    box rgb(220,252,231) Namespace n8n
        participant CJ as CronJob diário
        participant PG as PostgreSQL
    end
    box rgb(254,243,199) AWS
        participant S3 as Bucket S3
    end

    CJ->>PG: pg_dump do banco do n8n
    CJ->>S3: envia backup-AAAAMMDD-HHMM.sql
    CJ->>S3: lista os objetos e apaga os mais antigos que os 30 últimos
```

## 5. Implantação

### 5.1 Rede e nós

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph VPC["VPC /16 — duas zonas de disponibilidade   "]
        subgraph PUB["Subnets públicas (/24 por AZ)   "]
            NLB["NLB internet-facing"]
            NAT["NAT gateway único"]
        end
        subgraph PRIV["Subnets privadas (/24 por AZ) — tag de descoberta do Karpenter   "]
            subgraph OD["Node group gerenciado on-demand — t3.xlarge, label cost-type=ondemand   "]
                MAIN["n8n main"]
                WH["n8n webhook"]
                RD["Redis"]
                PG["PostgreSQL (nodeAffinity na AZ a)"]
                PLAT["Argo CD, Karpenter, ingress-nginx,<br/>cert-manager, LB Controller"]
            end
            subgraph SP["NodePool Karpenter Spot — taint workload=worker:NoSchedule   "]
                WK["n8n worker"]
            end
        end
    end
    EBS[("Volume EBS gp2 criptografado<br/>reclaimPolicy Retain")]
    PG --- EBS
    NLB -->|"target type ip"| PLAT
    PRIV -->|"saída para a internet"| NAT
    class MAIN,WH app
    class RD,PG,EBS dados
    class NLB,NAT,PLAT infra
    class WK destaque
    style VPC fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style PUB fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style PRIV fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style OD fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style SP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Regra de agendamento | Mecanismo | Efeito |
|---|---|---|
| main, webhook, Redis, PostgreSQL no on-demand | `nodeSelector: cost-type=ondemand` | o que tem estado ou atende tráfego externo não é interrompido por Spot |
| PostgreSQL na mesma AZ do volume | `nodeAffinity` obrigatória em `topology.kubernetes.io/zone` | EBS é zonal; o pod só sobe onde o volume pode ser anexado |
| worker só no Spot | `nodeSelector: karpenter.sh/capacity-type=spot` | o worker nunca ocupa o nó on-demand |
| nada além do worker no Spot | taint `workload=worker:NoSchedule` no NodePool + toleration só no worker | nenhum outro pod cai num nó que pode sumir em dois minutos |

### 5.2 Ordem de implantação

A ordem importa porque o chart do n8n inclui recursos do Karpenter (EC2NodeClass e NodePool), que só existem
depois que os CRDs do Karpenter estão instalados.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    T["Passo 1: Terraform<br/>VPC, EKS, node group,<br/>IRSA, fila de interrupção"] --> B["Passo 2: bootstrap<br/>LB Controller, ingress-nginx,<br/>cert-manager, ClusterIssuer, Argo CD"]
    B --> D["Passo 3: DNS<br/>CNAMEs para o NLB"]
    B --> K["Passo 4: Karpenter<br/>controller e CRDs"]
    K --> A["Passo 5: Application do Argo CD<br/>aplicada por último"]
    S["Secrets criados à mão<br/>(fora do Git)"] --> A
    A --> N["Passo 6: sync do chart<br/>n8n, Redis, Postgres,<br/>NodePool Spot, CronJob"]
    class T,B,D,K,A infra
    class S seg
    class N destaque
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Dentro do chart, o EC2NodeClass e o NodePool levam as anotações de *sync wave* 10 e 11 do Argo CD, para
serem aplicados depois dos recursos base.

## 6. Decisões estruturais

| Decisão | Alternativa descartada | Motivo |
|---|---|---|
| Queue mode com três Deployments | instância única do n8n | separar editor, entrada de webhooks e execução; permitir worker em Spot |
| Spot só para o worker | tudo em Spot / tudo on-demand | o worker é stateless (fila de entrada, banco de saída); banco, fila, editor e webhooks não toleram sumir em dois minutos |
| Karpenter para os nós Spot | Cluster Autoscaler com node group Spot | escolhe entre 10 tipos de instância na hora, consolida nó ocioso e trata aviso de interrupção via fila SQS |
| NLB + ingress-nginx com Proxy Protocol v2 | ALB | um único NLB para todos os hosts; TLS e allowlist no nginx; Proxy Protocol preserva o IP real que o NLB com target `ip` perderia |
| Allowlist no nginx, NLB aberto | Security Group do NLB | o webhook precisa ser público e divide o NLB com o editor; o filtro precisa ser por rota, não por porta |
| TLS no cert-manager | ACM no NLB | certificados por host gerenciados dentro do cluster, junto do ingress |
| Um chart próprio com tudo | chart da comunidade | controle total de cada manifesto, incluindo Karpenter e backup no mesmo ciclo de GitOps |
| Secrets fora do Git | valores no `values.yaml` | o repositório pode ser lido sem expor chave de criptografia nem senha do banco |
| StorageClass `gp2-csi` com `Retain` e `WaitForFirstConsumer` | provisionador legado do EKS | o driver CSI é o caminho suportado para EBS nas versões atuais do EKS; `Retain` preserva o volume mesmo se o PVC for apagado; `WaitForFirstConsumer` cria o volume na AZ do pod |
