# Inventário NovaPay · (Somente Leitura) · 15/12/2026

Identidade: `arn:aws:iam::<account-id>:user/novapay-agent`, região `us-east-1`.
Servidor legado: `novapay-payouts-legacy` (ligar o servidor), acordado com `novapay legacy start`,
acessado **só via SSM Run Command** (PingStatus `Online`). Nada foi alterado.

Os comandos no servidor foram enviados com o helper `ssm_run` da skill `.claude/skills/ssm-inventory/SKILL.md`.
Segredos foram removidos: onde um arquivo contém senha/token, está escrito "este arquivo contém uma senha".

## Finding 1 - Disk

**Comandos (via SSM):**
```bash
df -h
sudo du -xh / --max-depth=2 2>/dev/null | sort -h | tail -20
sudo du -xh /var/log --max-depth=2 | sort -h | tail -8
sudo ls -lah /var/log/novapay/
grep -rl novapay /etc/logrotate.d/ || echo 'no logrotate rule mentions novapay'
```

**Evidência:**
```
/dev/nvme0n1p1    8.0G  7.4G  612M  93% /
5.5G	/var/log
5.5G	/var/log/novapay
-rw-r--r--.  1 root root 5.5G Dec 15 19:40 payouts-debug.log
2026-12-15T19:40:01-06:00 DEBUG payouts poll ledger=ok queue=0 retry=0 conn=keepalive   (repetido)
no logrotate rule mentions novapay
```
Quem escreve isso (ver Finding 2): `/etc/cron.d/novapay-debug` grava 40 linhas DEBUG a cada 10 minutos em
`/var/log/novapay/payouts-debug.log`, e não existe regra de logrotate para esse arquivo.

**O que significa para a NovaPay:** o disco raiz (8 GB) está 93% cheio, e 5,5 GB são um único log de debug que
só cresce. Quando chegar a 100%, o job das 18:00 não consegue escrever log nem rodar direito, e os comerciantes
(Bean & Bloom) podem **não ser pagos**. O alarme `novapay-legacy-disk-high` só dispara acima de 97% e não tem ação
(ninguém é avisado).

**Recomendação (não executada, precisa de OK da Priya):** desligar o cron `novapay-debug`, criar regra de
logrotate para `/var/log/novapay/*.log`, e então compactar/arquivar o log atual. Prova: `df -h` abaixo de 50%.

## Finding 2 - Timers

**Comandos (via SSM):**
```bash
ls -la /etc/cron.d/
for f in /etc/cron.d/*; do echo "=== $f"; cat "$f"; done
cat /etc/crontab; sudo crontab -l
systemctl list-timers --all --no-pager
sudo grep -n novapay /var/log/novapay/payouts-debug.log | grep -E 'payouts (start|response)' | tail -6
```

**Evidência:**
```
=== /etc/cron.d/novapay-payouts
# NovaPay evening payouts
0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/novapay-payouts >> /var/log/novapay/payouts-debug.log 2>&1
=== /etc/cron.d/payouts-old
# copied from the old box during the 2021 move
0 18 * * * root /usr/bin/python3 /opt/novapay/payouts.py --cron-file /etc/cron.d/payouts-old >> /var/log/novapay/payouts-debug.log 2>&1
=== /etc/cron.d/novapay-debug
*/10 * * * * root for i in $(seq 1 40); do echo "$(date -Is) DEBUG payouts poll ..."; done >> /var/log/novapay/payouts-debug.log
=== /etc/cron.d/novapay-backup
0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1
=== /etc/cron.d/novapay-report
*/5 * * * * root /opt/novapay/report.sh >/dev/null 2>&1
```
`/etc/crontab`: só comentários. `sudo crontab -l`: `no crontab for root`. `systemctl list-timers`: só timers do
sistema (logrotate, sysstat, fstrim, motd, tmpfiles), nenhum da NovaPay.

Pagamentos do dia 2026-12-15 no log (mesmo valor, mesma data, dois IDs diferentes):
```
2026-12-15T18:00:02 DEBUG payouts start cron_file=/etc/cron.d/novapay-payouts ...
2026-12-15T18:00:06 DEBUG payouts response={"payout": {"id": "po_ilk8TzoadC9H", "amount_cents": 17315, "date": "2026-12-15", "bank": "Chase ****6789", ...
2026-12-15T18:00:06 DEBUG payouts response={"payout": {"id": "po_dVKIyUxu5CyA", "amount_cents": 17315, "date": "2026-12-15", "bank": "Chase ****6789", ...
```
Arquivos lidos sem executar: `/opt/novapay/payouts.py` (**este arquivo contém uma senha**: um token na linha 9;
lê também `/etc/novapay/payouts.conf`, que **contém uma senha** e não foi aberto) e `/opt/novapay/report.sh`
(**este arquivo contém uma senha**, linhas 2-3).

**O que significa para a NovaPay:** existem **dois** crons às 18:00 chamando o mesmo `payouts.py`
(`novapay-payouts` e `payouts-old`, cópia de 2021). Cada execução cria um payout novo: a Bean & Bloom recebe
**duas vezes** (17315 centavos = $173.15, duas vezes, em 2026-12-15). É dinheiro saindo em dobro da NovaPay.
O cron `novapay-debug` é a causa do disco cheio (Finding 1).

**Recomendação (não executada):** remover/comentar `/etc/cron.d/payouts-old` (OK da Priya; envolve dinheiro, então
também Mei Chen), conferir no ledger os pagamentos duplicados. Prova: amanhã às 18:00 um único `payouts start`.

## Finding 3 - Open doors

**Comandos:**
```bash
# via SSM
sudo ss -tlnp
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'
# na AWS (HQ)
aws ec2 describe-instances --instance-ids i-xxxxxxxxxxxxxxxx \
  --query 'Reservations[0].Instances[0].[PublicIpAddress,SecurityGroups]'
aws ec2 describe-security-groups --group-ids sg-xxxxxxxxxxxxxxxx --query 'SecurityGroups[].IpPermissions'
```

**Evidência:**
```
LISTEN 0  5    0.0.0.0:8081  0.0.0.0:*  users:(("python3",pid=1827,fd=3))
LISTEN 0  128  0.0.0.0:22    0.0.0.0:*  users:(("sshd",pid=1964,fd=7))
LISTEN 0  128     [::]:22       [::]:*  users:(("sshd",pid=1964,fd=8))
permitrootlogin yes
passwordauthentication no
```
Security group `novapay-legacy-sg` (`sg-080e372f2e5e4a228`):
```
tcp 22   CidrIp 0.0.0.0/0  Description "ssh"
tcp 8081 CidrIp 0.0.0.0/0  Description "admin"
```
IP público: `x.x.x.x`. Página de admin aberta para a internet: **http://x.x.x.x:8081**
(servida por `/opt/novapay/admin.py`).

Resposta HTTP vista de fora (da internet, a partir do HQ, só leitura):
```bash
curl -sI http://x.x.x.x:8081
curl -s -o /dev/null -w 'GET / -> HTTP %{http_code}\n' http://x.x.x.x:8081/
```
```
HTTP/1.0 501 Unsupported method ('HEAD')
Server: BaseHTTP/0.6 Python/3.9.25
GET / -> HTTP 401
```
Ou seja: qualquer pessoa na internet alcança a página (o servidor responde, é um `http.server` do Python 3.9,
sem HTTPS) e ela pede login (`401`), protegida só pela senha fixa no código.

`/opt/novapay/admin.py`: **este arquivo contém uma senha** (usuário e senha do admin fixos no código, uma
credencial padrão fraca; valor não reproduzido aqui; deve ser trocada). A página mostra o comerciante Bean & Bloom,
a conta bancária de payout (mascarada `Chase ******89`) e tem um formulário **"Change payout account"**.

**O que significa para a NovaPay:** três portas abertas:
1. **Porta 8081 (admin) aberta para o mundo inteiro** (0.0.0.0/0), sem HTTPS, com senha fraca fixa no código.
   Quem adivinhar a senha pode trocar a conta bancária para onde vai o dinheiro dos comerciantes.
2. **Porta 22 (SSH) aberta para o mundo inteiro**, e a NovaPay nem usa SSH (acesso é só via SSM).
3. **Login SSH como root permitido** (`permitrootlogin yes`). A senha está desativada (`passwordauthentication no`),
   mas root nunca deveria entrar direto.

**Recomendação (não executada, precisa de OK do Sam Okafor/Segurança):** remover as regras 22 e 8081 de
0.0.0.0/0 no SG, `PermitRootLogin no`, trocar a senha do admin. Prova: SG sem regras 0.0.0.0/0 e `sshd -T`
mostrando `permitrootlogin no`. Desfazer: readicionar as regras (anotadas acima).

## Finding 4 - Backups

**Comandos:**
```bash
# via SSM (o script foi lido, NÃO executado)
sudo cat /opt/novapay/backup.sh
sudo ls -la /var/lib/novapay-payouts-db
sudo ls -la --time-style=long-iso /var/backups/novapay/ | tail -5
# na AWS (HQ)
aws s3 ls s3://novapay-backups-xxxxxxxxxxx/ --recursive | tail -5
aws s3api list-objects-v2 --bucket novapay-backups-xxxxxxxxxxx --query KeyCount
aws s3 ls s3://novapay-backups-old/
```

**Evidência:**
```
#!/bin/bash
cd /var/lib/novapay-payouts-db 2>/dev/null || exit 0
tar czf /var/backups/novapay/payouts-$(date +%F).tar.gz . && aws s3 cp /var/backups/novapay/payouts-$(date +%F).tar.gz s3://novapay-backups-old/ 2>/dev/null

ls: cannot access '/var/lib/novapay-payouts-db': No such file or directory

-rw-r--r--. 1 root root  2071 2026-11-05 15:35 payouts-2026-11-05.tar.gz     <- backup local mais novo
```
S3: o bucket `novapay-backups-xxxxxxxxxxx` existe (us-east-1) e está **vazio** (`KeyCount: null`, `aws s3 ls`
sem saída). O bucket para onde o script envia, `novapay-backups-old`, dá
`An error occurred (AccessDenied) when calling the ListObjectsV2 operation: Access Denied`: não é um bucket da
NovaPay nesta conta. Cron: `0 2 * * * root /opt/novapay/backup.sh >/dev/null 2>&1`.

**O que significa para a NovaPay:** o backup **falha em silêncio todas as noites**:
- a pasta de dados `/var/lib/novapay-payouts-db` não existe, e o script faz `exit 0` (sai como "sucesso");
- o upload vai para um bucket errado (`novapay-backups-old`, não o `novapay-backups-xxxxxxxxxxx`), com erros
  jogados fora (`2>/dev/null`, `>/dev/null`);
- o backup local mais novo é de **2026-11-05**, cerca de 40 dias atrás, e nada está no S3.
Se o servidor (ou o disco, Finding 1) se perder, não há cópia recente dos dados de payout.

**Recomendação (não executada):** descobrir onde estão hoje os dados de payout, corrigir caminho e bucket,
falhar alto (sem `exit 0`, sem `/dev/null`) e criar alarme de idade do backup. Prova: um objeto novo no S3 com
data de hoje e um teste de restauração.

## Finding 5 - API alarms

**Comandos:**
```bash
aws lambda get-function-configuration --function-name novapay-api \
  --query '{Runtime:Runtime,Timeout:Timeout,MemorySize:MemorySize,Handler:Handler,EnvVarNames:keys(Environment.Variables)}'
aws logs filter-log-events --log-group-name /aws/lambda/novapay-api --start-time <7 dias atrás> \
  --filter-pattern '?ERROR ?"Task timed out"' --query 'length(events)'
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/novapay-api
aws cloudwatch describe-alarms --query "MetricAlarms[?Dimensions[?Value=='novapay-api'] || starts_with(AlarmName,'novapay')]"
aws cloudwatch describe-alarms --query "length(MetricAlarms[?Namespace=='AWS/Lambda'])"
aws cloudwatch describe-alarms --alarm-types CompositeAlarm --query 'length(CompositeAlarms)'
aws cloudwatch get-metric-statistics --namespace AWS/Lambda --metric-name Invocations \
  --dimensions Name=FunctionName,Value=novapay-api --period 86400 --statistics Sum  # últimas 24h
```

**Evidência:**
```
Runtime python3.12 · Timeout 15 s · MemorySize 256 MB · Handler novapay_api.handler
EnvVarNames: EVENT_BUS, ACCOUNT_ID, AWS_S3_US_EAST_1_REGIONAL_ENDPOINT, RECEIPTS_BUCKET, BUDGET_NAME,
             LEGACY_TOKEN, BACKUPS_BUCKET          (só nomes; LEGACY_TOKEN é um segredo, valor não lido)
Erros/timeouts nos logs (7 dias): 0
Log group /aws/lambda/novapay-api  retentionInDays: None (nunca expira)
Invocações nas últimas 24h: 44
Alarmes no namespace AWS/Lambda: 0
Alarmes compostos: 0
```
Alarmes `novapay-*` que existem (todos `OK`), nenhum na `novapay-api`, e **nenhum com ação de aviso**
(só o `idle-stop` tem ação, que desliga o servidor):
```
novapay-ledger-throttles     AWS/DynamoDB ThrottledRequests >= 1   Actions: []
novapay-payments-throttles   AWS/DynamoDB ThrottledRequests >= 1   Actions: []
novapay-payouts-throttles    AWS/DynamoDB ThrottledRequests >= 1   Actions: []
novapay-refunds-throttles    AWS/DynamoDB ThrottledRequests >= 1   Actions: []
novapay-legacy-cpu-high      AWS/EC2 CPUUtilization > 90           Actions: []
novapay-legacy-disk-high     NovaPay/Legacy DiskUsedPercent > 97   Actions: []
novapay-legacy-status-check  AWS/EC2 StatusCheckFailed >= 1        Actions: []
novapay-legacy-idle-stop     AWS/EC2 CPUUtilization < 8            Actions: [arn:aws:automate:us-east-1:ec2:stop]
```

**O que significa para a NovaPay:** o checkout (Lambda `novapay-api`) funciona hoje (44 chamadas, 0 erros), mas
**não existe nenhum alarme** de Errors, Throttles ou Duration nela, e nenhum alarme manda aviso para ninguém
(sem SNS/e-mail). Se o checkout quebrar, clientes da Bean & Bloom não conseguem pagar e ninguém da NovaPay fica
sabendo. Extra: os logs da API nunca expiram (custo cresce com o tempo).

**Recomendação (não executada, OK da Priya):** criar um tópico SNS de on-call e alarmes `novapay-api-errors`
(Errors >= 1 em 5 min), `novapay-api-throttles` e `novapay-api-duration` (perto de 15 s), todos com ação no SNS;
definir retenção dos logs. Prova: `describe-alarms` mostrando os alarmes com `AlarmActions` e um teste.

## Status match

Linhas da página de status (`novapay status`, https://xxxxxxxxxxx.cloudfront.net/status):

| Achado | Linha da página de status | Por que explica |
|---|---|---|
| Finding 1 - Disk | `[amber] Legacy server — Disk 93% full` | `/` 93% cheio; 5,5 GB em `/var/log/novapay/payouts-debug.log`, sem logrotate |
| Finding 2 - Timers | `[RED] Payouts — Bean & Bloom was paid twice on 7 evenings` | Dois crons às 18:00 (`novapay-payouts` e `payouts-old`) rodam o mesmo `payouts.py`: dois payouts por noite |
| Finding 3 - Open doors | `[RED] Security — 3 security problems` | (1) 8081 admin aberta a 0.0.0.0/0 com senha fixa, (2) 22 aberta a 0.0.0.0/0, (3) `permitrootlogin yes` |
| Finding 4 - Backups | `[RED] Data — Last payouts backup 40 days ago` | Último backup local 2026-11-05; script sai com `exit 0` (pasta não existe) e envia para bucket errado; S3 vazio |
| Finding 5 - API alarms | `[amber] Checkout — Checkout works, but nobody is told if it breaks` | `novapay-api` sem nenhum alarme e nenhum alarme NovaPay com ação de aviso |

Outras linhas: `[green] Cost — $0.02 this month` (dentro do orçamento de $50) e
`[grey] Agents — Your AWS agents arrive in Module 5` (ainda não se aplica).

**Segredos encontrados (para rotação):**

- `/opt/novapay/admin.py`: este arquivo contém uma senha (credencial do admin fixa no código, porta 8081 pública). Trocar.
- `/opt/novapay/payouts.py` e `/opt/novapay/report.sh`: estes arquivos contêm uma senha/token.
- `/etc/novapay/payouts.conf` (modo 600): contém uma senha; não foi aberto.
- Lambda `novapay-api`, variável `LEGACY_TOKEN`: segredo em variável de ambiente; só o nome foi lido.