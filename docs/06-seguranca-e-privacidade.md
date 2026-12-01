# 06 — Segurança e privacidade

Controles do ambiente de testes (março de 2026), depois encerrado. O endurecimento da instância de produção, com
as práticas em vigor por frente, está resumido em [10](10-auditoria-e-custos.md).

## 1. Modelo de exposição

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    INT["Internet"] --> NLB["NLB<br/>aberto em 80 e 443"]
    NLB -->|"Proxy Protocol v2<br/>preserva o IP real"| NGX["ingress-nginx"]
    NGX -->|"allowlist: faixa da Anthropic<br/>+ IPs do operador"| ED["Editor do n8n"]
    NGX -->|"mesma allowlist"| MCP["Rotas MCP e OAuth"]
    NGX -->|"sem allowlist"| WH["Webhooks"]
    ARGO["UI do Argo CD"] -.->|"sem ingress<br/>só port-forward"| OP["Operador"]
    DB[("PostgreSQL e Redis<br/>só Services ClusterIP, sem ingress")]
    class INT,OP canal
    class ED,MCP,WH app
    class DB dados
    class NLB,ARGO infra
    class NGX seg
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
```

| Superfície | Quem alcança | Controle |
|---|---|---|
| Editor do n8n | IPs na allowlist | `whitelist-source-range` no ingress, TLS, login do n8n |
| Rotas MCP / OAuth | IPs na allowlist (faixa de saída publicada pela Anthropic + operador) | idem, em ingress dedicado |
| Webhooks | qualquer origem | TLS; a autenticação, quando necessária, fica em cada fluxo |
| UI do Argo CD | só quem tem acesso ao cluster | sem ingress; `kubectl port-forward` |
| PostgreSQL e Redis | só pods do cluster | Services `ClusterIP`, nenhum ingress |
| API do Kubernetes | operador autenticado por IAM | endpoint do EKS com autenticação IAM + access entries |

### Por que a allowlist fica no nginx e não no Security Group

O NLB é compartilhado pelos três hosts e o host de webhooks precisa ser público. Um Security Group filtra por
porta e IP, não por host ou caminho; restringir o NLB bloquearia também os webhooks. O filtro foi para o
nginx, que decide por ingress.

### Por que o Proxy Protocol v2 é obrigatório

Com target type `ip`, o NLB faz SNAT e, sem um protocolo adicional, o nginx veria o IP privado do próprio NLB
como origem, o que tornaria a allowlist inútil. Com Proxy Protocol v2 ligado nos dois lados — atributo do target
group no NLB e `use-proxy-protocol` no nginx — o IP real chega no cabeçalho do protocolo. Os dois lados precisam
mudar juntos, por isso as duas configurações estão no mesmo `helm install`.

### TLS

Todos os três ingresses têm TLS com certificados do Let's Encrypt (ClusterIssuer de produção), emitidos e
renovados pelo cert-manager com desafio HTTP-01. O desafio HTTP-01 também é um dos motivos de o NLB ser
internet-facing.

## 2. Segredos

| Segredo | Onde fica | Quem consome |
|---|---|---|
| Chave de criptografia do n8n | Kubernetes Secret da aplicação | main, webhook e worker (variável de ambiente) |
| Usuário e senha do PostgreSQL | mesmo Secret | PostgreSQL, os três processos do n8n e o job de backup |
| Credencial do job de backup | Secret separado | só o CronJob de backup |
| Senha inicial do admin do Argo CD | Secret gerado pelo próprio Argo CD | operador, via `port-forward` |

Regras aplicadas:

- **Nada de segredo no Git.** Desde o primeiro dia, `values.yaml` e templates não contêm segredo: a chave de
  criptografia e a senha do banco vêm de `secretKeyRef`.
- Os Secrets são criados com `kubectl create secret` a partir de um arquivo local ignorado pelo Git.
- O ConfigMap só tem configuração não sensível.

## 3. Identidade e acesso (IAM)

### 3.1 Papéis por componente

| Componente | Mecanismo | Escopo |
|---|---|---|
| EBS CSI Driver | IRSA (service account `ebs-csi-controller-sa`) | política gerenciada da AWS para o driver: criar, anexar, desanexar e apagar volumes e snapshots |
| AWS Load Balancer Controller | IRSA (service account do controller) | política de referência do controller (detalhada abaixo) |
| Karpenter (controller) | IRSA (service account `karpenter`) | política do módulo oficial: lançar e encerrar instâncias, gerenciar launch templates e instance profiles, passar o papel dos nós, ler a fila de interrupção |
| Nós Spot | papel de nó próprio + instance profile | permissões padrão de nó do EKS; entra no cluster por access entry do tipo `EC2_LINUX` |
| Operador | usuário IAM de CLI | access entry com a política de administrador do cluster, escopo de cluster, declarada no Terraform |
| Job de backup | identidade IAM dedicada | gravar, ler e listar apenas no bucket de backup |

Nenhum pod do n8n assume papel AWS: os processos do n8n não têm permissão de nuvem.

### 3.2 Permissões do AWS Load Balancer Controller

A política versionada no repositório corresponde à política de referência publicada para o controller. Em
vez de reproduzi-la, o resumo por serviço:

| Serviço | Ações | Finalidade | Restrição |
|---|---|---|---|
| IAM | criar service-linked role | primeira criação de load balancer na conta | só para o serviço de Elastic Load Balancing |
| EC2 (leitura) | descrever VPCs, subnets, security groups, instâncias, interfaces de rede, tags, AZs, gateways | descobrir onde e como criar o load balancer | — |
| EC2 (escrita) | criar security group, autorizar e revogar regras de entrada, criar e apagar tags | security groups dos load balancers | alteração e remoção só em recursos com a tag de cluster do controller |
| Elastic Load Balancing (leitura) | descrever load balancers, listeners, regras, target groups, saúde, certificados, políticas TLS | reconciliar o estado | — |
| Elastic Load Balancing (criação) | criar load balancer e target group | NLB/ALB a partir de Services e Ingresses | só se a requisição levar a tag de cluster |
| Elastic Load Balancing (alteração) | listeners, regras, atributos, subnets, security groups, registrar e remover targets, apagar | manter o load balancer em sincronia com o cluster | só em recursos marcados com a tag de cluster |
| ACM e certificados IAM | listar e descrever | listeners TLS no load balancer | leitura |
| Cognito | descrever cliente de user pool | autenticação em ALB | leitura |
| WAF, WAFv2, Shield | associar e consultar proteção | proteção de ALB | — |

As condições por tag são o que impede o controller de mexer em load balancers e security groups que ele não
criou.

### 3.3 Acesso ao cluster

O acesso administrativo usa a **API de access entries do EKS**, declarada no Terraform, em vez do ConfigMap
`aws-auth`. Assim, recriar o cluster devolve o acesso ao operador sem passo manual. Os nós do Karpenter também
entram por access entry.

## 4. Proteção de dados

| Item | Controle |
|---|---|
| Volume do PostgreSQL | EBS criptografado em repouso; `reclaimPolicy: Retain` |
| Credenciais dos fluxos | criptografadas pelo n8n com a chave do Secret |
| Backups | bucket privado, acesso por identidade IAM restrita ao bucket |
| Tráfego externo | TLS em todos os ingresses |
| Tráfego interno | dentro da VPC, entre Services do cluster |


## 5. Do laboratório para produção

O ambiente de testes teve escopo de laboratório, sem dado real, e foi encerrado depois de cumprir esse papel. O
resumo técnico entregue ao time de infraestrutura já trazia as camadas de segurança que uma instalação de produção
acrescenta; na instância de produção da empresa, elas fazem parte do endurecimento descrito em
[10](10-auditoria-e-custos.md).

| Camada de produção | Como entra |
|---|---|
| Alta disponibilidade de banco e fila | banco gerenciado ou réplicas, além do backup diário e do dump antes de mudanças |
| Control plane | endpoint privado da API do EKS ou restrito por CIDR |
| Segmentação no cluster | NetworkPolicies por namespace |
| Fila | autenticação no Redis, com a senha vinda do Secret |
| Identidade do backup | IRSA na service account do CronJob, no mesmo padrão dos controllers |
| Acesso ao Argo CD | SSO/OIDC |
| Extensões do n8n | curadoria dos nós da comunidade |
| Cadeia de imagens | espelho no ECR com digest fixado |
