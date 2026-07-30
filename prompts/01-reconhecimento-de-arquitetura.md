# Prompt 01 — Reconhecimento de arquitetura

> **Tema:** Reconhecimento · **Referência no livro:** Apêndice A

**Quando usar:** primeiro contato com um app — ferramenta nova, projeto herdado, ou quando você não sabe qual capítulo se aplica.

## O prompt

```text
Me descreva a arquitetura de segurança deste projeto, em português simples:

1. O frontend fala direto com o banco de dados, ou existe um servidor/API
   no meio? (ou os dois?)
2. Qual banco é usado, e qual é o mecanismo de regras de acesso dele
   (RLS, Security Rules, outro)? Ele está ativo?
3. Onde vivem os segredos (variáveis de ambiente? painel? no código?)
4. Onde ficam as rotas/funções de servidor, se existirem?
5. Como o app é publicado, e onde configuro headers e modo de produção?

Só descreva — não mude nada.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Apêndice A do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
