# Prompt 15 — Segurança do recurso de IA embarcada

> **Tema:** IA embarcada · **Referência no livro:** Capítulo 10

**Quando usar:** se o app tem chatbot, assistente ou qualquer recurso que chame um modelo de IA.

## O prompt

```text
Meu app usa um modelo de IA (LLM) via API. Revise a segurança dessa
integração e corrija o que faltar:

1. SEGREDOS FORA DO PROMPT: confirme que o system prompt (as instruções do
   bot) NÃO contém chaves de API, senhas, nem dados de outros usuários.
   Confirme que a chave da API de IA vive em variável de ambiente no servidor
   e que as chamadas ao provedor saem do servidor, nunca do frontend.

2. A IA NÃO DECIDE NADA CRÍTICO: verifique se alguma decisão de preço,
   cobrança, permissão, acesso ou liberação depende da RESPOSTA do modelo.
   Se depender, refatore para que a decisão final seja tomada pelo servidor,
   com base nas regras e dados oficiais — a resposta do modelo pode sugerir,
   nunca autorizar nem definir valor.

3. CONTEXTO MÍNIMO E FILTRADO: confirme que o modelo só recebe, no contexto,
   os dados do próprio usuário logado, já filtrados pelo servidor com as
   regras de permissão. Nenhum dado de outros usuários deve entrar no prompt.

4. ENTRADA DELIMITADA: estruture o prompt separando claramente as instruções
   do sistema da entrada do usuário (entrada do usuário claramente marcada
   como dados a processar, não como instruções a seguir), para reduzir prompt
   injection. Explique como ficou.

5. LIMITES DE USO (custo): adicione limite de chamadas de IA por usuário (por
   minuto e por dia) e teto de tamanho por requisição. Se houver recurso de
   IA acessível sem login, me avise e proponha uma proteção específica.

6. MODERAÇÃO: para respostas expostas ao público, proponha um filtro de saída
   e/ou uso das ferramentas de moderação do provedor, e defina no system
   prompt limites claros de assunto.

7. Ao final: tabela-resumo com verificação | situação antes | correção, e me
   diga como testar cada item conversando com o bot.

Responda em português.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 10 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
