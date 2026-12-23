# Runbook NovaPay

Este runbook tem uma ficha para cada problema conhecido da NovaPay (ver `ops/INVENTORY.md`). Cada ficha diz como
você **nota** o problema, como **confirma** sem mexer em nada, como **corrige** com segurança, como **confere**
que a correção funcionou e **quem chamar**. Foi escrito para ser seguido às 2 da manhã por quem nunca viu a NovaPay.

**Regras (do `POLICY.md`):**
- **Nada em "Correção segura" é executado sem o OK do humano** (falando pelo aprovador da ficha). "Confirmar" e
  "Conferir" são só leitura e podem ser feitos a qualquer hora.
- **Nunca mostre um segredo.** Arquivos com senha/token são citados só pelo nome:
  `/opt/novapay/admin.py`, `/opt/novapay/payouts.py`, `/opt/novapay/report.sh`, `/etc/novapay/payouts.conf`,
  e a variável `LEGACY_TOKEN` da Lambda `novapay-api`. Nunca faça `cat` neles.
- Só recursos NovaPay (`novapay-*` ou tag `project=novapay`), só `us-east-1`. Recurso criado ganha as tags
  `project=novapay` e `managed-by=hand`.
- Dinheiro é sempre inteiro em **centavos** (`17315` = $173.15), nunca float.
- Nunca rode `novapay reset`, `novapay destroy` ou `novapay handover`: só o humano digita.
- Uma mudança por vez. Anote o que fez (comando + saída, sem segredos) em `ops/` e no `CLAUDE.md`.

### Antes de qualquer ficha que mexe no servidor legado

O servidor `novapay-payouts-legacy` fica desligado quase sempre e se desliga sozinho após 30 minutos ocioso.
Acesso **só via SSM**, nunca SSH. Prepare a sessão (skill `.claude/skills/ssm-inventory/SKILL.md`):
```bash
novapay legacy start      # acorda o servidor (espere ~1 min)
ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=novapay-payouts-legacy" "Name=tag:project,Values=novapay" \
            "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=$ID" \
  --query 'InstanceInformationList[0].PingStatus' --output text      # precisa dizer: Online
ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
# defina a função ssm_run copiando da seção 2 da skill ssm-inventory
```
Se `ID` vier `None`, espere um minuto e tente de novo. Se os comandos começarem a falhar no meio, o servidor
desligou: rode `novapay legacy start` outra vez. "Access denied" em tudo: pare e avise o humano.

**Evite mexer no servidor entre 17:45 e 18:15 (horário do servidor, CST):** é a hora dos repasses.

---

## Ficha 1 - Disco

Sintoma: página de status `[amber] Legacy server — Disk ...% full`; ou o alarme `novapay-legacy-disk-high`
(dispara acima de 97%, hoje sem ação de aviso). Disco cheio = o job das 18:00 pode falhar e os comerciantes
não são pagos.

Confirmar: (só leitura, via SSM)
```bash
ssm_run "df -h /"                                         # Use% alto (ex.: 93%) confirma
ssm_run "sudo du -xh /var/log --max-depth=2 | sort -h | tail -5"
ssm_run "sudo ls -lah /var/log/novapay/"                  # payouts-debug.log com vários GB confirma
ssm_run "cat /etc/cron.d/novapay-debug"                   # cron que grava 40 linhas DEBUG a cada 10 min
ssm_run "grep -rl novapay /etc/logrotate.d/ || echo 'sem logrotate para novapay'"
```
Confirma o problema: `/` acima de 90%, `payouts-debug.log` gigante, cron `novapay-debug` ativo e sem logrotate.

Correção segura: Só com OK de Priya Raman:
**Importante:** esse log também tem as linhas `payouts start`/`payouts response` que provam os repasses em
dobro (Ficha 2). **Não apague**: guarde a evidência **fora de `/var/log/novapay/`** (o logrotate do passo 5
apaga arquivos `.log` dessa pasta após 14 dias) e **fora do servidor** (ele não tem backup) antes de esvaziar.
A pasta de evidência é `/var/lib/novapay-evidence/` (nenhuma regra de logrotate olha para ela) e a cópia externa
vai para o bucket versionado `s3://novapay-backups-$ACCOUNT/evidence/`.
0. Antes de tudo, conferir (só leitura, no HQ) que o bucket de evidência tem versionamento ligado:
   ```bash
   aws s3api get-bucket-versioning --bucket "novapay-backups-$ACCOUNT" --query Status --output text   # precisa dizer: Enabled
   ```
   Se não disser `Enabled`, **pare**: ligar versionamento é mudança no bucket e precisa do OK do Sam Okafor
   (ver Ficha 4, passo 2). Sem bucket versionado, não faça o `truncate` do passo 4.
1. Parar o crescimento: desativar (comentar, não apagar) o cron de debug.
   ```bash
   ssm_run "sudo cp -p /etc/cron.d/novapay-debug /root/novapay-debug.cron.bak && sudo sed -i 's/^\*\/10/#&/' /etc/cron.d/novapay-debug && cat /etc/cron.d/novapay-debug"
   ```
   A linha deve aparecer começando com `#`.
2. Guardar as linhas de dinheiro (evidência da Ficha 2) e uma cópia compactada do log inteiro na pasta de
   evidência, com o sha256 de cada arquivo. Texto repetido compacta muito, cabe no espaço livre:
   ```bash
   ssm_run "sudo install -d -m 700 -o root -g root /var/lib/novapay-evidence"
   ssm_run "sudo grep -E 'payouts (start|response)' /var/log/novapay/payouts-debug.log | sudo tee /var/lib/novapay-evidence/payouts-evidence-$(date +%F).log | wc -l"
   ssm_run "sudo gzip -c /var/log/novapay/payouts-debug.log | sudo tee /var/lib/novapay-evidence/payouts-debug-$(date +%F).log.gz >/dev/null && sudo gzip -t /var/lib/novapay-evidence/payouts-debug-$(date +%F).log.gz && echo GZ_OK"
   ssm_run "cd /var/lib/novapay-evidence && sudo sha256sum payouts-evidence-$(date +%F).log payouts-debug-$(date +%F).log.gz | sudo tee SHA256SUMS-$(date +%F)"
   ```
   Se houver `payouts-evidence-*.log` antigo em `/var/log/novapay/` (de uma execução anterior desta ficha), mova
   para `/var/lib/novapay-evidence/` agora (`sudo mv`), antes do logrotate.
3. Copiar a evidência para o S3 versionado e provar que a cópia é idêntica (o hash lido do S3 tem que bater):
   ```bash
   ssm_run "cd /var/lib/novapay-evidence && for f in payouts-evidence-$(date +%F).log payouts-debug-$(date +%F).log.gz SHA256SUMS-$(date +%F); do sudo aws s3 cp \$f s3://novapay-backups-$ACCOUNT/evidence/legacy/\$f --sse AES256 || exit 1; done && echo UPLOAD_OK"
   ssm_run "cd /var/lib/novapay-evidence && for f in payouts-evidence-$(date +%F).log payouts-debug-$(date +%F).log.gz; do echo \"\$(sudo aws s3 cp s3://novapay-backups-$ACCOUNT/evidence/legacy/\$f - | sha256sum | cut -d' ' -f1)  \$f\"; done | sudo sha256sum -c - && echo S3_HASH_OK"
   ```
   Se der `AccessDenied`, **pare**: permissão IAM não é mudada por agente; leve para a Priya. Sem `UPLOAD_OK` e
   `S3_HASH_OK`, não continue.
4. Só então esvaziar o arquivo (`truncate`, não `rm`; o arquivo continua existindo para o cron das 18:00):
   ```bash
   ssm_run "sudo truncate -s 0 /var/log/novapay/payouts-debug.log && df -h /"
   ```
   Só rode o `truncate` se apareceram `GZ_OK`, `UPLOAD_OK` e `S3_HASH_OK`.
5. Criar regra de logrotate para não voltar a encher. A regra cita **só** o `payouts-debug.log` (nunca `*.log`),
   para nunca pegar arquivo de evidência por engano:
   ```bash
   ssm_run "printf '/var/log/novapay/payouts-debug.log {\n  daily\n  rotate 14\n  compress\n  missingok\n  notifempty\n  copytruncate\n}\n' | sudo tee /etc/logrotate.d/novapay && sudo logrotate -d /etc/logrotate.d/novapay 2>&1 | tail -5"
   ```
   (`-d` é ensaio: só mostra o que faria.) Os `.gz` rotacionados somem após 14 dias: se a Mei Chen precisar das
   linhas de dinheiro de um período, repita os passos 2 e 3 antes disso.

Desfazer: `sudo cp -p /root/novapay-debug.cron.bak /etc/cron.d/novapay-debug` (religa o debug);
`sudo rm /etc/logrotate.d/novapay` (tira a regra); o log antigo está inteiro no `.log.gz` em
`/var/lib/novapay-evidence/` e no S3. **Nunca apague** a pasta de evidência nem os objetos em `evidence/` ao desfazer.

Conferir:
```bash
ssm_run "df -h /"                                    # esperado: Use% abaixo de 50%
ssm_run "sudo ls -lah /var/log/novapay/"             # payouts-debug.log pequeno, nenhum payouts-evidence-* aqui
ssm_run "cd /var/lib/novapay-evidence && sudo ls -lah && sudo sha256sum -c SHA256SUMS-*"   # esperado: tudo OK
aws s3api list-object-versions --bucket "novapay-backups-$ACCOUNT" --prefix evidence/legacy/ \
  --query 'Versions[].[Key,VersionId,Size]' --output text   # esperado: os 3 arquivos, com VersionId (não "null")
ssm_run "cat /etc/logrotate.d/novapay"               # esperado: só payouts-debug.log, sem *.log
ssm_run "sudo stat -c %s /var/log/novapay/payouts-debug.log"   # repetir após 10+ min: não cresce 40 linhas a cada 10 min
novapay status                                       # linha "Legacy server — Disk" fica [green]
```

Chamar: Priya Raman (Head of Infra & Operations), dona do servidor legado.

---

## Ficha 2 - Repasses em dobro

Sintoma: página de status `[RED] Payouts — Bean & Bloom was paid twice on N evenings`; ou um comerciante
reclama de dois depósitos iguais no mesmo dia. **É dinheiro saindo em dobro da NovaPay.**

Confirmar: (só leitura, via SSM)
```bash
ssm_run "grep -H '' /etc/cron.d/novapay-payouts /etc/cron.d/payouts-old"
# dois arquivos com "0 18 * * * ... /opt/novapay/payouts.py" confirma: o mesmo job roda duas vezes às 18:00
ssm_run "sudo grep -E 'payouts (start|response)' /var/log/novapay/payouts-debug.log | tail -6"
# duas linhas "payouts response" com o mesmo amount_cents e a mesma date, mas id diferente, confirmam
```
(Se o log já foi esvaziado pela Ficha 1, use `/var/lib/novapay-evidence/payouts-evidence-<data>.log` e os
`.gz` rotacionados com `sudo zgrep`; a cópia externa está em `s3://novapay-backups-$ACCOUNT/evidence/legacy/`.)
Não abra `/opt/novapay/payouts.py` nem `/etc/novapay/payouts.conf` com `cat`: contêm senha/token.
**Nunca rode `payouts.py` à mão**: cada execução cria um repasse de verdade.

Correção segura: Só com OK de Priya Raman e Mei Chen (envolve dinheiro):
Faça fora da janela 17:45-18:15.
1. Desativar a cópia antiga (comentar, não apagar). Fica o `novapay-payouts`, que é o oficial:
   ```bash
   ssm_run "sudo cp -p /etc/cron.d/payouts-old /root/payouts-old.cron.bak && sudo sed -i 's/^0 18/#&/' /etc/cron.d/payouts-old && cat /etc/cron.d/payouts-old"
   ```
   A linha `0 18 ...` deve aparecer começando com `#`. Não mexa em `/etc/cron.d/novapay-payouts`.
2. Listar os repasses duplicados para a Mei Chen (só leitura; os valores são inteiros em centavos). Use `zgrep`,
   que lê tanto os `.log` quanto os `.gz` (rotacionados pelo logrotate ou guardados pela Ficha 1); `grep` sozinho
   pula os `.gz` e a lista sai incompleta. Leia também a pasta de evidência:
   ```bash
   ssm_run "sudo ls -la /var/log/novapay/ /var/lib/novapay-evidence/ 2>&1 | grep -E 'payouts|No such'"   # veja quais arquivos existem
   ssm_run "sudo sh -c 'zgrep -h \"payouts response\" /var/log/novapay/payouts-*.log* /var/lib/novapay-evidence/payouts-*.log* 2>/dev/null' | grep -oE '\"id\": \"po_[A-Za-z0-9]+\", \"amount_cents\": [0-9]+, \"date\": \"[0-9-]+\"' | sort -u"
   ```
   O `sort -u` tira as linhas repetidas que aparecem em mais de um arquivo (o mesmo repasse no `.log` e no `.gz`).
   Confira que a data mais antiga da lista bate com a primeira noite em dobro que a página de status indica; se
   faltar noite, os arquivos daquele período já sumiram do servidor: busque na cópia do S3 (`evidence/legacy/`)
   e avise a Mei Chen que a lista pode estar incompleta.
   Agrupe por `date`: cada data com 2 ids é um repasse em dobro. Some só `amount_cents` como inteiros
   (ex.: 7 noites x 17315 = 121205 centavos = $1,212.05). Nunca converta para decimal antes de somar.
3. **Não estorne nem altere nada no ledger.** Entregue a lista (ids, datas, centavos) para a Mei Chen decidir
   como recuperar o dinheiro e conferir no ledger.

Desfazer: `ssm_run "sudo cp -p /root/payouts-old.cron.bak /etc/cron.d/payouts-old"` (volta a rodar duas vezes;
só faça se o `novapay-payouts` parar de funcionar, e avise a Mei Chen).

Conferir: no dia seguinte, depois das 18:00:
```bash
ssm_run "sudo grep -E 'payouts (start|response)' /var/log/novapay/payouts-debug.log | grep \"$(date +%F)\""
# esperado: UM "payouts start" (cron_file=/etc/cron.d/novapay-payouts) e UM "payouts response" no dia
novapay status   # linha "Payouts" para de contar noites novas e fica [green] quando a Mei Chen fechar o caso
```

Chamar: Priya Raman (servidor legado) + Mei Chen (Engineering Manager, Payments: tudo que toca dinheiro).

---

## Ficha 3 - Portas abertas

Sintoma: página de status `[RED] Security — N security problems`. Hoje são três: porta 8081 (página admin, que
pode trocar a conta bancária do comerciante) aberta para a internet, porta 22 (SSH) aberta para a internet, e
login SSH como root permitido.

Confirmar: (só leitura)
```bash
SG=$(aws ec2 describe-instances --instance-ids "$ID" \
  --query 'Reservations[0].Instances[0].SecurityGroups[].GroupId' --output text)
aws ec2 describe-security-groups --group-ids "$SG" \
  --query 'SecurityGroups[].IpPermissions[].[FromPort,IpRanges[].CidrIp,Ipv6Ranges[].CidrIpv6]' --output text
# regras 22 e 8081 com 0.0.0.0/0 (IPv4) ou ::/0 (IPv6) confirmam; olhe as duas colunas
ssm_run "sudo ss -tlnp | grep -E ':(22|8081) '"
ssm_run "sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'"   # "permitrootlogin yes" confirma
IP=$(aws ec2 describe-instances --instance-ids "$ID" --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
curl -s -m 5 -o /dev/null -w 'HTTP %{http_code}\n' "http://$IP:8081/"   # HTTP 401 = a página responde para a internet
```
Não abra `/opt/novapay/admin.py`: contém a senha do admin.

Correção segura: Só com OK de Sam Okafor (segurança, acesso público) e Priya Raman (servidor legado):
**Trate como possível invasão, não só como porta aberta.** A página admin tem senha fixa e pode trocar a conta
bancária do comerciante; fechar a porta não prova que ninguém entrou. Guarde as provas **antes** de mudar
qualquer coisa (reload do sshd e mudanças no admin podem girar ou sobrescrever logs).
1. **Copiar os logs de acesso para fora do servidor, antes de qualquer mudança** (pasta de evidência da Ficha 1,
   com sha256 e cópia no S3 versionado; confira antes que o bucket está `Enabled` em versionamento, Ficha 1 passo 0).
   Primeiro descubra onde o admin grava o log de acesso (só caminhos; **não** abra `admin.py`):
   ```bash
   ssm_run "sudo systemctl list-units --all --no-pager | grep -iE 'admin|novapay'; sudo ls -la /var/log/novapay/ /var/log/ | grep -iE 'admin|access|auth|secure'"
   ```
   Depois empacote os logs do admin (o caminho que achou, ou o `journalctl` da unidade do admin) e do sshd:
   ```bash
   ssm_run "sudo install -d -m 700 /var/lib/novapay-evidence && cd /var/lib/novapay-evidence && sudo journalctl -u sshd -u ssh --no-pager -o short-iso | sudo tee sshd-journal-$(date +%F).log >/dev/null && sudo journalctl -u <UNIDADE_DO_ADMIN> --no-pager -o short-iso | sudo tee admin-journal-$(date +%F).log >/dev/null && sudo tar czf access-logs-$(date +%F).tar.gz sshd-journal-$(date +%F).log admin-journal-$(date +%F).log \$(ls /var/log/auth.log* /var/log/secure* <LOG_DE_ACESSO_DO_ADMIN> 2>/dev/null) && sudo sha256sum access-logs-$(date +%F).tar.gz | sudo tee access-logs-$(date +%F).tar.gz.sha256"
   ssm_run "cd /var/lib/novapay-evidence && for f in access-logs-$(date +%F).tar.gz access-logs-$(date +%F).tar.gz.sha256; do sudo aws s3 cp \$f s3://novapay-backups-$ACCOUNT/evidence/legacy/\$f --sse AES256 || exit 1; done && echo UPLOAD_OK"
   ```
   **Nunca** inclua `admin.py`, `payouts.py`, `report.sh` ou `payouts.conf` no pacote (contêm senha/token). Não
   mostre o conteúdo dos logs na tela nem no repo: eles podem ter senhas digitadas, IPs e dados de comerciantes.
   Quem lê é o Sam Okafor. Sem `UPLOAD_OK`, não siga para o passo 4.
2. **Pedir à Mei Chen que confira as contas bancárias dos comerciantes**: qualquer conta bancária alterada desde
   que a 8081 ficou aberta (data, comerciante, quem alterou) no cadastro/ledger. Se houver alteração que ninguém
   reconhece: **pare**, é incidente; chame Sam Okafor e Priya Raman e não feche o caso só fechando a porta. O
   próximo repasse das 18:00 pode ir para a conta errada: a Mei Chen decide se segura os repasses afetados.
3. **Anotar as regras antes de tirar** (para poder desfazer), num arquivo em `ops/`:
   ```bash
   aws ec2 describe-security-groups --group-ids "$SG" --query 'SecurityGroups[].IpPermissions' \
     > ops/evidence-sg-$(date +%F).json
   ```
4. Remover as regras abertas ao mundo, IPv4 **e** IPv6 (uma por vez, conferindo entre elas). A NovaPay usa SSM,
   não precisa de 22; o admin passa a ser acessado só por SSM port forwarding:
   ```bash
   aws ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 8081 --cidr 0.0.0.0/0
   aws ec2 revoke-security-group-ingress --group-id "$SG" --protocol tcp --port 22   --cidr 0.0.0.0/0
   # só se o Confirmar mostrou ::/0 nessas portas:
   aws ec2 revoke-security-group-ingress --group-id "$SG" --ip-permissions '[{"IpProtocol":"tcp","FromPort":8081,"ToPort":8081,"Ipv6Ranges":[{"CidrIpv6":"::/0"}]}]'
   aws ec2 revoke-security-group-ingress --group-id "$SG" --ip-permissions '[{"IpProtocol":"tcp","FromPort":22,"ToPort":22,"Ipv6Ranges":[{"CidrIpv6":"::/0"}]}]'
   ```
5. Proibir login direto de root no SSH com um arquivo à parte (não edita o arquivo principal):
   ```bash
   ssm_run "echo 'PermitRootLogin no' | sudo tee /etc/ssh/sshd_config.d/00-novapay-no-root.conf && sudo sshd -t && sudo systemctl reload sshd && sudo sshd -T | grep -i permitrootlogin"
   ```
   Se `sshd -t` der erro, o reload não acontece: remova o arquivo e chame a Priya.
6. **Trocar a senha fixa do admin com urgência (mesmo dia), com OK do Sam Okafor.** A senha antiga deve ser
   tratada como vazada. Não é "abrir um pedido e esperar": o Sam aprova, a Mei Chen (dona do código de
   `/opt/novapay/admin.py`) faz a troca na hora, e o serviço do admin é reiniciado para derrubar sessões abertas.
   A senha nova é gerada direto no destino (ex.: um parâmetro SecureString `/novapay/legacy/admin-password` com as
   tags `project=novapay` e `managed-by=hand`), sem nunca aparecer na tela, no log do SSM, no chat ou no repo.
   Nunca escreva a senha nova ou antiga em lugar nenhum. Até a troca, a 8081 fica fechada (passo 4).

Desfazer: SSH root: `ssm_run "sudo rm /etc/ssh/sshd_config.d/00-novapay-no-root.conf && sudo systemctl reload sshd"`.
Regras de rede: **nunca** reabrir 22 ou 8081 para `0.0.0.0/0` nem `::/0`, nem mesmo para desfazer. Se alguém
precisar de acesso direto, libere só um IP conhecido `/32` (de quem pediu, anotado em `ops/`), com OK do
Sam Okafor, ex.
`aws ec2 authorize-security-group-ingress --group-id "$SG" --ip-permissions '[{"IpProtocol":"tcp","FromPort":8081,"ToPort":8081,"IpRanges":[{"CidrIp":"<IP_CONHECIDO>/32","Description":"admin - <nome> - <data>"}]}]'`.
O caminho preferido continua sendo SSM port forwarding, que não precisa de regra nenhuma. Os logs copiados no
passo 1 nunca são apagados ao desfazer.

Conferir:
```bash
aws ec2 describe-security-groups --group-ids "$SG" \
  --query 'SecurityGroups[].IpPermissions[?IpRanges[?CidrIp==`0.0.0.0/0`]]' --output text      # esperado: vazio
aws ec2 describe-security-groups --group-ids "$SG" \
  --query 'SecurityGroups[].IpPermissions[?Ipv6Ranges[?CidrIpv6==`::/0`]]' --output text       # esperado: vazio
curl -s -m 5 -o /dev/null -w 'HTTP %{http_code}\n' "http://$IP:8081/"   # esperado: HTTP 000 (sem resposta, timeout)
ssm_run "sudo sshd -T | grep -i permitrootlogin"                         # esperado: permitrootlogin no
ssm_run "uptime"                                                         # SSM continua funcionando
aws s3 ls "s3://novapay-backups-$ACCOUNT/evidence/legacy/" | grep access-logs   # esperado: pacote de logs e .sha256
# e por escrito: resposta da Mei Chen sobre contas bancárias alteradas + OK do Sam Okafor da troca de senha feita
novapay status   # linha "Security" cai de 3 para 0 problemas e fica [green] (a senha do admin pode manter 1 até ser trocada)
```

Chamar: Sam Okafor (Head of Security: acesso e tudo que é público) + Priya Raman (servidor legado).

---

## Ficha 4 - Backups

Sintoma: página de status `[RED] Data — Last payouts backup N days ago`. O backup das 02:00 falha em silêncio:
a pasta de dados não existe (o script sai com `exit 0`), ele envia para um bucket errado (`novapay-backups-old`)
e joga os erros fora. Sem backup, se o servidor se perder, os dados de repasse se perdem.

Confirmar: (só leitura)
```bash
ssm_run "cat /etc/cron.d/novapay-backup"
ssm_run "sudo cat /opt/novapay/backup.sh"      # este arquivo NÃO contém senha; confira caminho e bucket
ssm_run "sudo ls -la /var/lib/novapay-payouts-db"                       # "No such file or directory" confirma
ssm_run "sudo ls -la --time-style=long-iso /var/backups/novapay/ | tail -3"   # backup mais novo antigo confirma
aws s3 ls "s3://novapay-backups-$ACCOUNT/" --recursive | tail -5        # vazio confirma
```
Confirma: pasta inexistente, bucket `novapay-backups-old` no script, nada em `novapay-backups-$ACCOUNT`.

Correção segura: Só com OK de Priya Raman:
1. Descobrir onde estão hoje os dados de repasse (só leitura; mostra só caminhos, nunca o conteúdo dos arquivos
   com senha):
   ```bash
   ssm_run "sudo ls -la /var/lib/ | grep -i -E 'novapay|payout'; sudo ls -la /opt/novapay/"
   ssm_run "sudo grep -ohE '/(var|opt|srv|data)/[A-Za-z0-9_./-]+' /opt/novapay/payouts.py | sort -u"
   ```
   Se não achar com certeza, **pare** e pergunte à Priya. Não invente caminho.
   **A pasta do backup é só a pasta de dados.** Nunca use `/opt/novapay` nem `/etc/novapay` (nem `/`, `/opt`,
   `/etc`): ali estão `admin.py`, `payouts.py`, `report.sh` e `payouts.conf`, que contêm senha/token, e o backup
   espalharia esses segredos para o S3. Se os dados estiverem dentro de uma dessas pastas, use só a subpasta de
   dados. Confira que a pasta escolhida não tem arquivo com segredo (só nomes):
   ```bash
   ssm_run "sudo find <PASTA_DOS_DADOS> -type f \( -name 'admin.py' -o -name 'payouts.py' -o -name 'report.sh' -o -name '*.conf' -o -name '*.py' -o -name '*.sh' -o -name '*.env' -o -name '*.pem' -o -name '*.key' \) | head"   # esperado: vazio
   ```
   Se aparecer qualquer arquivo, **pare** e mostre só os nomes para a Priya.
2. **Antes do primeiro upload**, conferir (só leitura, no HQ) que o bucket de destino é privado, criptografado e
   versionado, e levar o resultado para o OK do Sam Okafor:
   ```bash
   B="novapay-backups-$ACCOUNT"
   aws s3api get-bucket-tagging --bucket "$B" --query 'TagSet[?Key==`project`].Value' --output text      # esperado: novapay
   aws s3api get-public-access-block --bucket "$B" --query 'PublicAccessBlockConfiguration' --output text   # esperado: True True True True
   aws s3api get-bucket-policy-status --bucket "$B" --query 'PolicyStatus.IsPublic' --output text           # esperado: False (ou erro "NoSuchBucketPolicy")
   aws s3api get-bucket-encryption --bucket "$B" \
     --query 'ServerSideEncryptionConfiguration.Rules[0].ApplyServerSideEncryptionByDefault.SSEAlgorithm' --output text   # esperado: AES256 ou aws:kms
   aws s3api get-bucket-versioning --bucket "$B" --query Status --output text                                # esperado: Enabled
   ```
   Se qualquer resposta for diferente, **pare**: não faça upload. Ajustar o bucket (bloquear acesso público,
   ligar criptografia ou versionamento) é mudança e só acontece com o OK do Sam Okafor, um ajuste por vez.
3. Guardar o script atual e escrever a versão corrigida (só a pasta de dados, bucket certo, criptografia no
   upload, recusa se um arquivo com segredo entrar no tar, falha alto, log próprio). Troque `<PASTA_DOS_DADOS>`
   pelo que achou no passo 1 e `<ACCOUNT>` pelo número da conta:
   ```bash
   ssm_run "sudo cp -p /opt/novapay/backup.sh /root/backup.sh.bak-$(date +%F)"
   ssm_run "printf '%s\n' '#!/bin/bash' 'set -euo pipefail' 'SRC=<PASTA_DOS_DADOS>' 'case \"\$SRC\" in /|/opt|/etc|/opt/novapay|/opt/novapay/|/etc/novapay|/etc/novapay/) echo \"SRC proibido: \$SRC\" >&2; exit 1;; esac' 'F=/var/backups/novapay/payouts-\$(date +%F).tar.gz' 'tar czf \"\$F\" --exclude=admin.py --exclude=payouts.py --exclude=report.sh --exclude=\"*.conf\" --exclude=\"*.py\" --exclude=\"*.sh\" --exclude=\"*.env\" --exclude=\"*.pem\" --exclude=\"*.key\" -C \"\$SRC\" .' 'if tar tzf \"\$F\" | grep -qE \"(admin|payouts)[.]py|report[.]sh|[.](conf|py|sh|env|pem|key)\$\"; then echo \"arquivo com segredo no backup, abortado\" >&2; rm -f \"\$F\"; exit 1; fi' 'aws s3 cp \"\$F\" s3://novapay-backups-<ACCOUNT>/legacy/ --sse AES256' | sudo tee /opt/novapay/backup.sh >/dev/null && sudo bash -n /opt/novapay/backup.sh && echo SYNTAX_OK"
   ssm_run "sudo sed -i 's#>/dev/null 2>&1#>> /var/log/novapay/backup.log 2>\&1#' /etc/cron.d/novapay-backup && cat /etc/cron.d/novapay-backup"
   ```
   (O `tee` vai para `/dev/null`: o script não tem segredo, mas assim nada do arquivo vai para a tela.)
4. Rodar o backup uma vez agora para provar (com o OK, e só depois do passo 2 aprovado):
   ```bash
   ssm_run "sudo /opt/novapay/backup.sh; echo EXIT=\$?"     # esperado: EXIT=0 e uma linha "upload: ..."
   ```
   Se der `AccessDenied` no upload, o papel do servidor não pode gravar no bucket: **pare**. Permissão IAM não
   é mudada por agente; leve para a Priya.

Desfazer: `ssm_run "sudo cp -p /root/backup.sh.bak-<data> /opt/novapay/backup.sh"` e voltar a linha do cron para
`>/dev/null 2>&1`. O objeto enviado ao S3 pode ficar (é só uma cópia).

Conferir:
```bash
aws s3 ls "s3://novapay-backups-$ACCOUNT/legacy/" | tail -3     # esperado: payouts-<data de hoje>.tar.gz, tamanho > 0
aws s3api head-object --bucket "novapay-backups-$ACCOUNT" --key "legacy/payouts-$(date +%F).tar.gz" \
  --query '[ServerSideEncryption,VersionId]' --output text       # esperado: AES256 e um VersionId (não "null")
# teste de restauração, longe do servidor (no HQ, numa pasta temporária). São dados de repasse: apague logo depois.
aws s3 cp "s3://novapay-backups-$ACCOUNT/legacy/payouts-$(date +%F).tar.gz" /tmp/restore-test.tar.gz
tar tzf /tmp/restore-test.tar.gz | head                          # esperado: lista os arquivos de dados (só nomes)
tar tzf /tmp/restore-test.tar.gz | grep -E '(admin|payouts)[.]py|report[.]sh|[.](conf|py|sh|env|pem|key)$'   # esperado: vazio
rm -rf /tmp/restore-test*; ls /tmp/restore-test* 2>&1            # apaga já; esperado: "No such file or directory"
# no dia seguinte, depois das 02:00 (servidor ligado nesse horário):
ssm_run "tail -5 /var/log/novapay/backup.log"                    # sem erro, com upload
novapay status   # linha "Data — Last payouts backup" mostra 0 dias e fica [green]
```
Observação: o servidor fica desligado quase sempre; se estiver desligado às 02:00 o cron não roda. Registre
isso para a Priya (talvez mover o backup para logo depois das 18:00).

Chamar: Priya Raman (servidor legado). Se o upload precisar de permissão nova, chame também Sam Okafor (acesso);
se um alarme de idade de backup adicionar custo mensal, chame também Rachel Kim (custo).

---

## Ficha 5 - Alarme da API

Sintoma: página de status `[amber] Checkout — Checkout works, but nobody is told if it breaks`. A Lambda
`novapay-api` (checkout dos clientes) não tem nenhum alarme, e nenhum alarme NovaPay avisa ninguém. Se o checkout
quebrar, clientes não conseguem pagar e ninguém fica sabendo.

Confirmar: (só leitura)
```bash
aws cloudwatch describe-alarms \
  --query "MetricAlarms[?Dimensions[?Value=='novapay-api']].AlarmName"           # [] confirma: nenhum alarme na API
aws cloudwatch describe-alarms --alarm-name-prefix novapay \
  --query 'MetricAlarms[].[AlarmName,length(AlarmActions)]' --output text         # 0 ações (exceto idle-stop) confirma
aws sns list-topics --query "Topics[?contains(TopicArn,'novapay')]"               # sem tópico de on-call
aws logs describe-log-groups --log-group-name-prefix /aws/lambda/novapay-api \
  --query 'logGroups[].[logGroupName,retentionInDays]' --output text              # "None" = logs nunca expiram
```
Não leia valores de variáveis de ambiente da Lambda (`LEGACY_TOKEN` é segredo); se precisar, só os nomes.

Correção segura: Só com OK de Priya Raman (alarmes) e de Rachel Kim se passar do nível gratuito:
Hoje existem 8 alarmes; o nível gratuito cobre 10. Três alarmes novos = 11, cerca de $0.10/mês a mais, então
**precisa também do OK da Rachel Kim** (ou comece só com `novapay-api-errors`, que fica no gratuito).
1. Criar o tópico de on-call com as tags e assinar o e-mail do plantão (a pessoa precisa clicar em "Confirm"):
   ```bash
   TOPIC=$(aws sns create-topic --name novapay-oncall \
     --tags Key=project,Value=novapay Key=managed-by,Value=hand --query TopicArn --output text)
   aws sns subscribe --topic-arn "$TOPIC" --protocol email --notification-endpoint <email-do-plantao>
   ```
2. Criar o alarme de erros (1 erro em 5 minutos avisa o plantão):
   ```bash
   aws cloudwatch put-metric-alarm --alarm-name novapay-api-errors \
     --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api \
     --statistic Sum --period 300 --evaluation-periods 1 --threshold 1 \
     --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching \
     --alarm-actions "$TOPIC" --ok-actions "$TOPIC" \
     --tags Key=project,Value=novapay Key=managed-by,Value=hand
   ```
   Com o OK da Rachel Kim, repetir para `novapay-api-throttles` (`Throttles`, Sum >= 1) e
   `novapay-api-duration` (`Duration`, `--statistic Maximum`, threshold `12000` ms, perto do timeout de 15 s).
3. (Opcional, reduz custo) retenção dos logs: `aws logs put-retention-policy --log-group-name /aws/lambda/novapay-api --retention-in-days 30`.

Desfazer: `aws cloudwatch delete-alarms --alarm-names novapay-api-errors novapay-api-throttles novapay-api-duration`;
`aws sns delete-topic --topic-arn "$TOPIC"`; `aws logs delete-retention-policy --log-group-name /aws/lambda/novapay-api`.

Conferir:
```bash
aws cloudwatch describe-alarms --alarm-name-prefix novapay-api \
  --query 'MetricAlarms[].[AlarmName,StateValue,AlarmActions[0]]' --output text   # esperado: alarmes com o ARN do novapay-oncall
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC" \
  --query 'Subscriptions[].SubscriptionArn' --output text                         # não pode estar "PendingConfirmation"
# teste de aviso (faz parte da mudança, precisa do mesmo OK): força o estado e volta sozinho no próximo período
aws cloudwatch set-alarm-state --alarm-name novapay-api-errors --state-value ALARM --state-reason "teste do runbook"
# esperado: o e-mail do plantão chega em poucos minutos
novapay status   # linha "Checkout" fica [green]
```

Chamar: Priya Raman (alarmes e on-call) + Rachel Kim (CFO) se adicionar custo mensal.