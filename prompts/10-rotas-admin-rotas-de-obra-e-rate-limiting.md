# Prompt 10 — Rotas admin, rotas de obra e rate limiting

> **Tema:** Porta 3 — Rotas admin · **Referência no livro:** Capítulo 7

**Quando usar:** ao trancar a sala da chave-mestra — o inventário de rotas sempre surpreende.

## O prompt

```text
Preciso fechar as rotas sensíveis deste app. Faça o seguinte:

1. INVENTÁRIO COMPLETO: liste TODAS as rotas do projeto — páginas e
   endpoints de API, incluindo as que não aparecem em nenhum menu.
   Classifique cada uma: PÚBLICA / USUÁRIO LOGADO / ADMIN / OBRA
   (teste, debug, seed, ferramentas de desenvolvimento).

2. ROTAS ADMIN: para cada rota classificada como ADMIN, garanta verificação
   NO SERVIDOR de que o usuário autenticado tem papel de administrador,
   consultando a fonte de verdade no banco — nunca confiando em informação
   enviada pelo navegador ou na simples ocultação do link. Use o mecanismo
   central de permissões do projeto (criado no trabalho de autorização);
   se não existir, crie-o.

3. ONDE VIVE O PAPEL: me mostre onde está gravado que um usuário é admin
   (tabela/campo) e confirme que um usuário comum não tem como alterar o
   próprio papel por nenhuma rota do app.

4. ROTAS DE OBRA: remova do app publicado todas as rotas de teste, debug e
   seed. Se alguma for necessária ao desenvolvimento, garanta que só exista
   no ambiente local, nunca em produção. Liste o que foi removido.

5. RATE LIMITING: adicione limite de tentativas nas rotas de login (espera
   crescente após erros seguidos, por conta e por origem), cadastro e
   recuperação de senha. O limite não deve incomodar um usuário legítimo
   que errou a senha duas vezes.

6. Ao final: tabela-resumo com rota | classificação | proteção antes |
   proteção agora. Em português simples.

Se remover alguma rota de obra puder afetar algo, me pergunte antes.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 7 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
