# Prompt 16 — Revisão pré-deploy (só o que mudou)

> **Tema:** Rotina · **Referência no livro:** Capítulo 11

**Quando usar:** antes de toda publicação de mudança relevante — 10 minutos, foco no novo.

## O prompt

```text
Vou publicar uma mudança neste app. Antes disso, revise APENAS o que mudou
desde a última versão publicada (as telas, rotas, tabelas e integrações
novas ou alteradas) e me diga, em português simples:

1. Alguma tabela nova sem RLS/regras de acesso?
2. Alguma rota nova que recebe id sem verificar o dono, ou rota admin sem
   verificar papel no servidor?
3. Alguma entrada nova (formulário, endpoint, upload) sem validação no
   servidor?
4. Alguma chave, senha ou segredo novo exposto no frontend ou no código?
5. Alguma rota de teste/debug que ficou para trás?
6. Algum dado pessoal novo sendo coletado que eu deveria refletir na política
   de privacidade?

Para cada item encontrado: gravidade (CRÍTICO/ALTO/MÉDIO) e a correção.
Foque no que mudou, não no app inteiro.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 11 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
