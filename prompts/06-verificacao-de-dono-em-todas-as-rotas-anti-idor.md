# Prompt 06 — Verificação de dono em todas as rotas (anti-IDOR)

> **Tema:** Porta 3 — Permissões · **Referência no livro:** Capítulo 4

**Quando usar:** ao fechar a porta das permissões — obrigatório em qualquer app com servidor/API próprio.

## O prompt

```text
Preciso corrigir falhas de autorização (IDOR) neste projeto. Faça o seguinte:

1. Liste TODAS as rotas/endpoints do app que recebem um identificador de
   recurso (id de pedido, usuário, documento, mensagem, etc.), seja pela URL
   ou pelo corpo da requisição.

2. Para cada uma, verifique se o código confirma que o usuário AUTENTICADO é
   o dono (ou tem permissão explícita) sobre aquele recurso ANTES de ler,
   editar ou apagar. Marque cada rota como PROTEGIDA ou VULNERÁVEL.

3. Corrija TODAS as rotas vulneráveis adicionando essa verificação de dono no
   servidor. A verificação deve rodar no backend, nunca depender de o frontend
   "esconder o botão".

4. Padronize: em vez de repetir a mesma checagem copiada e colada em cada
   rota (o que faz uma delas cedo ou tarde ser esquecida), crie um mecanismo
   único e central de verificação de permissão e aplique em todas. Explique
   em português como esse mecanismo funciona.

5. Verifique também as rotas administrativas: elas devem exigir verificação
   de papel "admin" no SERVIDOR. Esconder a tela /admin do menu não é
   proteção — a rota precisa recusar quem não é admin mesmo se digitarem o
   endereço direto.

6. Se meu app usa Supabase/Firebase com acesso direto do frontend, confirme
   que o RLS/Security Rules também está ativo como segunda camada, e me avise
   se não estiver.

7. Ao final: tabela-resumo com rota | recebia id? | estava protegida? |
   o que foi corrigido.

Não altere funcionalidades. Se alguma correção puder afetar uma tela que hoje
funciona, me avise antes — provavelmente é uma tela que acessava dados de
forma indevida e precisamos ajustar o jeito certo.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 4 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
