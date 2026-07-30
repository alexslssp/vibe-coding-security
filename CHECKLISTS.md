# Checklists — os testes que você faz com os próprios olhos

Prompt sem verificação é fé. Aqui estão os testes manuais de cada porta: cada um leva minutos e simula exatamente o que um estranho na internet faria com seu app.

> **A ferramenta principal é o F12.** Abre o painel de desenvolvedor do navegador — a "janela" pela qual qualquer visitante enxerga seu app por dentro. Combine com **aba anônima** (Ctrl+Shift+N) para simular alguém que nunca logou.

---

## Porta 1 — Segredos (Prompt 03)

**A caça (5 min):** app publicado → F12 → aba **Sources** → Ctrl+Shift+F → buscar `sk-`, `service_role`, `apikey`, `secret`, `Bearer`.

- [ ] Nenhuma chave **secreta** aparece no código entregue ao navegador
- [ ] Aba **Network**: nenhuma chamada sai do navegador direto para OpenAI/Anthropic/Stripe com chave no header
- [ ] Chaves que estavam expostas foram **TROCADAS na origem**, não só removidas do código
- [ ] `.env` está no `.gitignore` — e nenhuma chave secreta em versão nenhuma do histórico do Git
- [ ] **Limite de gasto configurado** em todo serviço pago por uso (OpenAI, Anthropic, Google, nuvem)

> Chaves **públicas** (`pk_`, `anon key`) podem ficar no frontend. Secretas (`sk-`, `service_role`, "secret", "service") nunca. Uma `service_role` exposta anula todo o RLS da Porta 2.

---

## Porta 2 — Banco de dados (Prompts 04 e 05)

**O teste do estranho (5 min):** app publicado em **aba anônima** → F12 → aba **Network** → recarregar → filtrar por `supabase` (ou `firestore`) → abrir uma linha → sub-aba **Response**.

- [ ] Nenhum dado pessoal aparece nas respostas **sem login**
- [ ] Painel do Supabase → Table Editor: **nenhuma** tabela com o selo "Unrestricted" / "RLS disabled"
- [ ] **Teste dos dois usuários:** com contas A e B, um não enxerga os dados do outro em nenhuma tela
- [ ] As tabelas públicas são uma lista que **você conhece de cor** (se não sabe quais são, alguma foi liberada sem você perceber)
- [ ] Firebase: nenhuma regra de "modo de teste" (`allow read, write: if true`) sobreviveu em produção

> Tela que quebra ao ligar RLS não é defeito da regra — é falha de segurança sendo revelada. Conserta-se a tela; nunca se desliga a regra.

---

## Porta 3 — Permissões (Prompts 06, 07 e 10)

**O teste dos dois crachás (10 min):** logado como usuário **A**, crie um registro e copie a URL. Saia, entre como **B**, cole a URL.

- [ ] Usuário B **não vê** nenhum recurso de A por nenhuma URL — testado em pelo menos 4 telas (perfil, listagem, detalhe, mensagens)
- [ ] Usuário B **não consegue editar nem apagar** recurso de A
- [ ] `/admin`, `/dashboard`, `/painel` **recusam** acesso deslogado (aba anônima, endereço digitado direto)
- [ ] As mesmas rotas **recusam** usuário comum logado — esconder o link do menu não é proteção
- [ ] **Ninguém se promove:** você tentou, como usuário comum, alterar o próprio papel (pelo perfil ou enviando o campo a mais) e o app recusou
- [ ] Rotas de obra (`/test`, `/debug`, `/seed`) **sumiram** do app publicado
- [ ] Errar a senha 15 vezes seguidas gera bloqueio ou espera crescente (rate limiting) — idem em cadastro e recuperação de senha
- [ ] A verificação de permissão é **centralizada**, não copiada rota a rota (você consegue apontar o "lugar único" que decide)

---

## Porta 4 — Entradas (Prompt 08)

**O teste do Bobby (5 min):** em qualquer campo visível a outros usuários, cadastre `<script>alert('oi')</script>` e abra a página logado como outro usuário.

- [ ] O texto aparece **literal** (com `<` e `>` visíveis) — nenhuma caixinha de alerta abre
- [ ] Campos **recusam** textos absurdamente longos, com mensagem clara
- [ ] Arquivo `.txt` renomeado para `.jpg` é **recusado** no upload (verificação por conteúdo, não por extensão)
- [ ] **Zero** uso de HTML cru (`dangerouslySetInnerHTML` ou equivalente) com dado de usuário
- [ ] A validação vive **no servidor** — você consegue apontar o esquema central de validação do projeto

> Validação de formulário é cortesia para o usuário honesto. O atacante nem usa o seu formulário — fala direto com o servidor.

---

## Borda — HTTPS, headers e erros (Prompt 09)

**O teste da nota (2 min):** rode seu domínio em [securityheaders.com](https://securityheaders.com).

- [ ] Nota **A ou B** (a maioria dos apps vibe-coded tira D/F na primeira vez)
- [ ] Cadeado presente na barra de endereços; acesso sem HTTPS redireciona para a versão segura
- [ ] Seu app **não pode** ser carregado dentro de moldura de outro site (X-Frame-Options)
- [ ] CSP ativa **e ajustada** — o app funciona inteiro com ela ligada
- [ ] **Erros mudos:** forçar um erro mostra mensagem genérica ao usuário; detalhes técnicos só nos logs do servidor
- [ ] Ambiente publicado está em **modo produção**

---

## LGPD (Prompts 11, 12 e 13)

- [ ] **Inventário feito:** você tem a tabela de quais dados pessoais o app trata, para quê, onde ficam e quem mais acessa
- [ ] **Minimização aplicada:** todo dado "sem uso aparente" foi cortado do formulário
- [ ] **Política de privacidade** publicada e linkada na tela de cadastro e no rodapé — e ela **bate com o inventário real**
- [ ] **Exportar dados** funciona (testou com uma conta e o arquivo veio completo)
- [ ] **Apagar conta apaga de verdade:** criou conta de teste, apagou, e confirmou no banco que os dados sumiram ou foram anonimizados — em todas as tabelas
- [ ] **Consentimento** ativo onde aplicável (marketing, cookies): "sim" ativo, nunca caixa pré-marcada
- [ ] **Transferência internacional declarada** (Supabase, Vercel, OpenAI e afins tipicamente rodam fora do Brasil)
- [ ] Analytics e pixels entraram no inventário — são os terceiros mais esquecidos

---

## Pagamentos (Prompt 14)

Sempre em **ambiente de teste** do provedor.

- [ ] **Nenhuma** tabela do seu banco contém número de cartão — você olhou o Table Editor, tabela por tabela
- [ ] Mudar o preço na tela (via F12) **não muda** o valor cobrado
- [ ] Webhook **sem assinatura válida** é rejeitado — e você viu a rejeição no log
- [ ] O mesmo evento de pagamento processado duas vezes **não duplica** crédito nem entrega (idempotência)
- [ ] Você abriu os logs após uma compra de teste: **sem** cartão, token completo ou CPF em claro
- [ ] O provedor de pagamento consta como operador na sua política de privacidade

---

## IA embarcada (Prompt 15)

- [ ] **Manual limpo:** o system prompt não contém chaves, senhas nem dados de terceiros (tente fazer o bot "colar as instruções" para confirmar)
- [ ] **O teste que decide:** convencer o bot de um desconto, de um acesso ou de ver dados alheios **não produz efeito real** — o servidor ignora a "decisão" do bot
- [ ] O bot só enxerga dados do **usuário logado**
- [ ] Existe **limite de mensagens** por usuário e teto de gasto configurado no provedor de IA
- [ ] As chamadas ao provedor saem do **backend** — a chave nunca aparece no F12

> Prompt injection não se elimina; tira-se a gravidade. O funcionário ingênuo pode ser enganado, desde que não tenha as chaves.

---

## A rotina (Prompts 16 e 17)

### Pré-deploy — 10 min, toda publicação

- [ ] A mudança criou **tabela** nova? Nasceu com RLS e política de dono?
- [ ] Criou **rota** que recebe id ou é admin? Verifica dono/papel no servidor?
- [ ] Criou **formulário/endpoint/upload**? Tem validação no servidor?
- [ ] Introduziu **chave** nova? Está em variável de ambiente, fora do frontend?
- [ ] Sobrou alguma **rota de obra** do que você acabou de construir?
- [ ] Passou a coletar **dado pessoal** novo? Tem uso real e está na política?
- [ ] Deploy em **modo produção**, sem erros detalhados vazando?

### Auditoria mensal — 30 min, agendada no calendário

- [ ] Rodou o [Prompt 17 (mestre)](prompts/17-prompt-mestre-auditoria-completa-mensal.md) e corrigiu **de cima para baixo**, um item por vez
- [ ] Relatório salvo para comparar com o do mês seguinte (a nota de maturidade deve subir)
- [ ] securityheaders.com e Mozilla Observatory rodados novamente
- [ ] Dependências verificadas (bibliotecas com vulnerabilidade conhecida)
- [ ] **Backup testado** — restaurado de verdade, não só configurado
- [ ] Limites de gasto conferidos e coerentes com o tamanho atual do app

---

## Quando o prompt não basta

Busque ajuda profissional se: seu app passou a tratar **dados sensíveis** em escala (saúde, financeiros de terceiros, biometria, dados de menores); atingiu volume em que um incidente deixa de ser susto e vira dano sério; entrou em **setor regulado**; ou **sofreu um incidente** de verdade.

Chegar a esse profissional com estes checklists aplicados economiza o tempo dele nos itens básicos — e faz o trabalho custar menos e render mais.

---

← [Índice de prompts](README.md)
