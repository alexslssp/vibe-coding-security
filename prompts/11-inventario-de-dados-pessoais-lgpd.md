# Prompt 11 — Inventário de dados pessoais (LGPD)

> **Tema:** LGPD · **Referência no livro:** Capítulo 8

**Quando usar:** base de toda a conformidade — alimenta a política de privacidade (Apêndice B) e o registro de tratamento. Refaça a cada funcionalidade que colete dados novos.

## O prompt

```text
Faça um inventário completo dos dados pessoais que este app trata, para fins
de conformidade com a LGPD. Analise o código, o banco de dados e as
integrações, e me entregue uma tabela com uma linha para cada tipo de dado
pessoal coletado:

Colunas:
- Dado (ex.: nome, email, telefone, CPF, localização, foto, comportamento)
- É dado sensível? (saúde, biometria, origem racial, religião, etc. → SIM/NÃO)
- Onde é coletado (qual tela/formulário)
- Para que serve (finalidade real; se não houver finalidade clara, marque
  "SEM USO APARENTE")
- Onde é armazenado (qual tabela/serviço)
- Enviado para terceiros? (Supabase, Vercel, OpenAI, analytics, etc. — liste
  cada operador que recebe esse dado)
- Por quanto tempo é guardado

Ao final, me destaque:
1. Dados marcados como "SEM USO APARENTE" — candidatos a parar de coletar
   (minimização).
2. Dados sensíveis encontrados — exigem cuidado redobrado.
3. Terceiros no exterior que recebem dados (ex.: servidores nos EUA) — isso é
   transferência internacional e precisa constar na política de privacidade.

Responda em português.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 8 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
