# Metodologia — a trilha do cabeçalho ao operador

Este é o **resumo de alto nível** da trilha investigativa. Não substitui o
workshop; serve para você relembrar a lógica e reproduzir os passos. A explicação
aprofundada, os estudos de caso e a narrativa fazem parte da apresentação ao vivo.

---

## A ideia central

Operadores de phishing raramente são identificados por "quebrar" criptografia.
São identificados porque cometem **erros simples e previsíveis** de configuração e
de operação — erros que se repetem porque vêm dos mesmos kits, dos mesmos hábitos e
das mesmas pressas. A investigação técnica se apoia nesses erros.

A trilha vai do que a vítima vê (o e-mail) até a infraestrutura e o operador.

---

## Bloco 1 — Forense do e-mail

**Pergunta:** como sei, tecnicamente, que é phishing — e de onde veio?

Um e-mail tem três camadas:

- **Envelope** — usado para rotear; some depois da entrega.
- **Cabeçalho (header)** — os metadados; é onde mora a trilha forense.
- **Corpo (body)** — o que a vítima vê.

O atacante controla quase tudo o que você lê. A análise consiste em achar o pouco
que ele **não** controla:

- A **cadeia `Received`** é uma pilha temporal invertida — leia de baixo para cima.
  O `Received` mais antigo (a origem) fica no fundo. O **IP entre colchetes**
  carimbado pelo servidor receptor é o dado mais confiável: é a conexão TCP real,
  não uma string declarada.
- **`From`, `Reply-To`, `Return-Path`** são declarados pelo remetente — podem
  divergir e mentir.
- **SPF / DKIM / DMARC** ajudam o servidor receptor a avaliar autorização,
  assinatura e alinhamento. Eles **não impedem** alguém de escrever um `From`
  falso; influenciam se a mensagem que falha vira entrega, spam ou rejeição.

**Conceito-chave:** autenticação não é reputação. Um domínio novo e autenticado
pode passar SPF/DKIM/DMARC e ainda assim ser fraudulento.

**Saída do bloco:** o domínio fraudulento e o IP de origem do atacante.

---

## Bloco 2 — Pivoting da infraestrutura

**Pergunta:** isso é um domínio isolado ou uma operação?

Pivoting é usar um indicador conhecido para descobrir os relacionados. O domínio
do e-mail é só a fachada. Cada comando testa uma hipótese diferente:

| Fonte | O que revela | Cuidado de leitura |
|---|---|---|
| **RDAP** do domínio | Registrar, datas, nameservers, status | Idade não prova abuso sozinha |
| **`dig A`** | O IP atual | Em CDN, é o IP de borda, não a origem |
| **RDAP** do IP | Provedor e bloco de rede (ASN, /24) | Provedor obscuro sugere, não comprova |
| **Certificate Transparency** | Subdomínios que tiveram HTTPS | Nem todo nome do CT está ativo hoje |
| **subfinder** | Subdomínios (coleta passiva) | Subdomínio não é vulnerabilidade |
| **dnsx** | O que de fato resolve, e os IPs | IP repetido pode ser CDN compartilhada |
| **httpx** | Quem está vivo, com título e stack | Tecnologia detectada é inferência |
| **tlsx** | Identidade dos certificados (CN, SANs) | SAN em multi-tenant = correlação fraca |

**Conceito-chave:** um domínio é descartável; infraestrutura é mais cara de trocar.
IPs, ASN, stack e padrões de certificado tendem a sobreviver mais que a landing
page. Vários IPs na mesma `/24` é correlação que sustenta atribuição.

**Saída do bloco:** o mapa da infraestrutura.

---

## Bloco 3 — Desanonimização do operador

**Pergunta:** onde está a origem real, e a quem ela se liga?

Aplica-se o conceito de **classes de misconfig** — tipos de erro previsíveis que
entregam o que o operador não queria expor. As três mais produtivas:

1. **Endpoint de debug exposto** (ex.: `phpinfo`, `.env`, `install.php`,
   `/server-status`). Kits de phishing baixados de fóruns trazem esses arquivos; o
   operador sobe tudo sem limpar e expõe o IP real e a configuração do servidor.
2. **IP de origem por trás de proxy/CDN.** O IP real costuma vazar pelo histórico
   DNS (de antes de o domínio entrar na CDN), pelos registros de e-mail (MX/SPF,
   que raramente passam pela CDN) ou por subdomínios não-proxied.
3. **Reuso de favicon.** Motores como Shodan e Censys indexam o hash do favicon.
   Se o operador reusa o mesmo ícone (do kit ou de um site próprio) em vários
   hosts, o hash liga essas propriedades entre si.

**Conceito-chave:** uma classe sozinha pode ser coincidência. Duas ou três
classes apontando para a mesma infraestrutura é assinatura.

**Saída do bloco:** uma hipótese de atribuição defensável + IOCs para bloqueio
(IP, range, ASN, hash de favicon, fingerprints de certificado).

---

## Preservação de evidência

Toda coleta deve registrar: **data e hora (UTC), URL, IP resolvido, resposta HTTP,
conteúdo salvo e hash (SHA-256), comando usado e a cadeia de custódia.** Páginas
públicas mudam ou somem; sem preservação no momento da análise, o achado perde
valor probatório.

Formulação segura para o registro: *"consulta passiva a recurso publicamente
acessível, sem autenticação, sem bypass, sem exploração de vulnerabilidade, sem
alteração de conteúdo e sem requisição de dado sigiloso a provedor."*

---

## O entregável final

A análise técnica de phishing produz um **pacote de atribuição**, não um "é spam":

- Domínio fraudulento + IP real, com a cadeia de evidência.
- ASN e provedor de hospedagem — para acionar abuse e takedown.
- Domínios e hosts irmãos — para dimensionar a escala da operação.
- IOCs para bloqueio defensivo.
- A distinção clara entre **atribuição técnica** (o que a evidência sustenta) e
  **acusação pessoal** (que exige muito mais).
