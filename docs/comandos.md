# Cheat sheet de comandos

Referência rápida dos comandos da trilha. **Pratique os comandos ativos apenas
contra alvos seguros** (`owasp.org`, `github.com`, `badssl.com`, `httpbin.org`) ou
contra seu próprio laboratório. Nunca contra terceiros sem autorização.

Defina o alvo numa variável para reaproveitar os comandos:

```bash
DOMAIN=owasp.org      # troque pelo seu alvo de PRÁTICA (seguro)
```

---

## Setup do ambiente (uma vez)

```bash
# ProjectDiscovery Tool Manager
go install github.com/projectdiscovery/pdtm/cmd/pdtm@latest
pdtm -install-all

# conflito do httpx no Kali (a ferramenta certa é a do ProjectDiscovery)
sudo apt remove python3-httpx -y
export PATH="$PATH:$HOME/go/bin"      # torne permanente no ~/.bashrc ou ~/.zshrc
httpx -version                        # deve mostrar a ferramenta do ProjectDiscovery

# dependências do script de favicon (se for usar)
pip install requests mmh3 --break-system-packages
```

---

## Bloco 1 — Forense do e-mail

Análise **local** de um arquivo `.eml` (não envie e-mail real de cliente para
serviços online):

```bash
# isolar só o cabeçalho (para na 1ª linha em branco)
sed -n '/^$/q;p' sample-01.eml

# a linha de autenticação, lida primeiro
grep -iA 3 '^Authentication-Results:' sample-01.eml

# a cadeia Received (leia de baixo para cima)
grep -i '^Received:' sample-01.eml

# comparar os campos de remetente
grep -iE '^(From|Reply-To|Return-Path):' sample-01.eml

# sinais antispam e IP de origem
grep -iE '^X-(Spam|Originating)' sample-01.eml
```

Consultar a autenticação publicada no DNS de um domínio:

```bash
dig TXT $DOMAIN +short | grep spf1          # SPF (isola a linha do SPF)
dig TXT _dmarc.$DOMAIN +short               # DMARC (nome fixo)
# DKIM depende do SELETOR (s=) extraído de um e-mail real:
# dig TXT <seletor>._domainkey.$DOMAIN +short
```

---

## Bloco 2 — Pivoting da infraestrutura

```bash
# RDAP do domínio (registrar, datas, nameservers, status)
curl -Ls "https://rdap.org/domain/$DOMAIN" \
  | jq '{ldhName, status,
         events: [.events[]? | {eventAction, eventDate}],
         nameservers: [.nameservers[]?.ldhName],
         registrar: ([.entities[]?
           | select(.roles[]?=="registrar")
           | .vcardArray[1][]? | select(.[0]=="fn") | .[3]][0])}'

# IP atual
IP=$(dig +short A "$DOMAIN" | head -1); echo "$IP"

# RDAP do IP (provedor, ASN, bloco de rede)
curl -Ls "https://rdap.org/ip/$IP" \
  | jq '{name, type, country, startAddress, endAddress}'

# Certificate Transparency (subdomínios que tiveram HTTPS)
curl -s "https://crt.sh/?q=%25.$DOMAIN&output=json" \
  | jq -r '.[].name_value' | sed 's/\*\.//g' | sort -u

# subdomínios por coleta passiva
subfinder -d "$DOMAIN" -silent | tee subs.txt

# o que de fato resolve, e os IPs
dnsx -l subs.txt -a -resp -silent

# quem está vivo na web (baixa intensidade!)
httpx -l subs.txt -title -tech-detect -status-code -ip -silent -rate-limit 5

# identidade dos certificados (CN e SANs)
tlsx -l subs.txt -san -cn -silent

# consolidar IPs em blocos /24
dnsx -l subs.txt -a -resp-only -silent \
  | awk -F. '{print $1"."$2"."$3".0/24"}' | sort -u
```

---

## Bloco 3 — Desanonimização (classes de misconfig)

> As demos ativas (acessar páginas, calcular favicon) devem rodar contra o
> **laboratório local** ou alvos autorizados. Para um IOC de phishing **real**, use
> fontes passivas (urlscan, VirusTotal, Talos) — não acesse o domínio diretamente.

```bash
# Classe 1 — endpoint de debug exposto (no laboratório local)
curl -s http://localhost:8001/info.php \
  | grep -iE 'SERVER_ADDR|REMOTE_ADDR|HTTP_HOST' | head -5

# outras variações da mesma classe
curl -s -I http://ALVO/.env
curl -s -I http://ALVO/install.php
curl -s -L "http://ALVO/server-status?auto" | head -20

# Classe 2 — prova de origem (acessar o IP direto com o Host header)
curl -v -H "Host: $DOMAIN" "https://$IP/" -k \
  --resolve "$DOMAIN:443:$IP"

# registros de e-mail também vazam o IP de origem
dig +short MX $DOMAIN
dig +short TXT $DOMAIN | grep spf1

# Classe 3 — favicon hash (fingerprint)
python3 favicon-hash.py "https://$DOMAIN/favicon.ico"
# ou na mão:
curl -Ls "https://$DOMAIN/favicon.ico" -o favicon.ico
md5sum favicon.ico
```

Consultas de favicon (passivas, em conta própria do Shodan/Censys):

```
# Shodan
http.favicon.hash:<HASH_MMH3>

# Censys
services.http.response.favicons.md5_hash: <HASH_MD5>
```

---

## Preservação de evidência

Para **cada** coleta relevante, registre o conjunto completo:

```bash
date -u                                  # carimbo de tempo (UTC)
dig +short $DOMAIN                        # IP resolvido no momento
curl -s -I "https://$DOMAIN/caminho"      # cabeçalhos HTTP
curl -s -L "https://$DOMAIN/caminho" -o evidencia.html
sha256sum evidencia.html                  # hash do conteúdo salvo
```
