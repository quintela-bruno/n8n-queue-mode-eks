# 01 — Visão geral e escopo

## Contexto

O n8n é a plataforma de automação usada pelo time de dados e por outras áreas da empresa: integrações com
data warehouse, planilhas, Slack, CRMs, LLMs e APIs internas (ver `n8n-automacoes-catalogo` neste
portfólio). A instância de produção roda em um cluster EKS compartilhado, mantido pela plataforma de dados,
ao lado de outras aplicações.

Em março de 2026 havia três motivações concretas:

1. **Conectar o Claude ao servidor MCP do n8n.** O time queria usar o Claude como cliente MCP do n8n
   (consultar e acionar fluxos a partir do assistente), o que exigia ajustar ingress, timeouts e rotas sem
   afetar a produção.
2. **Autonomia para experimentar.** Testes de infraestrutura (versão do n8n, ingress, variáveis de ambiente)
   pediam um ambiente próprio, separado da plataforma mantida por outro time.
3. **Dúvida sobre a arquitetura certa e o custo dela.** O n8n suporta *queue mode* (processos separados para
   editor, webhooks e workers, com fila em Redis). Era preciso montar essa arquitetura do zero, entender cada
   peça e medir se os workers podiam rodar em instâncias Spot.

## O projeto

Um ambiente n8n independente, criado do zero em uma conta AWS da empresa, inteiramente descrito como código:
Terraform para a rede e o cluster, Helm para os manifestos do n8n, Argo CD para entrega contínua (GitOps) e
Karpenter para provisionar nós Spot sob demanda para os workers.

O trabalho teve duas frentes, em momentos diferentes:

| Frente | Período | O que é |
|---|---|---|
| Ambiente de testes em queue mode | março de 2026, depois encerrado | cluster EKS próprio, construído em duas fases (detalhes em [02](02-arquitetura.md) e [05](05-infraestrutura-e-deploy.md)) |
| Auditoria e otimização da instância de produção | agosto de 2026 | inventário de serviços AWS, recomendações de endurecimento (todas aplicadas) e uma otimização de capacidade que consolidou o pool de 4 para 2 nós (detalhes em [10](10-auditoria-e-custos.md)) |

## Objetivos

| Objetivo | Como foi atendido |
|---|---|
| Conectar o Claude ao n8n por MCP | ingress dedicado para as rotas MCP, com buffering desligado e timeouts longos, liberado só para a faixa de saída publicada pela Anthropic e para os IPs do operador |
| Ter autonomia para testar | cluster próprio, recriável com `terraform apply` + dois scripts de bootstrap |
| Usar a arquitetura correta | queue mode completo: main, webhook, workers, Redis e PostgreSQL, cada um em seu Deployment |
| Reduzir custo mantendo estabilidade | workers em nós Spot provisionados pelo Karpenter; componentes com estado ou críticos em nó on-demand |
| Não expor segredos | nenhum segredo no Git; Kubernetes Secrets criados fora do repositório |
| Ter recuperação básica | dump diário do PostgreSQL para S3 com retenção dos 30 últimos |

## Público

| Quem | Como usa |
|---|---|
| Time de dados | editor web do n8n para criar e manter fluxos |
| Claude (Desktop e conectores) | cliente MCP do n8n, pelas rotas MCP do ingress |
| Serviços externos | chamam os webhooks públicos dos fluxos |
| Time de infraestrutura | recebeu um resumo técnico da arquitetura para avaliação |

## Escopo

**Dentro**

- Rede (VPC com subnets públicas e privadas em duas zonas de disponibilidade, um NAT gateway).
- Cluster EKS 1.31 com node group gerenciado on-demand e NodePool Spot do Karpenter.
- Entrada HTTP(S): NLB internet-facing criado pelo AWS Load Balancer Controller, ingress-nginx com Proxy
  Protocol v2, TLS automático com cert-manager e Let's Encrypt.
- Chart Helm próprio com todos os manifestos do n8n (ConfigMap, Deployments, Services, Ingresses,
  StorageClass, PVC, CronJob de backup, EC2NodeClass e NodePool do Karpenter).
- GitOps com Argo CD (auto-sync, prune, self-heal).
- IAM com IRSA para os controllers do cluster e acesso administrativo pela API de access entries do EKS.
- Backup diário do banco e runbooks de operação (atualizar o n8n, desligar e religar o cluster, restaurar).
- Auditoria de serviços AWS e otimização de capacidade da instância de produção (agosto de 2026).

**Fora**

- Alta disponibilidade do banco e da fila (PostgreSQL e Redis com uma réplica cada, decisão consciente para
  um ambiente de testes).
- Stack de observabilidade dedicada (Prometheus, Grafana, coleta de logs).
- NetworkPolicies e SSO no editor do n8n.
- Migrar a produção para este cluster: o ambiente serviu de laboratório e de referência e depois foi encerrado.

## Requisitos

**Funcionais**

- Editor do n8n acessível por HTTPS em um domínio próprio.
- Webhooks públicos em um segundo domínio, separados do editor.
- Endpoint MCP utilizável pelo Claude.
- Execuções processadas por workers a partir de uma fila, sem rodar no processo do editor.

**Não funcionais**

- Recriar o ambiente inteiro a partir do repositório, em ordem documentada.
- Preservar o IP real do cliente até o ingress (pré-requisito da allowlist).
- Certificados emitidos e renovados sem intervenção.
- Workers tolerantes a interrupção de instância Spot; banco, fila, editor e webhooks fora do Spot.
- Volume do banco criptografado e protegido contra exclusão acidental.
- Custo baixo para um ambiente de testes: Spot no worker, NAT único e possibilidade de desligar o compute
  quando não estiver em uso.
