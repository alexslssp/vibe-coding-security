# Prompt 14 — Auditoria completa do fluxo de pagamento

> **Tema:** Pagamentos · **Referência no livro:** Capítulo 9

**Quando usar:** assim que o app passar a cobrar — e a cada mudança no fluxo de pagamento. Sempre em ambiente de teste do provedor.

## O prompt

```text
Audite toda a integração de pagamento deste app e corrija o que falhar.
Verifique, nesta ordem:

1. DADOS DE CARTÃO: confirme que nenhum número de cartão, validade ou código
   de segurança passa pelo meu servidor ou é gravado em qualquer tabela do
   meu banco. A captura deve acontecer exclusivamente por componente/checkout
   do provedor (Stripe/Asaas/Mercado Pago), e meu banco deve guardar apenas
   identificadores de referência (tokens/ids de cliente). Se existir qualquer
   tabela ou campo com dado de cartão, me avise IMEDIATAMENTE antes de
   qualquer outra coisa.

2. PREÇO NO SERVIDOR: confirme que o valor de toda cobrança é definido no
   servidor (ou no catálogo de preços do provedor), a partir do identificador
   do produto/plano — nunca aceito do navegador. Corrija qualquer fluxo em
   que o valor venha do frontend.

3. WEBHOOKS COM ASSINATURA: todos os webhooks de pagamento devem validar a
   assinatura do provedor ANTES de qualquer ação, usando a chave de
   verificação guardada em variável de ambiente. Aviso sem assinatura válida:
   rejeitar e registrar no log.

4. IDEMPOTÊNCIA: o mesmo evento de pagamento recebido mais de uma vez deve
   produzir efeito uma única vez (sem crédito ou entrega duplicada).

5. CONFERÊNCIA DE VALOR: ao confirmar um pagamento, o valor pago deve ser
   comparado ao valor esperado do pedido; divergência = não liberar e
   registrar para revisão.

6. LOGS LIMPOS: nenhum log deve conter dados de cartão, tokens de pagamento
   completos, CPF ou dados pessoais em claro. Masque o que for necessário.

7. Ao final: tabela-resumo com verificação | situação antes | correção
   aplicada, e me diga em uma frase, para cada item, como EU posso conferir
   com meus próprios olhos.

Trabalhe em ambiente de teste do provedor. Não altere nada do fluxo real de
cobrança sem me avisar antes.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 9 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
