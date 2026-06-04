# From Header to Origin

**Caçando o operador por trás do phishing — do cabeçalho ao IP de origem.**

> A análise técnica de phishing não termina no spam folder. Termina no operador.

Material de apoio do workshop apresentado no **BSides Recife 2026**.
Este repositório contém um **resumo prático** para você reproduzir a metodologia
por conta própria — os comandos, os conceitos-chave e amostras sintéticas para
treinar. O conteúdo completo da palestra (narrativa, casos reais e explicação
aprofundada) é apresentado ao vivo e não está incluído aqui.

---

## ⚠️ Aviso ético e legal

Este material é **estritamente educacional**. Ao usá-lo, você concorda em:

- **Só** executar varreduras ou requisições contra o **laboratório local**, **ativos próprios** ou alvos com **autorização explícita e por escrito**.
- Tratar resultados de fontes públicas (RDAP, Certificate Transparency, Shodan, urlscan) como **inteligência de infraestrutura**, nunca como autorização para invadir.
- **Nunca** acessar, varrer ou explorar infraestrutura de terceiros sem autorização — isso pode configurar crime (no Brasil, art. 154-A do Código Penal, entre outros).
- Usar as técnicas para **defesa, investigação autorizada e pesquisa** — não para causar dano.

Os domínios usados nos exemplos (`suporte-bradzco.com`, `onmicrosoft-account-365.com`)
são **fictícios e não existem**. As amostras de e-mail são **sintéticas**, criadas
para o treinamento. Marcas citadas pertencem aos seus donos e aparecem apenas no
contexto didático de "como um phishing tenta imitá-las".

---

## O que você vai aprender

A trilha investigativa, em três blocos:

1. **Forense do e-mail** — ler o cabeçalho de um e-mail e separar o que é *declarado* (falsificável) do que é *registrado pela infraestrutura* (confiável). Saída: o domínio e o IP do atacante.
2. **Pivoting da infraestrutura** — a partir de um domínio, mapear toda a superfície conectada (subdomínios, IPs, ASN, certificados, tecnologias). Saída: o mapa da operação.
3. **Desanonimização do operador** — aplicar classes de erro de configuração (debug exposto, vazamento de IP de origem, reuso de favicon) para chegar ao servidor real e correlacionar com outras propriedades do mesmo operador. Saída: uma hipótese de atribuição defensável.

O princípio que amarra tudo: **uma pista isolada é hipótese; várias pistas
independentes que convergem viram um caso.** Indício → evidência → correlação →
atribuição.

---

## Conteúdo deste repositório

```
from-header-to-origin/
├── README.md              ← você está aqui
├── LICENSE                ← licença de uso
├── docs/
│   ├── metodologia.md     ← a trilha de investigação, em alto nível
│   └── comandos.md        ← cheat sheet de comandos por bloco
└── samples/
    ├── README.md          ← como usar as amostras
    ├── sample-01.eml      ← phishing sintético (typosquat bancário)
    └── sample-02.eml      ← phishing sintético (typosquat de provedor)
```

---

## Pré-requisitos

- **Linux** ou **Kali** com terminal.
- Ferramentas de base (já vêm no Kali): `dig`, `curl`, `jq`, `grep`, `sed`, `awk`, `whois`.
- **Go** instalado, para as ferramentas do [ProjectDiscovery](https://projectdiscovery.io/).
- Conhecimento básico de DNS, HTTP e SMTP.

### Setup rápido do ProjectDiscovery

```bash
# instalar o gerenciador (precisa do Go):
go install github.com/projectdiscovery/pdtm/cmd/pdtm@latest

# instalar todas as ferramentas (subfinder, httpx, dnsx, tlsx, ...):
pdtm -install-all

# IMPORTANTE no Kali: remover o pacote Python que conflita com o httpx:
sudo apt remove python3-httpx -y

# garantir o diretório do Go no PATH:
export PATH="$PATH:$HOME/go/bin"

# conferir:
httpx -version
```

Detalhes e a lista completa de comandos em [`docs/comandos.md`](docs/comandos.md).

---

## Como usar

1. Leia [`docs/metodologia.md`](docs/metodologia.md) para entender a trilha.
2. Abra as amostras em [`samples/`](samples/) e pratique a leitura de cabeçalho.
3. Use [`docs/comandos.md`](docs/comandos.md) como referência para o pivoting.
4. **Pratique os comandos ativos apenas contra alvos seguros** — por exemplo
   `owasp.org`, `github.com`, `badssl.com`, `httpbin.org` — ou contra seu próprio
   laboratório. Nunca contra terceiros.

---

## Leitura e referências

- RDAP — <https://rdap.org/>
- Certificate Transparency (crt.sh) — <https://crt.sh/>
- ProjectDiscovery — <https://projectdiscovery.io/>
- Shodan (favicon hash) — <https://www.shodan.io/>
- urlscan.io — <https://urlscan.io/>
- Feeds de IOC (investigação passiva): URLhaus, PhishTank, OpenPhish.

---

## Autor

**Sérgio L. dos Santos** — Delegado de Polícia Civil, instrutor e pesquisador em
investigação de cibercrime, OSINT e threat intelligence.

Apresentado no **BSides Recife 2026**.

---

## Licença

Distribuído sob a licença **MIT** (código e exemplos). Veja [`LICENSE`](LICENSE).
O conteúdo textual pode ser reaproveitado com atribuição. Se for útil, deixe uma
estrela ⭐ e compartilhe com a comunidade.
