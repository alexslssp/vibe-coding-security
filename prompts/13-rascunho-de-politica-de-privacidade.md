# Prompt 13 — Rascunho de política de privacidade

> **Tema:** LGPD · **Referência no livro:** Capítulo 8

**Quando usar:** depois do Nº 11 — de preferência entregando também o template do Apêndice B como estrutura.

## O prompt

```text
Com base no inventário de dados que fizemos deste app, escreva um rascunho de
política de privacidade adequada à LGPD, em português claro e acessível (não
em juridiquês pesado). Deve conter, no mínimo:

- Quem é o controlador e como entrar em contato (vou preencher meus dados).
- Quais dados pessoais são coletados e a finalidade de cada um (use o
  inventário real, não campos genéricos).
- A base legal de cada tratamento (consentimento ou execução de contrato).
- Com quais operadores/terceiros os dados são compartilhados (Supabase,
  Vercel, OpenAI, etc.) e o fato de alguns estarem no exterior (transferência
  internacional).
- Por quanto tempo os dados são guardados.
- Os direitos do titular (acesso, correção, exclusão, portabilidade) e COMO
  exercê-los neste app (mencione os botões de exportar/apagar que criamos e
  o email de contato).
- Como a segurança dos dados é protegida (em linguagem geral).
- Como a pessoa é avisada em caso de mudança na política.

IMPORTANTE: deixe claramente marcados, entre colchetes, todos os campos que
EU preciso preencher (nome/razão do controlador, email de contato, data).
Não invente informações que você não tem sobre mim.

Ao final, me avise: este é um rascunho educativo; para um app que cresça ou
trate dados sensíveis, recomende revisão por advogado.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 8 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
