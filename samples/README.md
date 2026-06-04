# Amostras de e-mail (sintéticas)

Estes arquivos `.eml` são **amostras sintéticas**, criadas para o treinamento.
Use-as para praticar a leitura de cabeçalho do Bloco 1.

## ⚠️ Importante

- Os e-mails são **fabricados** — não foram enviados nem recebidos de verdade.
- Os domínios (`suporte-bradzco.com`, `onmicrosoft-account-365.com`) e os IPs são
  **fictícios e não existem**. Não tente acessá-los, resolvê-los ou varrê-los.
- As marcas eventualmente citadas (bancos, provedores) aparecem **apenas** no
  contexto didático de "como um phishing tenta imitar uma marca legítima". Não há
  qualquer associação real entre essas marcas e os domínios fictícios.
- Os arquivos não contêm anexos, links ativos nem payload — só texto de cabeçalho
  e corpo para análise.

## As amostras

| Arquivo | Cenário didático | O que treina |
|---|---|---|
| `sample-01.eml` | Typosquat de banco, sem autenticação | Leitura de `Received`, `Authentication-Results` (spf=fail, dkim=none, dmarc=fail), divergência de remetente |
| `sample-02.eml` | Typosquat de provedor, com DKIM próprio | Alinhamento DMARC, `From` falso vs domínio autenticado, cadeia `Received` com salto intermediário |

## Como praticar

```bash
# leia só o cabeçalho
sed -n '/^$/q;p' sample-01.eml

# a linha de autenticação primeiro
grep -iA 3 '^Authentication-Results:' sample-01.eml

# a cadeia Received (de baixo para cima)
grep -i '^Received:' sample-01.eml

# compare os campos de remetente
grep -iE '^(From|Reply-To|Return-Path):' sample-01.eml
```

Pergunte-se, para cada amostra: **qual campo foi declarado pelo atacante e qual foi
carimbado por um servidor confiável?** A resposta a essa pergunta é o coração da
forense de e-mail.
