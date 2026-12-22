# Achados de Infra & Operations · NovaPay - 16/12/2026
**Base:** `ops/INVENTORY.md` e `ops/RUNBOOK.md` 

**Problemas identificado** no servidor legado de repasses (`novapay-payouts-legacy`) e na API de checkout
(`novapay-api`). Um deles já custou dinheiro: a Bean & Bloom recebeu o repasse **em dobro em 7 noites**.
Nada foi alterado; para cada correção necessita de aprovação. As provas estão em `ops/INVENTORY.md`.

A ordem é do maior risco para o menor:

## 1. Portas abertas (risco de roubo de dinheiro)
- **O problema:** a página de administração (porta 8081) está aberta para qualquer pessoa na internet, sem HTTPS
  (sem criptografia), protegida só por uma senha fixa escrita no código (`/opt/novapay/admin.py` contém uma senha).
  Essa página tem o formulário "Change payout account", que troca a conta bancária que recebe os repasses. Além disso, a porta 22 (SSH,
  acesso remoto) também está aberta para a internet, e o login direto como root (o usuário com todo o poder) é permitido.
- **Para o dinheiro e os clientes:** quem adivinhar a senha pode desviar os repasses da Bean & Bloom para outra
  conta. O comerciante fica sem receber e a NovaPay perde o dinheiro e a confiança. Não sabemos ainda se alguém entrou.
- **Linha da página de status:** `[RED] Security — 3 security problems`
- **Ficha:** `Ficha 3 - Portas abertas` (primeiro guarda os logs de acesso como prova, depois fecha as portas).
- **Quem aprova:** Sam Okafor (segurança, tudo que é público) e você (servidor legado). Mei Chen confere se alguma conta bancária foi trocada.

## 2. Repasses em dobro (dinheiro já perdido)
- **O problema:** dois agendamentos (crons, tarefas automáticas) rodam o mesmo programa de repasse às 18:00:
  `novapay-payouts` (o oficial) e `payouts-old` (cópia esquecida de 2021). Cada um cria um repasse novo.
- **Para o dinheiro e os clientes:** em 2026-12-15 a Bean & Bloom recebeu 17315 centavos ($173.15) duas vezes.
  A página de status conta 7 noites assim. Se o valor foi o mesmo em todas, são 121205 centavos ($1,212.05) pagos a mais.
  Mei Chen precisa confirmar o valor exato no ledger (o livro-razão, registro oficial de pagamentos). O problema se repete toda noite até ser corrigido.
- **Linha da página de status:** `[RED] Payouts — Bean & Bloom was paid twice on 7 evenings`
- **Ficha:** `Ficha 2 - Repasses em dobro` (desativa só a cópia antiga; nenhum estorno é feito por nós).
- **Quem aprova:** você e Mei Chen (Engineering Manager, Payments), porque mexe com dinheiro.

## 3. Backups (nenhuma cópia que funcione)
- **O problema:** o backup das 02:00 falha em silêncio: a pasta de dados que ele copia não existe, ele envia para
  um bucket (pasta de arquivos na nuvem) errado, que não é da NovaPay, e descarta as mensagens de erro. O último
  backup local é de 2026-11-05 e o bucket certo (`novapay-backups-<account-id>`) está vazio.
- **Para o dinheiro e os clientes:** se o servidor ou o disco se perder, perdemos o histórico de repasses dos
  comerciantes e não temos como provar o que foi pago.
- **Linha da página de status:** `[RED] Data — Last payouts backup 40 days ago`
- **Ficha:** `Ficha 4 - Backups`
- **Quem aprova:** você. Sam Okafor se o bucket ou as permissões precisarem mudar; Rachel Kim (CFO) se surgir custo     mensal.

## 4. Disco (o repasse das 18:00 pode falhar)
- **O problema:** o disco principal está 93% cheio. 5,5 GB são um único log de debug (`payouts-debug.log`) que
  cresce sem limite, sem regra de limpeza automática. O alarme de disco só dispara acima de 97% e não avisa ninguém.
- **Para o dinheiro e os clientes:** com o disco a 100%, o repasse das 18:00 pode não rodar e a Bean & Bloom e
  outros comerciantes ficam sem receber. Esse log também é a prova dos repasses em dobro: ele será guardado antes de ser esvaziado.
- **Linha da página de status:** `[amber] Legacy server — Disk 93% full`
- **Ficha:** `Ficha 1 - Disco`
- **Quem aprova:** você. Se o bucket de evidências não tiver versionamento (guardar versões antigas dos arquivos), Sam Okafor aprova antes.

## 5. Alarme da API (ninguém fica sabendo se o checkout quebrar)
- **O problema:** o checkout (`novapay-api`) funciona hoje (44 chamadas e 0 erros), mas não tem nenhum alarme, e
  nenhum alarme da NovaPay manda aviso para alguém (e-mail ou plantão).
- **Para o dinheiro e os clientes:** se o checkout parar, os clientes da Bean & Bloom não conseguem pagar, o
  comerciante perde vendas e a NovaPay só descobre quando alguém reclamar.
- **Linha da página de status:** `[amber] Checkout — Checkout works, but nobody is told if it breaks`
- **Ficha:** `Ficha 5 - Alarme da API`
- **Quem aprova:** você (alarmes e plantão). Rachel Kim também aprova se passarmos de 10 alarmes, porque aí sai do nível gratuito (cerca de 10 centavos por mês a mais).