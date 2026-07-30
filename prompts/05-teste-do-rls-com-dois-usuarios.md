# Prompt 05 — Teste do RLS com dois usuários

> **Tema:** Porta 2 — Banco de dados · **Referência no livro:** Capítulo 3

**Quando usar:** imediatamente após o Nº 4 — a prova de que o bibliotecário está trabalhando.

## O prompt

```text
Crie um teste para confirmar que as políticas de RLS funcionam:

1. Usando dois usuários de teste diferentes (crie-os se necessário),
   confirme que o usuário A não consegue ler, editar nem apagar
   registros do usuário B em NENHUMA tabela.

2. Confirme que um cliente anônimo (sem login) não consegue ler nenhuma
   tabela, exceto as que definimos como públicas.

3. Me mostre o resultado de cada verificação em uma lista simples:
   ✅ passou / ❌ falhou, com uma frase de explicação.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 3 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
