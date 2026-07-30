# Prompt 09 — Cabeçalhos de segurança e erros seguros

> **Tema:** Borda — HTTPS e headers · **Referência no livro:** Capítulo 6

**Quando usar:** ao fechar a borda — a vitória de 15 minutos. Meça antes e depois no securityheaders.com.

## O prompt

```text
Preciso configurar as proteções de borda deste app. Faça o seguinte,
adequado à plataforma onde este projeto é publicado (identifique qual é):

1. Confirme que o HTTPS está ativo e que o app redireciona qualquer acesso
   sem HTTPS para a versão segura.

2. Configure os cabeçalhos de segurança HTTP recomendados:
   - Strict-Transport-Security (HSTS)
   - Content-Security-Policy (CSP) — comece por uma política que permita o
     que este app realmente usa (meus próprios domínios, e as origens
     externas que eu de fato carrego, como fontes ou APIs). Liste para mim
     quais origens externas você incluiu e por quê, para eu validar.
   - X-Frame-Options (impedir que meu app seja carregado em moldura de
     outros sites)
   - X-Content-Type-Options: nosniff
   - Referrer-Policy (com um valor razoável de privacidade)

3. Trate os erros: garanta que erros mostrados ao USUÁRIO sejam mensagens
   genéricas e amigáveis, sem detalhes técnicos, stack traces, nomes de
   arquivos, estrutura de banco ou versões. Os detalhes completos devem ir
   apenas para os logs do servidor.

4. Confirme que o app está em modo de PRODUÇÃO no deploy (não em modo de
   desenvolvimento, que expõe erros detalhados).

5. Ao final: me diga onde essas configurações ficaram (qual arquivo ou
   painel) para eu conseguir revisá-las depois, e me explique a política
   de CSP em português simples.

Não quebre funcionalidades. A CSP é a mais delicada: se ela puder bloquear
algo que o app usa de verdade (uma fonte, um script legítimo, uma imagem
externa), me avise antes de aplicar, para ajustarmos a lista.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 6 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
