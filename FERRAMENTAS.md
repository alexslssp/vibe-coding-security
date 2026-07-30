# Guia por ferramenta

> Ferramenta por ferramenta: onde ficam as configurações, as armadilhas conhecidas de cada plataforma e o prompt de auditoria adaptado. Use como referência rápida — os conceitos e testes completos estão nos capítulos indicados.

> **Aviso de validade:** ferramentas de vibe coding mudam rápido — painéis são reorganizados, padrões de segurança melhoram (ou pioram) entre versões. Este guia reflete o comportamento conhecido das plataformas na data de publicação; se algo não bater com o que você vê na tela, os princípios dos capítulos continuam valendo — só o caminho do clique mudou. Este arquivo é a versão sempre atualizada — se divergir do livro impresso, este manda.

---

## Lovable

**Perfil:** app completo gerado por conversa, tipicamente React + Supabase. O caso mais comum do livro — e a origem do CVE-2025-48757 (Capítulo 3).

**Onde ficam as coisas:**
- **Banco e RLS:** painel do Supabase conectado ao projeto → Table Editor (o selo "Unrestricted" denuncia tabela sem RLS) e Authentication → Policies.
- **Secrets:** campo próprio de secrets (via integração/Edge Functions) — nunca cole chave como texto no chat do projeto.
- **Backend:** Edge Functions do Supabase — é onde vivem webhooks, chamadas de IA e lógica de servidor.

**As 3 armadilhas do Lovable:**
1. **Tabela nova sem RLS.** Mesmo com as melhorias pós-CVE, todo prompt que cria tabela merece a frase "com RLS ativado e política de dono". Visite o painel do Supabase após qualquer mudança grande. (Capítulo 3)
2. **Chave colada no chat.** Chave que passou pelo chat do projeto em algum momento deve ser tratada como exposta: rotacione. (Capítulo 2)
3. **App 100% frontend + Supabase:** sem servidor no meio, a autorização mora inteira no RLS — as políticas precisam ser impecáveis, porque são a única camada. (Capítulo 4)

**Auditoria expressa:** rode o Prompt Mestre (Prompt 17) e, adicionalmente, confira com os próprios olhos o Table Editor do Supabase: zero selos "Unrestricted".

---

## Bolt.new

**Perfil:** irmão do Lovable no fluxo (chat → app), mesmo ecossistema típico (React/Next + Supabase), mesmas prioridades.

**Onde ficam as coisas:**
- **Variáveis de ambiente:** configuração do projeto; ao publicar, confirme que as variáveis existem também no ambiente de produção (funcionar no preview não garante o publicado).
- **Banco:** painel do Supabase conectado, mesmo fluxo do Lovable.

**As 3 armadilhas do Bolt:**
1. **A chamada de IA no frontend.** O atalho clássico: OpenAI chamada direto do navegador, chave junto. Caça do Capítulo 2 obrigatória.
2. **Supabase conectado manualmente** escapa dos padrões da ferramenta com mais frequência — RLS e políticas merecem dupla checagem. (Capítulo 3)
3. **Preview vs. produção:** diferenças de configuração entre os dois ambientes (variáveis, modo de erro) — o checklist pré-deploy do Capítulo 11 pega.

**Auditoria expressa:** Prompt Mestre + painel Supabase + F12 no app publicado (não no preview).

---

## v0 / Vercel (Next.js)

**Perfil:** geração de interfaces e apps Next.js, deploy na Vercel. O mais "de desenvolvedor" dos geradores por chat.

**Onde ficam as coisas:**
- **Variáveis de ambiente:** Vercel → Project → Settings → Environment Variables.
- **Headers de segurança:** `vercel.json` ou configuração de headers do Next.
- **Backend:** Route Handlers e Server Actions.

**As 3 armadilhas do v0/Next:**
1. **O prefixo `NEXT_PUBLIC_`.** Variável com esse prefixo é entregue ao navegador — o nome avisa. Chave secreta com `NEXT_PUBLIC_` é vazamento com etiqueta. (Capítulo 2)
2. **Server Actions sem verificação.** Recebem id e agem sem conferir dono nem papel, confiando que "só quem vê o botão chama" — não é verdade, qualquer um chama direto. Toda action começa validando entrada (Capítulo 5) e verificando permissão (Caps. 4 e 7).
3. **`dangerouslySetInnerHTML`** em componentes de conteúdo — a porta de XSS favorita do ecossistema React. Busque no projeto inteiro. (Capítulo 5)

**Auditoria expressa:** Prompt Mestre + busca por `NEXT_PUBLIC_` e `dangerouslySetInnerHTML` + securityheaders.com.

---

## Replit

**Perfil:** ambiente completo (editor + execução + deploy) com agente de IA; frameworks variados — as recomendações dependem do que roda por baixo.

**Onde ficam as coisas:**
- **Secrets:** aba Secrets (ícone de cadeado) — é o lugar certo; o bloqueio automático de commits com chaves óbvias ajuda, mas não substitui a caça do Capítulo 2.
- **Headers/erros:** no código do servidor (middleware), conforme o framework.

**As 3 armadilhas do Replit:**
1. **Framework variável = padrão de segurança variável.** Peça sempre à IA: "qual framework este projeto usa e onde ficam validação, middleware e configuração de produção?" — e aplique os capítulos a partir daí.
2. **Modo desenvolvimento em produção** (erros detalhados vazando) é mais comum aqui pela natureza do ambiente. Teste do erro do Capítulo 6 obrigatório.
3. **Rotas de obra** (`/test`, `/seed`) sobrevivem com frequência ao deploy — inventário do Capítulo 7 obrigatório.

**Auditoria expressa:** Prompt Mestre + teste do erro + inventário de rotas.

---

## Cursor / Claude Code / Windsurf

**Perfil:** o usuário "meio técnico" — você conversa com a IA dentro de um ambiente de desenvolvimento real, com controle (e responsabilidade) totais sobre código, deploy e infraestrutura.

**Onde ficam as coisas:** onde você decidir — e é exatamente esse o ponto: nenhum padrão de plataforma te protege por baixo.

**As vantagens de quem tem controle total (use-as):**
1. **Verificador de secrets no repositório:** *"configure o gitleaks para rodar antes de cada commit"* — barra a chave antes de entrar no histórico do Git. (Capítulo 2)
2. **Middleware centralizado:** autorização por papel, rate limiting e headers de segurança aplicados de uma vez a todas as rotas — o padrão profissional que as outras plataformas dificultam. (Caps. 4, 6, 7)
3. **Testes automatizados de segurança:** os testes de dois usuários (Capítulo 4) e de webhook sem assinatura (Capítulo 9) podem virar testes permanentes do projeto, rodando a cada mudança.

**As 2 responsabilidades extras:**
1. **`.env` + `.gitignore` desde o primeiro commit** — ninguém faz por você.
2. **Dependências:** a verificação de bibliotecas vulneráveis (Capítulo 11) é totalmente sua — inclua no ritual mensal.

**Auditoria expressa:** Prompt Mestre + gitleaks + verificação de dependências.

---

## Firebase (aparece com v0, Replit e apps mobile)

**Perfil:** não é ferramenta de vibe coding — é o banco/backend do Google que muitos apps gerados usam no lugar do Supabase. Entra aqui porque a "tradução" das proteções é diferente.

**A tabela de tradução:**

| Conceito do livro | No Supabase | No Firebase |
|---|---|---|
| Bibliotecário do banco (Capítulo 3) | Row Level Security + Policies | Security Rules (Firestore/Storage) |
| Papel de admin (Capítulo 7) | Coluna/tabela de papel + política | Custom claims (definidas só por backend) |
| Regra de estrutura de dados (Capítulo 5) | Constraints + validação na API | Validação de estrutura nas Rules |

**As 3 armadilhas do Firebase:**
1. **O "modo de teste" com prazo.** Regras de teste (`allow read, write: if true`) valem 30 dias e muita gente esquece — é a sala sem porta com hora marcada. Confira as Rules publicadas, hoje. (Capítulo 3)
2. **`isAdmin` editável pelo dono.** Papel guardado em documento que o próprio usuário escreve = autopromoção liberada. Papel vive em custom claims ou documento que só o backend escreve. (Capítulo 7)
3. **Cloud Functions rodam com privilégio total:** as Rules não valem para elas — toda verificação de dono/papel precisa estar explícita no código da função. (Capítulo 4)

---

## Base44, FlutterFlow e plataformas fechadas

**Perfil:** construtores mais visuais/fechados, com painéis próprios de dados e permissões.

**O princípio universal (vale para qualquer plataforma que surgir depois deste livro):** procure nas configurações de dados os termos **"permissions"**, **"access rules"**, **"row-level"** ou **"visibility"** — e aplique a tríade dos capítulos 3, 4 e 7:
1. **Negar por padrão** — nada é legível/editável sem regra explícita.
2. **Liberar por dono** — cada registro pertence a um usuário; só ele lê e edita.
3. **Público só por decisão sua** — leitura pública é exceção declarada, nunca padrão herdado.

Se a plataforma não permite expressar essas três regras, esse é um dado importante sobre a plataforma — considere se ela serve para um app com dados reais de usuários.

---

## O prompt universal de reconhecimento

Chegou numa ferramenta nova, ou herdou um app que não conhece? Antes de qualquer capítulo, cole isto:

```
Me descreva a arquitetura de segurança deste projeto, em português simples:

1. O frontend fala direto com o banco de dados, ou existe um servidor/API
   no meio? (ou os dois?)
2. Qual banco é usado, e qual é o mecanismo de regras de acesso dele
   (RLS, Security Rules, outro)? Ele está ativo?
3. Onde vivem os segredos (variáveis de ambiente? painel? no código?)
4. Onde ficam as rotas/funções de servidor, se existirem?
5. Como o app é publicado, e onde configuro headers e modo de produção?

Só descreva — não mude nada.
```

Com as respostas, você sabe exatamente quais seções deste apêndice e quais capítulos são o seu caminho.


---

← [Índice de prompts](README.md)
