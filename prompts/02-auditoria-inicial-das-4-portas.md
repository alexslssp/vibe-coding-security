# Prompt 02 — Auditoria inicial das 4 portas

> **Tema:** Auditoria inicial · **Referência no livro:** Capítulo 1

**Quando usar:** uma vez, no começo da jornada — gera o relatório-base que você compara com a auditoria final.

## O prompt

```text
Faça uma auditoria de segurança inicial deste projeto e me entregue um
relatório EM PORTUGUÊS SIMPLES, sem jargão, organizado em 4 seções:

1. SEGREDOS: existe alguma chave de API, senha ou token no código do
   frontend (entregue ao navegador) ou escrito direto no código? Liste
   cada um, dizendo de que serviço é.

2. BANCO DE DADOS: as tabelas têm regras de acesso ativas (RLS no Supabase /
   Security Rules no Firebase)? Liste cada tabela e diga se está protegida
   ou aberta.

3. PERMISSÕES: as rotas que recebem um identificador (id de pedido, usuário,
   documento) verificam se o usuário logado é dono do recurso antes de
   responder? Existem rotas administrativas sem verificação de papel admin
   no servidor? Liste as vulneráveis.

4. ENTRADAS: os dados enviados pelo usuário são validados no servidor
   (tipos, tamanhos, sanitização)? Liste os endpoints sem validação.

Para cada problema encontrado, classifique: CRÍTICO / ALTO / MÉDIO, e
explique em uma frase o que alguém mal-intencionado conseguiria fazer.

NÃO corrija nada ainda. Só o relatório. As correções faremos uma a uma.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 1 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
