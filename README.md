<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%203-Automation%20and%20infrastructure-16A34A?style=flat-square" alt="Track 3: Automation and infrastructure">
<img src="https://img.shields.io/badge/project-10%20of%2018-64748B?style=flat-square" alt="Project 10 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# ☸️ n8n no Amazon EKS

### Infrastructure as code for n8n in queue mode on Amazon EKS

🇧🇷 Infraestrutura como código para a plataforma de automação do time de dados

<p>
  <img src="https://cdn.simpleicons.org/n8n" height="40" alt="n8n" title="n8n">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/dark/aws-color.png"><img src="https://cdn.jsdelivr.net/npm/@lobehub/icons-static-png@1.75.0/light/aws-color.png" height="40" alt="AWS" title="AWS"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Containers/ElasticKubernetesService.png" height="40" alt="Amazon EKS" title="Amazon EKS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/kubernetes/kubernetes-original.svg" height="40" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/terraform/terraform-original.svg" height="40" alt="Terraform" title="Terraform">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/helm/white"><img src="https://cdn.simpleicons.org/helm" height="40" alt="Helm" title="Helm"></picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/argocd/argocd-original.svg" height="40" alt="Argo CD" title="Argo CD">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/postgresql/postgresql-original.svg" height="40" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/redis/redis-original.svg" height="40" alt="Redis" title="Redis">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/NetworkingContentDelivery/ElasticLoadBalancing.png" height="40" alt="Elastic Load Balancing" title="Elastic Load Balancing">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Storage/SimpleStorageService.png" height="40" alt="Amazon S3" title="Amazon S3">
</p>

<img src="https://img.shields.io/badge/status-audit%20applied%20in%20production-0284C7?style=for-the-badge" alt="status: audit applied in production">
<img src="https://img.shields.io/badge/my%20role-author-4F46E5?style=for-the-badge" alt="my role: author">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

Infrastructure as code (Terraform, Helm and Argo CD) that runs n8n, the team's workflow automation platform, in
queue mode on Amazon EKS, designed and built end to end by me at Descomplica, the Brazilian edtech where I work as
Lead AI Engineer. It also covers the governance audit and capacity analysis I ran on the company's
production n8n instance, which hardened it and fit the same workload on half the nodes.

🇧🇷 Infraestrutura como código (Terraform, Helm e Argo CD) que roda o n8n, a plataforma de automação de workflows do
time, em queue mode no Amazon EKS, desenhada e construída de ponta a ponta por mim na Descomplica, edtech onde atuo
como Lead AI Engineer. Inclui também a auditoria de governança e a análise de capacidade que fiz na
instância n8n de produção da empresa, que reforçou a segurança dela e fez a mesma carga caber em metade dos nós.

### The problem · Que problema resolve

The data team runs its integrations, reports and AI workflows on n8n. We wanted to connect Claude to n8n over MCP
(Model Context Protocol), which required tuning ingress, routes and timeouts, and we needed an environment where the
team could experiment without touching production. We also wanted a precise view of what the platform cost and
whether its reserved capacity matched real usage.

🇧🇷 O time de dados roda integrações, relatórios e workflows de IA no n8n. Queríamos conectar o Claude ao n8n por MCP
(Model Context Protocol), o que exigia ajustar ingress, rotas e timeouts, e precisávamos de um ambiente em que o time
pudesse experimentar sem tocar na produção. Também queríamos uma visão precisa do custo da plataforma e de quanto a
capacidade reservada correspondia ao uso real.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    users["👥 Data team, Claude via MCP<br/>and webhook callers"] --> edge["🔐 NLB + ingress-nginx<br/>TLS and IP allowlist"]
    edge --> n8n["⚙️ n8n in queue mode<br/>main, webhook, worker"]
    n8n --> spot["☁️ Workers on Spot nodes<br/>scaled by Karpenter"]
    n8n --> state["💾 PostgreSQL + Redis<br/>daily backup to S3"]
    git["🔁 Git + Argo CD<br/>GitOps delivery"] -.-> n8n
    class users canal
    class state dados
    class spot,git infra
    class edge seg
    class n8n destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

n8n is split into three roles: main (editor, API and MCP), webhook intake and workers that execute jobs from a Redis
queue. Workers run on Spot capacity provisioned on demand by Karpenter; stateful components stay on on-demand nodes.
Every resource is declared in code, so the environment can be rebuilt from scratch with a few commands, and every
change merged to the repository is rolled out by Argo CD.

🇧🇷 O n8n é dividido em três papéis: main (editor, API e MCP), entrada de webhooks e workers que executam os jobs a
partir de uma fila no Redis. Os workers rodam em capacidade Spot provisionada sob demanda pelo Karpenter; os
componentes com estado ficam em nós on-demand. Todo recurso é declarado em código, então o ambiente pode ser recriado
do zero com poucos comandos, e toda mudança que entra no repositório é implantada pelo Argo CD.

### Results · Resultados

- Full environment live in **two days of intensive work** (March 2026), with Claude connected to n8n over MCP.<br>🇧🇷 Ambiente completo no ar em **dois dias de trabalho intenso** (março de 2026), com o Claude conectado ao n8n por MCP.
- Workers on **Spot instances**, created and removed automatically by Karpenter as demand changes.<br>🇧🇷 Workers em **instâncias Spot**, criadas e removidas automaticamente pelo Karpenter conforme a demanda.
- On the production instance, the same workload now fits on **half the nodes** (4 → 2), with the same replicas and limits.<br>🇧🇷 Na instância de produção, a mesma carga passou a caber em **metade dos nós** (4 → 2), com as mesmas réplicas e limits.
- Infrastructure cost **well below the market average for a tool of this kind**.<br>🇧🇷 Custo de infraestrutura **bem abaixo da média de mercado para uma ferramenta desse tipo**.
- Governance audit covering **13 AWS services**, with **18 hardening recommendations** prioritized by impact and **all applied**.<br>🇧🇷 Auditoria de governança cobrindo **13 serviços AWS**, com **18 recomendações de endurecimento** priorizadas por impacto e **todas aplicadas**.

### My role · Meu papel

I owned this project end to end: I designed the architecture, wrote all the Terraform, Helm and Argo CD
configuration, brought the cluster up and took it to a stable state, documented it with runbooks and handed a
technical brief to the infrastructure team. On the production instance, which is maintained by the company's data
platform, I ran the audit and the capacity analysis and prepared the changes, which were applied through a change
request to the platform repository. I used Claude Code as a pair programmer.

🇧🇷 Conduzi o projeto de ponta a ponta: desenhei a arquitetura, escrevi toda a configuração de Terraform, Helm e Argo
CD, subi o cluster e o levei à estabilidade, documentei com runbooks e entreguei um resumo técnico ao time de
infraestrutura. Na instância de produção, mantida pela plataforma de dados da empresa, fiz a auditoria e a análise
de capacidade e preparei as mudanças, aplicadas por pedido de alteração no repositório da plataforma. Usei o Claude
Code como par de programação.

### Skills · Habilidades demonstradas

- Cloud engineering on AWS (EKS, EC2 Spot, NLB, IAM, S3)<br>🇧🇷 Engenharia de nuvem na AWS (EKS, EC2 Spot, NLB, IAM, S3)
- Infrastructure as code (Terraform, Helm)<br>🇧🇷 Infraestrutura como código (Terraform, Helm)
- Kubernetes and container orchestration<br>🇧🇷 Kubernetes e orquestração de contêineres
- GitOps and continuous delivery (Argo CD)<br>🇧🇷 GitOps e entrega contínua (Argo CD)
- Cloud cost optimization (FinOps, Spot, right-sizing)<br>🇧🇷 Otimização de custo de nuvem (FinOps, Spot, right-sizing)
- Access security and secrets management (IRSA, least privilege)<br>🇧🇷 Segurança de acesso e gestão de segredos (IRSA, menor privilégio)
- Infrastructure audit and capacity planning<br>🇧🇷 Auditoria de infraestrutura e planejamento de capacidade
- Technical documentation and operations (runbooks)<br>🇧🇷 Documentação técnica e operação (runbooks)

### Status · Status

Test environment built and validated in March 2026 (phases 1 and 2 completed) and then **decommissioned**, with all
leftover resources removed. Audit and capacity optimization of the production instance applied in August 2026, with
every hardening recommendation **applied**. Snapshot of November 2026.

🇧🇷 Ambiente de testes construído e validado em março de 2026 (fases 1 e 2 concluídas) e depois **encerrado**, com os
recursos removidos. Auditoria e otimização de capacidade da instância de produção aplicadas em agosto de 2026, com
todas as recomendações de endurecimento **aplicadas**. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

n8n 2.10 in **queue mode** (main, webhook and worker as separate Deployments, Bull queue on Redis 7, state on
PostgreSQL 15) on an **EKS 1.31** cluster provisioned with **Terraform** (official VPC, EKS, IAM and Karpenter
modules). Main, webhook, Redis and PostgreSQL run on an on-demand `t3.xlarge` managed node group; the worker runs on
**Spot** nodes created on demand by **Karpenter 1.1.1** (10 instance types, two AZs, dedicated taint, 5-minute
consolidation, SQS/EventBridge interruption queue). Ingress is an **NLB** created by the AWS Load Balancer Controller
with **Proxy Protocol v2** to **ingress-nginx**, which enforces a per-IP allowlist and **cert-manager**/Let's Encrypt
TLS; MCP routes have their own ingress, with buffering off and a 1-hour timeout. The whole cluster is delivered by
**GitOps** (Argo CD with auto-sync, prune, self-heal and ServerSideApply) from an in-house Helm chart that includes
the Spot NodePool and a daily `pg_dump` CronJob to S3 keeping the last 30 dumps. In August 2026, a governance audit
of the production instance (13 AWS services, 18 hardening recommendations, all applied) and a cgroup-based capacity
analysis led to a `requests` reduction that consolidated the pool from 4 to 2 nodes without changing replicas or
limits. The test environment was decommissioned once it had served its purpose as a lab.

🇧🇷 n8n 2.10 em **queue mode** (main, webhook e worker em Deployments separados, fila Bull em Redis 7, estado em
PostgreSQL 15) num cluster **EKS 1.31** provisionado com **Terraform** (módulos oficiais de VPC, EKS, IAM e
Karpenter). Main, webhook, Redis e PostgreSQL ficam num node group gerenciado on-demand `t3.xlarge`; o worker roda em
nós **Spot** criados sob demanda pelo **Karpenter 1.1.1** (10 tipos de instância, duas AZs, taint dedicado,
consolidação em 5 min, fila SQS/EventBridge de interrupção). A entrada é um **NLB** criado pelo AWS Load Balancer
Controller com **Proxy Protocol v2** até o **ingress-nginx**, que aplica allowlist por IP e TLS do
**cert-manager**/Let's Encrypt; as rotas MCP têm ingress próprio, sem buffering e com timeout de 1 h. Todo o cluster é
entregue por **GitOps** (Argo CD com auto-sync, prune, self-heal e ServerSideApply) a partir de um chart Helm próprio,
que inclui o NodePool Spot e um CronJob de `pg_dump` diário para S3 com retenção dos 30 últimos. Em agosto de 2026,
uma auditoria de governança da instância de produção (13 serviços AWS, 18 recomendações de endurecimento, todas
aplicadas) e uma análise de capacidade medida em cgroup levaram a uma redução de `requests` que consolidou o pool de 4
para 2 nós sem mudar réplicas nem limits. O ambiente de testes foi encerrado depois de cumprir o papel de laboratório.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CAN["👥 Users and callers   "]
        dev["Data team<br/>web editor"]
        cl["Claude<br/>MCP client"]
        svc["External services<br/>webhooks"]
        dev ~~~ cl ~~~ svc
    end
    subgraph EDG["🔐 Edge and security   "]
        r53["Route 53<br/>2 CNAMEs"] --> nlb["NLB internet-facing<br/>ip targets, Proxy Protocol v2"] --> ngx["ingress-nginx<br/>IP allowlist, TLS"]
        cm["cert-manager<br/>Let's Encrypt HTTP-01"] -.-> ngx
        irsa["IAM roles via IRSA<br/>EBS CSI, LB Controller, Karpenter"]
        ngx ~~~ irsa
    end
    subgraph APP["⚙️ n8n, queue mode   "]
        main["n8n main<br/>editor, API, MCP"]
        wh["n8n webhook"]
        wk["n8n worker"]
        main ~~~ wh ~~~ wk
    end
    subgraph DAT["💾 State and backup   "]
        rd[("Redis 7<br/>Bull queue")]
        pg[("PostgreSQL 15<br/>encrypted EBS, Retain")] --> cj["CronJob pg_dump<br/>03:00 UTC"] --> s3[("S3<br/>last 30 dumps")]
        rd ~~~ pg
    end
    subgraph INF["☁️ AWS EKS platform   "]
        od["On-demand node group<br/>t3.xlarge: main, webhook, Redis, PostgreSQL"]
        spot["Karpenter Spot NodePool<br/>workers only, SQS interruption queue"]
        tf["Terraform<br/>VPC, EKS, IAM, Karpenter"]
        argo["Argo CD<br/>auto-sync, prune, self-heal"]
        od ~~~ spot ~~~ tf ~~~ argo
    end
    CAN -->|"HTTPS"| EDG
    EDG -->|"allowlisted editor and MCP, public webhooks"| APP
    APP -->|"jobs via Redis, state in PostgreSQL"| DAT
    DAT -.->|"all pods scheduled on EKS"| INF
    class dev canal
    class cl ia
    class svc ext
    class main,wh app
    class rd,pg,cj,s3 dados
    class od,spot,tf,argo infra
    class r53,nlb infra
    class ngx,cm,irsa seg
    class wk destaque
    style CAN fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EDG fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style APP fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DAT fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style INF fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ia fill:#F3E8FF,stroke:#9333EA,color:#581C87,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Dense diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama denso: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

From code to cluster: AWS infrastructure comes from Terraform, the controllers are installed by bootstrap scripts
that read the Terraform outputs, and from then on everything running in the cluster comes from the repository
through Argo CD. A push to `main` starts syncing in about 30 seconds.

🇧🇷 Do código ao cluster: a infraestrutura AWS nasce do Terraform, os controladores entram por scripts de bootstrap
que leem os outputs do Terraform, e daí em diante tudo o que roda no cluster vem do repositório pelo Argo CD. Um push
na `main` começa a ser sincronizado em cerca de 30 s.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    commit["Commit to the repository<br/>Terraform + Helm chart"]
    subgraph P1["1 · Terraform   "]
        vpc["VPC /16 across 2 AZs"]
        eks["EKS 1.31 + on-demand<br/>t3.xlarge node group"]
        iam["IRSA and access entries"]
        sqs["SQS + EventBridge<br/>Spot interruption"]
        vpc ~~~ eks ~~~ iam ~~~ sqs
    end
    subgraph P2["2 · Helm bootstrap scripts   "]
        lbc["AWS LB Controller<br/>creates the NLB"]
        ngx["ingress-nginx<br/>Proxy Protocol v2"]
        cm["cert-manager<br/>Let's Encrypt"]
        karp["Karpenter 1.1.1<br/>controller and CRDs"]
        lbc ~~~ ngx ~~~ cm ~~~ karp
    end
    subgraph P3["3 · GitOps   "]
        sec["Secrets created by hand<br/>outside Git"]
        argo["Argo CD<br/>auto-sync, prune, self-heal"]
        waves["ServerSideApply<br/>sync waves 10 and 11"]
        sec ~~~ argo ~~~ waves
    end
    subgraph P4["4 · Running cluster   "]
        od["On-demand node<br/>main, webhook, Redis, PostgreSQL"]
        spot["Karpenter Spot node<br/>worker"]
        bkp["Daily CronJob<br/>pg_dump to S3"]
        od ~~~ spot ~~~ bkp
    end
    commit -->|"terraform apply"| P1
    P1 -->|"outputs read by the scripts"| P2
    P2 -->|"Application applied last"| P3
    P3 -->|"chart synced on every push to main"| P4
    class commit canal
    class od,spot app
    class bkp dados
    class vpc,eks,sqs,lbc,ngx,karp,waves infra
    class iam,cm,sec seg
    class argo destaque
    style P1 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style P2 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style P3 fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style P4 fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Application<br>🇧🇷 Aplicação | n8n 2.10.4 (main, webhook, worker) | Workflow automation in queue mode<br>🇧🇷 Automação de processos em queue mode |
| Queue<br>🇧🇷 Fila | Redis 7 (alpine) | Bull queue between intake and execution<br>🇧🇷 Fila Bull entre quem recebe e quem executa |
| Database<br>🇧🇷 Banco | PostgreSQL 15 (alpine) on EBS gp2 | Workflows, encrypted credentials, executions<br>🇧🇷 Workflows, credenciais criptografadas, execuções |
| Orchestration<br>🇧🇷 Orquestração | Amazon EKS 1.31, Kubernetes | Container runtime<br>🇧🇷 Runtime dos contêineres |
| Nodes<br>🇧🇷 Nós | Managed on-demand node group + Karpenter 1.1.1 (Spot) | Stable capacity for state, cheap capacity for execution<br>🇧🇷 Capacidade estável para estado, barata para execução |
| Ingress<br>🇧🇷 Rede de entrada | NLB, AWS Load Balancer Controller, ingress-nginx, Proxy Protocol v2 | Single entry point, real client IP preserved, host-based routing<br>🇧🇷 Um ponto de entrada, IP real preservado, roteamento por host |
| TLS and DNS<br>🇧🇷 TLS e DNS | cert-manager, Let's Encrypt, Route 53 | Automatic certificates and custom domains<br>🇧🇷 Certificados automáticos e domínios próprios |
| IaC | Terraform (`terraform-aws-modules` for VPC, EKS, IAM and Karpenter) | Reproducible network, cluster, IAM and interruption queue<br>🇧🇷 Rede, cluster, IAM e fila de interrupção reproduzíveis |
| Packaging<br>🇧🇷 Empacotamento | Helm (in-house chart) | All manifests in one place<br>🇧🇷 Todos os manifestos num lugar |
| Delivery<br>🇧🇷 Entrega | Argo CD | GitOps with auto-sync and self-heal<br>🇧🇷 GitOps com auto-sync e self-heal |
| Storage<br>🇧🇷 Armazenamento | EBS CSI Driver (managed add-on), S3 | Database volume and backups<br>🇧🇷 Volume do banco e backups |
| Identity<br>🇧🇷 Identidade | IAM, IRSA, EKS access entries | Least privilege per component<br>🇧🇷 Menor privilégio por componente |
| Measurement (audit)<br>🇧🇷 Medição (auditoria) | AWS CLI, Cost Explorer, cgroup v2, SQL on the n8n database | Real cost and usage, read-only<br>🇧🇷 Custo e uso real, em modo leitura |

### Engineering highlights · Destaques de engenharia

- **Queue mode from day one** → editor, webhook intake and execution isolated → the editor stays responsive at peak and the worker could change node type without touching n8n.<br>🇧🇷 **Queue mode desde o início** → editor, entrada de webhooks e execução isolados → o editor continua responsivo em pico e o worker pôde mudar de tipo de nó sem mexer no n8n.
- **Spot only for the worker**, with a `workload=worker:NoSchedule` taint and an exclusive toleration → nothing stateful or serving external traffic ever lands on a reclaimable node → a Spot interruption only affects in-flight executions.<br>🇧🇷 **Spot só para o worker**, com taint `workload=worker:NoSchedule` e toleration exclusiva → o que tem estado ou atende tráfego externo nunca cai em nó retomável → interrupção Spot afeta só execuções em andamento.
- **Karpenter with 10 instance types in 2 AZs and an interruption queue** → 20 possible Spot pools and draining before reclaim → capacity available and idle nodes removed within 5 minutes.<br>🇧🇷 **Karpenter com 10 tipos em 2 AZs e fila de interrupção** → 20 pools Spot possíveis e drenagem antes da retomada → capacidade disponível e nó ocioso removido em 5 minutos.
- **Proxy Protocol v2 on the NLB and on nginx, in the same `helm install`** → an NLB with `ip` targets does SNAT → the allowlist evaluates the real client IP, and both sides always change together.<br>🇧🇷 **Proxy Protocol v2 no NLB e no nginx, no mesmo `helm install`** → o NLB com target `ip` faz SNAT → a allowlist avalia o IP real do cliente, e os dois lados mudam sempre juntos.
- **Allowlist per ingress, not per Security Group** → the webhook host must be public and shares the NLB → editor and MCP restricted, webhooks open, a single load balancer.<br>🇧🇷 **Allowlist por ingress, não por Security Group** → o host de webhooks precisa ser público e divide o NLB → editor e MCP restritos, webhooks abertos, um só load balancer.
- **Dedicated MCP ingress** (no buffering, 3600 s timeouts, 50 MB, Anthropic egress range) → MCP connections are long-lived and come from Anthropic's infrastructure → Claude connected to n8n.<br>🇧🇷 **Ingress dedicado ao MCP** (sem buffering, timeouts de 3600 s, 50 MB, faixa de saída da Anthropic) → as conexões MCP são longas e vêm da infraestrutura da Anthropic → Claude conectado ao n8n.
- **Explicit bootstrap order + `ServerSideApply` + sync waves** → the chart contains Karpenter CRs → zero "no matches for kind" errors on a from-scratch install.<br>🇧🇷 **Ordem de bootstrap explícita + `ServerSideApply` + sync waves** → o chart contém CRs do Karpenter → zero erro de "no matches for kind" em instalação do zero.
- **Terraform outputs consumed by the scripts** → ARNs and names never copied by hand → re-runnable bootstrap.<br>🇧🇷 **Outputs do Terraform consumidos pelos scripts** → ARNs e nomes nunca copiados à mão → bootstrap reexecutável.
- **`gp2-csi` StorageClass with `Retain`, `WaitForFirstConsumer` and encryption + database `nodeAffinity`** → EBS is zonal → the volume is created and reattached in the right AZ and survives PVC deletion.<br>🇧🇷 **StorageClass `gp2-csi` com `Retain`, `WaitForFirstConsumer` e criptografia + `nodeAffinity` do banco** → EBS é zonal → volume nasce e é reanexado na AZ certa e sobrevive à exclusão do PVC.
- **In production, tune `requests`, not replicas** → Karpenter sizes by reservation, not by pod count → 4 to 2 nodes with the same 7 pods.<br>🇧🇷 **Na produção, otimizar `requests` e não réplicas** → o Karpenter dimensiona por reserva, não por pod → 4 para 2 nós com os mesmos 7 pods.
- **PDB `maxUnavailable: 1` instead of `do-not-disrupt`** → the annotation would block consolidation → consolidation possible without draining every worker at once.<br>🇧🇷 **PDB `maxUnavailable: 1` em vez de `do-not-disrupt`** → a anotação impediria a consolidação → consolidação possível sem drenar todos os workers de uma vez.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor |
|---|---|
| Test environment build window<br>🇧🇷 Janela de construção do ambiente de testes | Two days of intensive work, March 2026<br>🇧🇷 Dois dias de trabalho intenso, março de 2026 |
| Test environment requests<br>🇧🇷 Requests do ambiente de testes | 950m CPU and 1.9 GiB total (5 pods)<br>🇧🇷 950m de CPU e 1,9 GiB no total (5 pods) |
| Backup<br>🇧🇷 Backup | Daily, 30 dumps retained<br>🇧🇷 Diário, 30 dumps retidos |
| Worker rollout margin<br>🇧🇷 Margem de rollout do worker | 900 s for Karpenter to obtain Spot<br>🇧🇷 900 s para o Karpenter obter Spot |
| Production: CPU utilization before tuning<br>🇧🇷 Produção: aproveitamento de CPU antes do ajuste | 1.6% (3.10 vCPU reserved, 0.049 vCPU used)<br>🇧🇷 1,6% (3,10 vCPU reservadas, 0,049 vCPU usadas) |
| Production: CPU reservation<br>🇧🇷 Produção: reserva de CPU | 3.10 → 0.85 vCPU |
| Production: nodes<br>🇧🇷 Produção: nós | 4 → 2 `r6a.large` |
| Production: scale<br>🇧🇷 Produção: escala | ~230 workflows, 10k executions/week, peak of 36.5 concurrent executions in 8 months (11 in the 7 days measured)<br>🇧🇷 Cerca de 230 workflows, 10 mil execuções/semana, pico de 36,5 execuções simultâneas em 8 meses (11 nos 7 dias medidos) |

### Challenges solved · Desafios resolvidos

1. **Preserving the client IP behind the NLB.** An NLB with `ip` targets does SNAT, so nginx would see the load balancer's address instead of the caller's. Proxy Protocol v2 was enabled on the target group and on nginx in the same release; the real IP reaches the ingress and the per-route allowlist works with a single shared NLB.<br>🇧🇷 **Preservar o IP do cliente atrás do NLB.** O NLB com target `ip` faz SNAT, então o nginx veria o endereço do load balancer no lugar do de quem chama. Proxy Protocol v2 ligado no target group e no nginx na mesma release; o IP real chega ao ingress e a allowlist por rota funciona com um único NLB compartilhado.
2. **Stateful PostgreSQL on zonal EBS.** EBS volumes are zonal, current EKS versions provision them through the CSI driver, and a freshly formatted volume carries `lost+found`, which `initdb` rejects. Solution: EBS CSI Driver as a managed add-on with IRSA, StorageClass inside the chart, `PGDATA` in a subdirectory and the pod pinned to the volume's AZ.<br>🇧🇷 **PostgreSQL com estado em EBS zonal.** Volumes EBS são zonais, as versões atuais do EKS os provisionam pelo driver CSI e um volume recém-formatado traz `lost+found`, que o `initdb` recusa. Solução: EBS CSI Driver como add-on gerenciado com IRSA, StorageClass dentro do chart, `PGDATA` num subdiretório e o pod fixado na AZ do volume.
3. **Reconciling Spot provisioning with GitOps.** Karpenter needs time to obtain Spot capacity, and the chart ships Karpenter custom resources that depend on its CRDs. Solution: `progressDeadlineSeconds: 900` on the worker, explicit install order and sync waves; every rollout converges to healthy without manual intervention.<br>🇧🇷 **Conciliar o provisionamento Spot com o GitOps.** O Karpenter precisa de tempo para obter capacidade Spot, e o chart traz recursos do Karpenter que dependem dos CRDs dele. Solução: `progressDeadlineSeconds: 900` no worker, ordem de instalação explícita e sync waves; todo rollout converge para saudável sem intervenção manual.
4. **Right-sizing where it actually moves the node count.** In a shared Karpenter pool, node count follows the sum of `requests`, not the number of pods. I measured real usage in cgroup, calculated the node math, reduced only `requests`, protected the workers with a PDB and reviewed a consolidation-blocking annotation with the neighbouring service. Result: 2 fewer nodes, with the same replicas and limits. In the same review, Karpenter's AMI selection was aligned with the upgraded control plane, without drift.<br>🇧🇷 **Right-sizing onde ele de fato muda o número de nós.** Num pool compartilhado do Karpenter, o número de nós segue a soma dos `requests`, não a quantidade de pods. Medi o uso real em cgroup, calculei a conta de nós, reduzi só os `requests`, protegi os workers com PDB e revi, com o serviço vizinho, uma anotação que travava a consolidação. Resultado: 2 nós a menos, com as mesmas réplicas e os mesmos limits. Na mesma revisão, a seleção de AMI do Karpenter foi alinhada ao control plane atualizado, sem drift.

## Full documentation · Documentação completa

| Document · Documento | What you will find · O que o especialista encontra |
|---|---|
| [01 — Overview and scope · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, problem, goals, audience, scope and requirements<br>🇧🇷 Contexto, problema, objetivos, público, escopo e requisitos |
| [02 — Architecture · Arquitetura](docs/02-arquitetura.md) | Context, component, sequence (webhook, MCP, GitOps, backup) and deployment diagrams; structural decisions<br>🇧🇷 Diagramas de contexto, componentes, sequência (webhook, MCP, GitOps, backup) e implantação; decisões estruturais |
| [05 — Infrastructure and deployment · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | AWS resources, Terraform modules, Spot NodePool, requests and limits, persistence, backup, ingress, Argo CD, bootstrap, cost optimization techniques<br>🇧🇷 Recursos AWS, módulos Terraform, NodePool Spot, requests e limits, persistência, backup, ingress, Argo CD, bootstrap, técnicas de otimização de custo |
| [06 — Security and privacy · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Exposure model, Proxy Protocol, secrets, per-service IAM, IRSA, production hardening path<br>🇧🇷 Modelo de exposição, Proxy Protocol, segredos, IAM por serviço, IRSA, caminho de endurecimento para produção |
| [07 — Observability and operations · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Visibility sources, runbooks, quick diagnosis, routine<br>🇧🇷 Fontes de visibilidade, runbooks, diagnóstico rápido, rotina |
| [09 — Decisions and lessons · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Evolution by phase, ADRs, engineering problems solved, lessons, production path<br>🇧🇷 Evolução por fases, ADRs, problemas de engenharia resolvidos, lições, caminho para produção |
| [10 — Production audit and optimization · Auditoria e otimização da produção](docs/10-auditoria-e-custos.md) | Method, production architecture, hardening practices applied by area, cost attribution by allocation, capacity analysis, applied result<br>🇧🇷 Método, arquitetura de produção, práticas de endurecimento aplicadas por frente, atribuição de custo por rateio, análise de capacidade, resultado aplicado |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/n8n-lgpd-anonimizacao">⬅️ 🔐 <b>Automação LGPD</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/n8n-automacoes-catalogo"><b>Catálogo de automações n8n</b> ⚡ ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | 📍 **☸️ n8n no Amazon EKS** | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| [🎯 Zé Spot](https://github.com/quintela-bruno/zespot-crm-e-analytics) | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
