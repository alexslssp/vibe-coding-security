# Prompt 08 — Validação server-side de todas as entradas

> **Tema:** Porta 4 — Entradas · **Referência no livro:** Capítulo 5

**Quando usar:** ao fechar a porta das entradas — e depois, sempre que criar formulário, endpoint ou upload novo.

## O prompt

```text
Preciso blindar todas as entradas de dados deste app contra injection e XSS.
Faça o seguinte:

1. Liste TODOS os pontos onde o app recebe dados de fora: formulários, rotas
   de API, uploads, parâmetros de URL, webhooks.

2. Para cada um, verifique se existe validação NO SERVIDOR (não conta a
   validação do formulário no navegador). Marque: VALIDADO ou SEM VALIDAÇÃO.

3. Implemente validação server-side em todos os pontos SEM VALIDAÇÃO, usando
   uma biblioteca de validação padrão do framework deste projeto (ex.: zod ou
   equivalente), definindo para cada campo: tipo, tamanho máximo, formato
   quando aplicável (email, CPF, telefone, URL) e lista de valores permitidos
   quando o campo for de escolha. O que não passar deve ser RECUSADO com erro
   claro, não "corrigido silenciosamente".

4. Confirme que TODAS as consultas ao banco usam parametrização (nenhum dado
   de usuário concatenado dentro de comando SQL ou de consulta). Corrija as
   que não usam.

5. Confirme que todo texto vindo de usuário é exibido com escape (como texto,
   nunca interpretado como HTML/código). Atenção especial a qualquer uso de
   renderização de HTML cru (como dangerouslySetInnerHTML ou equivalente):
   liste cada ocorrência e me pergunte antes de manter qualquer uma.

6. Se houver upload de arquivos: valide tipo pelo CONTEÚDO (não pela
   extensão), imponha tamanho máximo, gere um novo nome para o arquivo
   salvo, e armazene em serviço de storage separado do código — jamais em
   pasta executável do app.

7. Ao final: tabela-resumo com entrada | validação antes | o que foi
   adicionado. Em português simples.

Não altere o comportamento para usuários legítimos. Se alguma regra de
validação puder recusar dados reais (ex.: nomes estrangeiros longos),
me pergunte o limite antes de fixar.
```

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 5 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
