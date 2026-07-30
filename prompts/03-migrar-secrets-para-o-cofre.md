# Prompt 03 — Migrar secrets para o cofre

> **Tema:** Porta 1 — Segredos · **Referência no livro:** Capítulo 2

**Quando usar:** ao fechar a porta dos segredos — e sempre que a caça do F12 encontrar chave exposta.

## O prompt

```text
Preciso eliminar qualquer segredo exposto neste projeto. Faça o seguinte:

1. Varra TODO o código (incluindo arquivos de configuração) e liste cada
   chave de API, token, senha ou credencial encontrada, informando:
   arquivo, serviço a que pertence, e se está em código de frontend
   (entregue ao navegador) ou apenas no servidor.

2. Classifique cada uma: PÚBLICA (feita para o frontend, como publishable
   keys e anon keys) ou SECRETA (deve existir só no servidor).

3. Para cada chave SECRETA no frontend: crie uma rota no backend que faça
   a chamada ao serviço em nome do frontend, e altere o frontend para usar
   essa rota. A chave passa a viver APENAS em variável de ambiente do
   servidor.

4. Mova também as chaves secretas que estão corretas de lugar mas escritas
   direto no código ("hardcoded") para variáveis de ambiente.

5. Garanta que o arquivo de variáveis locais (.env) está no .gitignore e
   NUNCA é enviado ao repositório.

6. Me entregue: (a) a lista de variáveis de ambiente que preciso cadastrar
   no painel da plataforma, com o nome exato de cada uma; (b) um resumo do
   que mudou, em português simples; (c) a lista de chaves que você
   classificou como SECRETAS e que estavam expostas — porque essas eu vou
   precisar TROCAR no serviço de origem, não só esconder.

Não quebre nenhuma funcionalidade. Se alguma mudança exigir decisão minha,
pergunte antes.
```

## Observações

Não esqueça: chave exposta se troca, não se esconde — a tabela de rotação por serviço está no Capítulo 2.

## Como conferir o resultado

Não aceite o "pronto, tudo protegido!" da IA sem verificar com os próprios olhos. Os testes manuais correspondentes estão no Capítulo 2 do livro — e o resumo está em [`CHECKLISTS.md`](../CHECKLISTS.md).

## Regras de ouro

1. **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
2. **Uma porta por vez.** Nunca mande "corrigir tudo" num prompt só — é assim que apps quebram e você perde o rastro do que mudou.

---

← [Índice de prompts](../README.md)
