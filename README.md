# Vibe Coding Seguro — Prompts de segurança para apps criados com IA

Os **17 prompts** do livro *Vibe Coding Seguro*, prontos para colar na sua ferramenta de vibe coding (Lovable, Bolt, v0, Replit, Cursor, Claude Code, Windsurf e afins).

Este repositório é a **versão sempre atualizada** dos prompts: as ferramentas mudam, os prompts acompanham. Se algo no livro impresso divergir daqui, **este repositório manda**.

---

## Por que isso existe

Ferramentas de IA escrevem código que **funciona** — não código **seguro**. Não é defeito de uma ferramenta específica: a IA é cobrada pelo que aparece na tela, e um banco de dados protegido e um desprotegido produzem exatamente a mesma demonstração.

O resultado aparece nos números: vulnerabilidades conhecidas em quase metade do código gerado por IA, e varreduras em milhares de apps publicados encontrando bancos abertos, chaves de API expostas e dados pessoais de usuários reais acessíveis a qualquer um.

Estes prompts fecham as portas conhecidas. Você não precisa virar programador — precisa saber **o que pedir** e **como conferir**.

---

## Como usar

1. **Primeira vez?** Comece pelo [Prompt 01 (reconhecimento)](prompts/01-reconhecimento-de-arquitetura.md) para saber como seu app é montado, e depois pelo [Prompt 02 (auditoria inicial)](prompts/02-auditoria-inicial-das-4-portas.md) para descobrir o que está aberto.
2. **Corrija na ordem de prioridade:** segredos → banco de dados → permissões → entradas.
3. **Confira cada correção** com os testes manuais do [`CHECKLISTS.md`](CHECKLISTS.md).
4. **Depois, virou rotina:** [Prompt 16](prompts/16-revisao-pre-deploy-so-o-que-mudou.md) antes de cada publicação, [Prompt 17](prompts/17-prompt-mestre-auditoria-completa-mensal.md) uma vez por mês.

### As duas regras que valem para todos

- **Confira com os próprios olhos.** A IA que criou o problema não é árbitro confiável da própria correção.
- **Uma porta por vez.** Prompt gigante mandando "corrigir tudo" é como apps quebram.

---

## Índice dos prompts

| # | Prompt | Referência no livro |
|---|---|---|
| 01 | [Reconhecimento de arquitetura](prompts/01-reconhecimento-de-arquitetura.md) | Apêndice A |
| 02 | [Auditoria inicial das 4 portas](prompts/02-auditoria-inicial-das-4-portas.md) | Capítulo 1 |
| 03 | [Migrar secrets para o cofre](prompts/03-migrar-secrets-para-o-cofre.md) | Capítulo 2 |
| 04 | [Ativar RLS em todas as tabelas](prompts/04-ativar-rls-em-todas-as-tabelas.md) | Capítulo 3 |
| 05 | [Teste do RLS com dois usuários](prompts/05-teste-do-rls-com-dois-usuarios.md) | Capítulo 3 |
| 06 | [Verificação de dono em todas as rotas (anti-IDOR)](prompts/06-verificacao-de-dono-em-todas-as-rotas-anti-idor.md) | Capítulo 4 |
| 07 | [Teste de autorização com dois usuários](prompts/07-teste-de-autorizacao-com-dois-usuarios.md) | Capítulo 4 |
| 08 | [Validação server-side de todas as entradas](prompts/08-validacao-server-side-de-todas-as-entradas.md) | Capítulo 5 |
| 09 | [Cabeçalhos de segurança e erros seguros](prompts/09-cabecalhos-de-seguranca-e-erros-seguros.md) | Capítulo 6 |
| 10 | [Rotas admin, rotas de obra e rate limiting](prompts/10-rotas-admin-rotas-de-obra-e-rate-limiting.md) | Capítulo 7 |
| 11 | [Inventário de dados pessoais (LGPD)](prompts/11-inventario-de-dados-pessoais-lgpd.md) | Capítulo 8 |
| 12 | [Direitos do titular: exportar e apagar](prompts/12-direitos-do-titular-exportar-e-apagar.md) | Capítulo 8 |
| 13 | [Rascunho de política de privacidade](prompts/13-rascunho-de-politica-de-privacidade.md) | Capítulo 8 |
| 14 | [Auditoria completa do fluxo de pagamento](prompts/14-auditoria-completa-do-fluxo-de-pagamento.md) | Capítulo 9 |
| 15 | [Segurança do recurso de IA embarcada](prompts/15-seguranca-do-recurso-de-ia-embarcada.md) | Capítulo 10 |
| 16 | [Revisão pré-deploy (só o que mudou)](prompts/16-revisao-pre-deploy-so-o-que-mudou.md) | Capítulo 11 |
| 17 | [PROMPT MESTRE: auditoria completa mensal](prompts/17-prompt-mestre-auditoria-completa-mensal.md) | Capítulo 11 |

---

## O modelo das 4 portas

Todo app tem quatro portas por onde o perigo entra:

| Porta | O que é | Prompts |
|---|---|---|
| **1 — Segredos** | As chaves que seu app usa para falar com outros serviços | 03 |
| **2 — Banco de dados** | Onde vivem os dados dos seus usuários | 04, 05 |
| **3 — Permissões** | Quem pode ver e fazer o quê | 06, 07, 10 |
| **4 — Entradas** | Tudo que vem de fora: o que o usuário digita, envia, anexa | 08 |

Depois das portas, o que atravessa todas elas: a **borda** (09), a **lei** (11, 12, 13), o **dinheiro** (14), a **IA dentro do app** (15) e a **rotina** (16, 17).

---

## Frases-hábito

Cole a frase certa em todo prompt do dia a dia que criar a coisa correspondente. É o que impede seu app de voltar a ficar exposto daqui a vinte prompts:

- **Tabela nova:** *"crie com RLS ativado e políticas de dono, seguindo o padrão do projeto."*
- **Integração nova:** *"a chave deve ficar em variável de ambiente no servidor e a chamada deve passar pelo backend, nunca pelo frontend."*
- **Rota nova com id:** *"adicione verificação de que o usuário logado é dono do recurso, usando o mecanismo central de permissão do projeto."*
- **Rota nova, qualquer:** *"esta rota é pública, de usuário logado ou admin? Aplique a verificação correspondente do mecanismo central."*
- **Formulário/endpoint novo:** *"com validação server-side seguindo o esquema de validação central do projeto."*
- **Recurso de IA novo:** *"a resposta do modelo não pode autorizar ações nem definir valores; o servidor decide, o modelo só sugere."*

---

## Base técnica

Os prompts são fundamentados em: **OWASP Top 10**, **OWASP Low-Code/No-Code Top 10**, **OWASP Top 10 for LLM Applications** e na **LGPD** (Lei nº 13.709/2018). O livro traduz esses padrões para linguagem de gente; aqui estão as instruções acionáveis.

## Ferramentas gratuitas de verificação

- [securityheaders.com](https://securityheaders.com) — nota A-F dos seus cabeçalhos de segurança
- [Mozilla Observatory](https://developer.mozilla.org/en-US/observatory) — análise mais ampla de segurança web
- O painel do seu próprio banco (Supabase Table Editor / Firebase Rules) — o selo "Unrestricted" é seu detector de fumaça
- **F12** no seu navegador — a habilidade de segurança mais útil que uma pessoa não-técnica pode ter

---

## Aviso

Conteúdo educativo. Não substitui revisão profissional de segurança nem consultoria jurídica. Para apps que tratam dados sensíveis, atuam em setores regulados ou atingiram escala relevante, procure profissionais habilitados.

## Contribuindo

Ferramenta mudou de comportamento? Prompt deixou de funcionar em alguma plataforma? Abra uma issue descrevendo: ferramenta, versão/data, prompt afetado e o que aconteceu. Correções que melhorem a taxa de acerto em qualquer plataforma são bem-vindas.

## Licença

Os prompts deste repositório podem ser usados livremente, inclusive comercialmente, em seus próprios projetos e nos de seus clientes. Redistribuição do conjunto como produto próprio não é permitida. O texto do livro é protegido por direitos autorais.

---

📘 **O livro:** *Vibe Coding Seguro — Proteja seu app criado com IA antes que alguém faça isso por você* · [LINK]
