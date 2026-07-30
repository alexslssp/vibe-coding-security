# Prompt 17 — PROMPT MESTRE: auditoria completa mensal

> **Tema:** Rotina · **Referência no livro:** Capítulo 11

**Quando usar:** uma vez por mês (agendado no calendário), após um incidente, ou antes de um lançamento importante. Corrija o relatório de cima para baixo, um item por vez.

## O prompt

```text
Faça uma auditoria de segurança COMPLETA deste app e me entregue um relatório
em português simples, organizado por área. Para cada problema: gravidade
(CRÍTICO / ALTO / MÉDIO / BAIXO), o que um atacante conseguiria fazer, e a
correção recomendada. NÃO corrija nada ainda — primeiro o relatório completo,
depois decidimos a ordem.

1. SEGREDOS: chaves/tokens/senhas expostos no frontend ou no código;
   ausência de limites de gasto nos serviços pagos por uso.

2. BANCO DE DADOS: tabelas sem RLS/regras de acesso; políticas fracas;
   dados sensíveis sem proteção adequada.

3. PERMISSÕES: rotas que recebem id sem verificação de dono (IDOR); rotas
   admin sem verificação de papel no servidor; possibilidade de um usuário
   alterar o próprio papel.

4. ENTRADAS: endpoints/formulários/uploads sem validação no servidor;
   risco de injection ou XSS; uso de renderização de HTML cru com dado
   de usuário.

5. BORDA: HTTPS e cabeçalhos de segurança; mensagens de erro que vazam
   detalhes técnicos; modo de desenvolvimento ativo em produção.

6. ROTAS ESCONDIDAS: rotas de teste/debug/seed em produção; endpoints
   internos expostos; falta de rate limiting em login/cadastro/recuperação.

7. PAGAMENTOS (se houver): dados de cartão no banco; preço vindo do
   frontend; webhooks sem validação de assinatura; logs com dados sensíveis.

8. IA EMBARCADA (se houver): segredos ou dados de terceiros no prompt;
   decisões críticas dependentes da resposta do modelo; falta de limites
   de uso; chamadas ao provedor feitas do frontend.

9. LGPD/DADOS: dados coletados sem uso ("sem finalidade"); ausência de
   política de privacidade coerente; direitos do titular (exportar/apagar)
   não implementados; transferência internacional não declarada.

10. DEPENDÊNCIAS: bibliotecas do projeto com vulnerabilidades conhecidas
    que deveriam ser atualizadas.

Ao final: uma lista priorizada — o que corrigir primeiro — e um número de
1 a 10 estimando a maturidade de segurança geral do app hoje, com uma frase
justificando.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 11 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
