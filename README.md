![Capa](imagens/NOVAPAY - CAPA.png)

# NovaPay — Avaliação de Infraestrutura na AWS conduzida com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · AWS Systems Manager ·
CloudWatch · Linux · Git/GitHub

![Arquitetura da solução](imagens/Arquitetura.png)

## O problema
Uma plataforma de pagamentos de um cenário real de fintech, implantada na minha própria conta AWS: um app serverless (API Gateway, Lambda, DynamoDB, S3) mais um servidor legado no EC2 que paga os lojistas toda noite. Sem documentação, sem inventário, e o administrador anterior tinha saído. O pedido da liderança de engenharia: "Me diz o que
a gente tem."

## O que eu fiz
- Dirigi um time de agentes de IA (Claude Code), cada um definido como um arquivo em `.claude/agents/`, e escrevi a memória do agente (`CLAUDE.md`) com as regras: somente leitura, nunca mostrar um segredo, planejar primeiro e esperar o meu OK.
- Coloquei o agente `infra-engineer` para avaliar o servidor legado pelo AWS Systems Manager (SSM Run Command: sem senhas, sem chaves SSH) e o lado serverless no CloudWatch (métricas, logs e alarmes das Lambdas).
- Revisei cada plano antes de aprovar e conferi cada achado.
- Coloquei um segundo agente, independente, o `security-reviewer`, para revisar o runbook.

## Resultados
- **6 riscos operacionais encontrados**, cada um ligado a uma linha da página de status da plataforma:

| # | Risco | Evidência | Impacto |
|---|---|---|---|
| 1 | Disco 93% cheio (um log de debug que nunca para) | `df -h` pelo SSM | Quando enche, os pagamentos param |
| 2 | Rotina de pagamentos agendada duas vezes | dois agendamentos em `/etc/cron.d` | Lojistas pagos duas vezes: [$ valor] em [N] noites |
| 3 | SSH aberto para a internet com login de root, e uma página de admin antiga na porta 8081 com senha padrão | security group + configuração do `sshd` | Qualquer um pode tentar entrar, ou mudar para onde vão os pagamentos |
| 4 | Backups parados há 90 dias, e nenhum saiu do servidor | pasta de backups + bucket de backups vazio | Não tem como recuperar os dados |
| 5 | A API não tem nenhum alarme | alarmes do CloudWatch | Se o checkout quebrar, ninguém é avisado |

- **Runbook de incidentes:** `RUNBOOK.md`, um cartão por risco (sintoma, como confirmar, correção segura, como verificar, quem chamar), validado por um segundo agente de revisão de segurança, independente.
- **Plano de correção priorizado:** `FINDINGS.md`, uma página para a liderança de engenharia, ordenado por risco, em termos de negócio (dinheiro, clientes, dados).

## Evidências
| O que mostra | Print |
|---|---|
| O plano do agente e a minha aprovação | ![plano](01-plan-and-go.png) |
| Os agentes e o CLAUDE.md no repositório | ![agentes](02-agents-and-claude-md.png) |
| Os comandos somente leitura no servidor legado pelo SSM | ![ssm](03-ssm-commands.png) |
| O inventário e um cartão do runbook | ![runbook](05-runbook-card.png) |
| Os achados ao lado da página de status | ![achados](06-findings-and-status.png) |

## Como funciona
1. A plataforma roda na minha conta AWS (uma stack do CloudFormation).
2. O agente tem a identidade dele na AWS, limitada e somente leitura.
3. Eu passo a avaliação para o agente `infra-engineer`, reviso o plano e aprovo.
4. Eu reviso o inventário, o runbook e os achados, e faço o commit.

## O que eu aprendi
- [uma coisa sobre dirigir agentes de IA]
- [uma coisa sobre revisar o plano de um agente e conferir os achados]
- [uma coisa sobre servidores legados, runbooks ou resposta a incidentes]

---
[Seu nome] · [link do seu LinkedIn] · [link do seu artigo no Medium]

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
