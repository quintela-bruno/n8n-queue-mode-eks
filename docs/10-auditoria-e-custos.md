# 10 — Auditoria AWS e otimização da instância de produção

Em agosto de 2026, cinco meses depois do ambiente de testes, foi feita uma auditoria de governança da **instância
de produção** do n8n: inventário dos serviços AWS que a sustentam, postura de segurança, atribuição de custo e uso
real de capacidade. A partir dela saiu uma mudança de capacidade, aplicada no mesmo mês, que consolidou o pool de 4
para 2 nós sem mudar réplicas nem limits, e um plano de endurecimento cujas recomendações foram **todas aplicadas**.

Este documento resume método, arquitetura levantada, práticas de endurecimento por frente e resultado. As práticas
aparecem por categoria, sem detalhes de configuração; nomes de recursos, contas, domínios e endereços foram omitidos.

## 1. Método

| Regra | Como foi cumprida |
|---|---|
| Somente leitura | chamadas de leitura na AWS CLI, `kubectl get/describe`, leitura do ambiente real dos pods, consultas `select` no banco do n8n |
| Nada inferido de documentação | cada recurso confirmado por chamada de API ou query |
| Escopo fechado | a conta é compartilhada; recursos de outros projetos foram identificados e excluídos, mas a infraestrutura compartilhada da qual o n8n depende entrou |
| Segredos nunca impressos | a senha do banco foi usada para consultar e não foi exibida nem persistida |
| Varredura de regiões | serviços verificados nas regiões com recursos na conta; o n8n existe só em us-west-2 |
| Custo atribuído | AWS Cost Explorer (`UnblendedCost`, mês fechado) e rateio por reserva de capacidade (§4) |
| Uso medido | cgroup v2 de cada container e tabelas de execução do próprio n8n |

## 2. Arquitetura levantada em produção

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph Entrada["Entrada compartilhada   "]
        NLB["NLB internet-facing<br/>compartilhado com outras aplicações"]
        NGX["ingress-nginx público do cluster"]
        DNS["Route 53 + external-dns"]
        CM["cert-manager"]
    end

    subgraph EKS["Cluster EKS compartilhado — Kubernetes 1.35, endpoint privado   "]
        subgraph NS["Namespace do n8n   "]
            MAIN["main ×1"]
            WK["workers ×4"]
            WH["webhook ×1"]
            RD[("Redis — StatefulSet ×1<br/>EBS gp3 8 GiB")]
            HPA["3 HPAs por CPU"]
        end
        KARP["Karpenter<br/>NodePool on-demand r6a.large"]
    end

    subgraph RedeCentral["Rede de uma conta central (compartilhada via AWS RAM)   "]
        VPC1["VPC do cluster"]
        TGW["Transit Gateway"]
        VPC2["VPC do banco"]
    end

    RDS[("RDS PostgreSQL 16<br/>db.t4g.small, 30 GiB gp3")]
    HUB["Docker Hub<br/>(imagens)"]

    NLB --> NGX --> MAIN
    NGX --> WH
    MAIN --> RD
    WH --> RD
    RD --> WK
    MAIN --> RDS
    WK --> RDS
    WH --> RDS
    VPC1 --- TGW --- VPC2
    RDS -.-> VPC2
    NS -.-> VPC1
    KARP -.-> NS
    DNS -.-> NLB
    CM -.-> NGX
    NS -.-> HUB
    class MAIN,WK,WH app
    class RD,RDS dados
    class NLB,NGX,DNS,KARP,HPA,VPC1,TGW,VPC2 infra
    class CM seg
    class HUB ext
    style Entrada fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EKS fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style NS fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style RedeCentral fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

| Camada | O que foi confirmado |
|---|---|
| Compute | namespace dedicado num cluster EKS compartilhado por cerca de duas dezenas de namespaces; 7 pods (1 main, 4 workers, 1 webhook, 1 Redis); nós `r6a.large` on-demand provisionados por Karpenter e compartilhados com outras aplicações |
| Banco | RDS PostgreSQL 16, `db.t4g.small`, 30 GiB gp3, criptografado com chave gerenciada pela AWS |
| Fila | Redis em StatefulSet de uma réplica, com volume EBS próprio |
| Rede | VPCs e Transit Gateway de outra conta, recebidos por AWS RAM; o cluster e o banco ficam em VPCs diferentes |
| Entrada | NLB, ingress-nginx, cert-manager e external-dns, todos compartilhados |
| Imagens | n8n e Redis vindos do Docker Hub, com tag fixa |
| Escalonamento | HPA por CPU no main (1–1), workers (2–4) e webhook (1–2) |

**13 serviços AWS em uso:** EKS, EC2, EBS, RDS, Elastic Load Balancing, Route 53, VPC, RAM, Transit Gateway,
S3, IAM, KMS e CloudWatch. Para fechar o escopo, também foi confirmado o que não faz parte da instância, como os
serviços de IA da AWS: os fluxos usam LLMs externos (OpenAI, Gemini, Anthropic, entre outros).

Um detalhe de diagnóstico que vale registrar: consultar o Transit Gateway pela conta do n8n devolve
`InvalidTransitGatewayID.NotFound`, embora o tráfego passe por ele. É a resposta padrão da AWS para um recurso
de outra conta que a identidade não pode descrever, não um sinal de recurso apagado.

### Escala da instância

| Métrica | Valor (agosto de 2026) |
|---|---|
| Workflows | cerca de 230, dos quais cerca de 70 ativos |
| Execuções retidas | cerca de 10 mil (janela de 7 dias) |
| Credenciais | cerca de 100, em 35 tipos |
| Tamanho do banco | cerca de 8 GB, 92% em dados de execução e 7% em binários |
| Nós mais usados nos fluxos | Code, HTTP Request, Set, Google Sheets, If, AI Agent, Slack, OpenAI |

## 3. Endurecimento aplicado

A auditoria terminou com **18 recomendações**, priorizadas por impacto e por "onde se faz" (cluster, RDS, IAM,
Route 53, CloudWatch, n8n), e **todas foram aplicadas**. A auditoria periódica entra como prática de governança da
plataforma: inventário confirmado por API, comparação com as boas práticas de cada serviço e endurecimento contínuo.
O estado resultante, por frente:

| Frente | Prática em vigor |
|---|---|
| Recuperação | backup lógico do banco protegido, retenção de snapshots ampliada, banco e volume da fila cobertos por política de backup |
| Segredos | chave de criptografia do n8n no padrão recomendado; segredos no cofre de segredos do cluster; credenciais de nuvem dos fluxos com rotação |
| Exposição | só os webhooks no host público; editor, API e demais rotas restritos |
| Autenticação | MFA no acesso ao editor |
| Identidade | identidades de serviço com menor privilégio e sem credencial de longa duração |
| Resiliência | redundância no banco, PDB nos workers e réplicas do ingress (ver §5.6) |
| Observabilidade | logs em destino durável e alarmes mínimos |
| Higiene | registros DNS com dono, tags de imagem fixas, validação de certificado na conexão com o banco, nós da comunidade revisados |

Recuperação em duas camadas: os **workflows** são versionados diariamente em repositórios Git privados por fluxos
de backup do próprio n8n (ver `n8n-automacoes-catalogo` neste portfólio); **credenciais**,
execuções e configurações ficam cobertas pelo backup do banco.

## 4. Atribuição de custo

### 4.1 Método de rateio

A conta é compartilhada e não tinha *cost allocation tags* ativas (é conta-membro de uma organização, e a
ativação depende da conta pagadora), nem dados por recurso no Cost Explorer. A atribuição foi feita em duas
partes:

| Tipo | Itens | Critério |
|---|---|---|
| Medição direta | instância RDS do n8n | recurso exclusivo do projeto |
| Rateio | EC2, control plane do EKS, NAT, EBS, NLB, CloudWatch, IPv4 | soma dos `requests` de CPU e memória por namespace (média das duas dimensões), com o overhead de plataforma redistribuído entre os inquilinos |

O documento declarou as limitações (o total é firme; a fronteira entre projetos tem incerteza), mostrou a
sensibilidade a outra chave de rateio e recomendou ativar as tags de alocação, que já existiam nos recursos.

### 4.2 O que o rateio mostrou

| Componente | Peso no custo do n8n |
|---|---|
| EC2 (compute dos nós), por rateio de reserva | dominante |
| Control plane do EKS, NAT, EBS, CloudWatch, load balancer, IPv4 | parcela rateada da infraestrutura compartilhada |
| RDS | pequeno |
| Backup | desprezível |

A maior parte do custo vinha de compute e infraestrutura de cluster, não do banco nem do backup. O n8n era o
maior reservador de CPU e memória do pool compartilhado: a alavanca estava na **reserva de capacidade**.

## 5. Análise de capacidade

### 5.1 Reservado contra usado

| | Reservado (`requests`) | Usado de verdade | Aproveitamento |
|---|---|---|---|
| CPU | 3,10 vCPU | 0,049 vCPU (média de 28 dias) | 1,6% |
| Memória | 14,1 GiB | 6,7 GiB (pico de 28 dias: 9,75 GiB) | 47% (pico 69%) |

CPU medida por `usage_usec ÷ uptime` no cgroup de cada container, confirmada por uma segunda amostra de 60 s;
memória por `memory.peak`.

### 5.2 Demanda real de execução

| Medida | Valor |
|---|---|
| Pico de execuções simultâneas, 7 dias (varredura execução a execução, cerca de 10 mil) | 11 |
| p99 / p95 / média de simultaneidade, 7 dias | 8 / 3 / 1,06 |
| Duração das execuções | mediana 2 s, p95 16 s, máximo 82 min |
| Pico em 8 meses (2.279 horas, tabela horária de runtime do n8n) | 36,5, concentrado em janeiro e fevereiro, sempre à meia-noite |
| Pico nos 6 meses seguintes | 8,2 |
| Capacidade instalada | 4 workers × 10 execuções simultâneas = 40 slots |

### 5.3 A conclusão contraintuitiva

Cortar workers **não economizava nada**. O número de nós que o Karpenter mantém é decidido pela soma dos
`requests` de todos os inquilinos do pool, não pelo número de pods. Com os requests otimizados, manter 4, 3 ou
2 workers dava os mesmos 2 nós — e os outros inquilinos, sozinhos, já exigiam 2 nós. A alavanca era a
**reserva de CPU**, não a quantidade de pods.

### 5.4 Mudança proposta

Só `requests`. Nenhum `limit` mudou (o pod continua podendo usar até 2 vCPU quando precisa), nenhuma réplica
mudou.

| Workload | CPU request | Memória request | Justificativa (uso medido em 28 dias) |
|---|---|---|---|
| main | 500m → **250m** | 4 GiB → **3 GiB** | CPU média 3m; memória pico 2,47 GiB |
| workers (×4) | 500m → **100m** | 2 GiB (mantida) | CPU 4–11m; um worker chegou a 2,13 GiB, então memória não foi tocada |
| webhook | 500m → **100m** | 2 GiB → **1 GiB** | CPU 1–8m; memória pico 0,44 GiB |
| Redis | 100m (mantido) | 128 MiB (mantida) | melhor aproveitamento do namespace |
| **Total** | **3,10 → 0,85 vCPU** | **14,1 → 12,1 GiB** | |

O main ficou em 250m, e não nos 150m da primeira versão, porque as duas opções caíam no mesmo número de nós:
mesma conta, mais folga no startup (carga de cerca de 230 workflows, a fase mais intensa em CPU).

Ressalva metodológica declarada: a CPU foi medida como média, não como pico. Como `requests` define o peso do
container no cgroup sob contenção, o ponto a observar no primeiro rollout era o startup do main.

### 5.5 Conta de nós

Cada `r6a.large` oferece 1.930m alocáveis, dos quais 180m vão para DaemonSets: sobram 1.750m úteis.

| Nós | Reserva / alocável | Cabe? | Absorve a saída de um nó? |
|---|---|---|---|
| 1 | 2.850m em 1.750m | não | — |
| 2 | 83% | sim | com reposição em 1–2 min (o Karpenter cria outro nó) |
| 3 | 59% | sim | sim |

Recomendação: 2 nós, com reposição automática pelo Karpenter em 1–2 min se um nó sair (main e webhook já operavam
com réplica única); 3 nós se o requisito fosse absorver a saída de um nó sem nenhuma espera.

### 5.6 Proteções antes de aplicar

| Ideia | Veredito | Motivo |
|---|---|---|
| Anotar os workers com `karpenter.sh/do-not-disrupt` | descartada | o Karpenter não consolidaria nenhum nó com worker, e a economia não aconteceria |
| Só aumentar o graceful shutdown do n8n | descartada | o chart não expõe `terminationGracePeriodSeconds`; o Kubernetes mata o pod em 30 s de qualquer jeito |
| **PodDisruptionBudget com `maxUnavailable: 1` nos workers** | **adotada** | permite a consolidação, mas drena um worker por vez |
| Fixar `minReplicas: 4` no HPA dos workers | adotada | garante a capacidade de execução dos workers independentemente da métrica de CPU, que não reflete a carga do n8n |
| Subir o ingress público do cluster para 2 réplicas | adotada | ele divide os nós com o n8n; com 2 réplicas, a consolidação de um nó não interrompe o tráfego público do cluster |

Todas as mudanças foram feitas por pull request no repositório GitOps da plataforma (um `kubectl edit` seria
revertido pelo self-heal do Argo CD), com o estado anterior registrado para reversão.

## 6. Resultado aplicado

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    A["Antes<br/>4 nós r6a.large<br/>3,10 vCPU reservadas"] --> B["Requests reduzidos<br/>+ PDB + ingress ×2"]
    B --> C["3 nós<br/>consolidação aguardando revisão"]
    C --> D["Anotação de proteção revista<br/>com o serviço vizinho<br/>(decisão documentada)"]
    D --> E["2 nós<br/>0,85 vCPU reservadas"]
    class B,C app
    class D seg
    class A obs
    class E destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- Requests aplicados sem incidente; todos os pods `Running`. O Redis ficou cerca de 10 s em `Pending` com
  `Multi-Attach error`, comportamento esperado de StatefulSet com volume EBS trocando de nó.
- A consolidação estabilizou primeiro em 3 nós: dois deles hospedavam pods do DescoFlow (ver
  `descoflow-atendimento-omnichannel-ia` neste portfólio) com `karpenter.sh/do-not-disrupt`, colocada para proteger
  WebSockets e jobs em andamento. Sendo réplica única, PDB não se aplicava. A anotação foi revista com o
  trade-off explícito entre consolidação e proteção de sessões longas, e a decisão ficou documentada nos values do
  serviço.
- Final: **2 nós**, os 4 workers distribuídos 2 por zona (respeitando o `topologySpreadConstraints` do chart).
- **Dois nós `r6a.large` on-demand a menos** no pool, com os mesmos 7 pods, as mesmas réplicas e os mesmos
  limits.
- Ponto de acompanhamento: o bin-packing deixou um dos dois nós com 97% da CPU reservada, por causa de uma
  ferramenta de outro time que reservava 1 vCPU. O ajuste proposto não exige nó adicional.

## 7. Alinhamento da AMI dos nós com o control plane

A análise da consolidação incluiu a revisão do EC2NodeClass do Karpenter. O control plane tinha sido atualizado
para 1.35, e a seleção de AMI precisava acompanhar o upgrade: o alias da linha 1.33 não tem parâmetro público
correspondente na 1.35. A revisão passou a checar também a geração observada do EC2NodeClass, e não só o status
`Ready`, como forma de confirmar que a configuração vigente é a mais recente.

| Opção | Efeito | Escolha |
|---|---|---|
| Fixar as AMIs atuais por ID (x86 e ARM), com `amiFamily` explícito | provisionamento garantido de imediato, zero drift, nenhum nó substituído; mantém o kubelet na versão atual dos nós | adotada como etapa intermediária |
| Migrar para a AMI da 1.35 | nós alinhados ao control plane; marca todos os nós como drifted e rola o cluster inteiro | planejada para janela dedicada |
| Usar o alias `latest` | cada AMI nova da AWS gera drift e um roll não pedido | descartada |

O ajuste é um CRD versionado no repositório GitOps, não Terraform.

## 8. Próximos passos recomendados

Evoluções recomendadas pela auditoria, além do endurecimento já aplicado (§3).

| Passo | Por quê |
|---|---|
| Instalar o metrics-server (com `nodeSelector` e `tolerations`, porque todos os NodePools do cluster têm taint) | dar métrica de recursos aos HPAs; não exige nó adicional |
| Trocar o HPA por CPU por **KEDA com scaler da fila do Redis** | a carga do n8n é concorrência de I/O (HTTP, planilhas, LLM), não CPU: a profundidade da fila é o indicador certo. O chart já tinha template de KEDA |
| `terminationGracePeriodSeconds` configurável no chart + graceful shutdown do n8n | proteger execuções longas (até 82 min) durante drenagem |
| Limites no NodePool on-demand | manter a economia sob controle mesmo com o crescimento de outros inquilinos do pool |
| Ativar cost allocation tags | trocar o rateio por custo faturado |
