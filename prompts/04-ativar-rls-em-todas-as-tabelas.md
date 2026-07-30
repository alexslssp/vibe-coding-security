# Prompt 04 — Ativar RLS em todas as tabelas

> **Tema:** Porta 2 — Banco de dados · **Referência no livro:** Capítulo 3

**Quando usar:** ao fechar a porta do banco — o prompt mais importante do livro para apps Lovable/Bolt + Supabase.

## O prompt

```text
Preciso proteger meu banco de dados Supabase com Row Level Security. Faça o
seguinte:

1. Liste TODAS as tabelas do projeto e me diga, para cada uma, se o RLS está
   ativado ou desativado.

2. Ative RLS em todas as tabelas, sem exceção.

3. Para cada tabela, crie políticas de acesso seguindo estas regras:
   - Usuário autenticado só pode LER registros que pertencem a ele
     (onde a coluna de dono, como user_id, é igual ao id dele).
   - Usuário autenticado só pode CRIAR registros em seu próprio nome.
   - Usuário autenticado só pode EDITAR e APAGAR registros que pertencem a ele.
   - Usuários não autenticados (anônimos) não acessam NADA, por padrão.

4. Se alguma tabela tiver dados intencionalmente públicos (ex.: catálogo de
   produtos, posts de blog), NÃO presuma: me pergunte antes e crie uma política
   de leitura pública somente para as que eu confirmar.

5. Se alguma tabela não tiver coluna identificando o dono do registro, me avise
   — isso é um problema de estrutura que precisamos resolver antes.

6. Ao final, me entregue uma tabela-resumo em português simples:
   tabela | RLS ativo? | quem pode ler | quem pode escrever

Não altere nenhuma funcionalidade do app. Se alguma política puder quebrar uma
tela existente, me avise antes de aplicar.
```

## Observações

*(Usa Firebase? A adaptação está na seção de particularidades do Capítulo 3.)*

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 3 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
