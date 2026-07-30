# Prompt 12 — Direitos do titular: exportar e apagar

> **Tema:** LGPD · **Referência no livro:** Capítulo 8

**Quando usar:** para implementar o "meus dados" e o "apagar minha conta" que apagam de verdade.

## O prompt

```text
Implemente os direitos do titular previstos na LGPD para o usuário logado
neste app:

1. EXPORTAÇÃO ("meus dados"): um botão na área da conta que gera e baixa um
   arquivo (JSON) com TODOS os dados pessoais daquele usuário presentes no
   sistema — de todas as tabelas onde ele aparece. Antes de implementar, me
   liste quais tabelas serão incluídas para eu confirmar que nenhuma ficou
   de fora.

2. EXCLUSÃO ("apagar minha conta"): um botão que, após confirmação clara do
   usuário (ex.: digitar "APAGAR"), remove ou anonimiza todos os dados
   pessoais dele em TODAS as tabelas. Regras:
   - Dados que precisam ser mantidos por obrigação legal (ex.: registros
     fiscais de uma compra) devem ser ANONIMIZADOS, não simplesmente
     mantidos com o nome da pessoa. Me diga quais são esses casos, se houver.
   - "Apagar conta" NÃO pode ser só marcar como inativo deixando os dados
     pessoais intactos no banco.
   - A operação deve ser irreversível e o usuário deve ser avisado disso.

3. Antes de aplicar, me mostre a lista de tabelas afetadas em cada operação
   e o que exatamente será apagado ou anonimizado em cada uma.

Responda e comente tudo em português.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 8 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
