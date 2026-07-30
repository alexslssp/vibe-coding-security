# Prompt 07 — Teste de autorização com dois usuários

> **Tema:** Porta 3 — Permissões · **Referência no livro:** Capítulo 4

**Quando usar:** imediatamente após o Nº 6 — e sempre que criar rotas novas que recebem id.

## O prompt

```text
Crie testes que confirmem as correções de autorização:

1. Com dois usuários (A e B), para cada rota que recebe id, confirme que B
   NÃO consegue ler, editar nem apagar recursos de A. Resultado esperado:
   erro de permissão (403).

2. Confirme que um usuário comum NÃO acessa nenhuma rota administrativa,
   nem digitando o endereço direto.

3. Me mostre cada verificação como ✅ passou / ❌ falhou, com uma frase.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 4 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
