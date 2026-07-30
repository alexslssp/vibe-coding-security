# Glossário sem jargão

Cada termo em uma frase + a analogia usada no livro. Para quando a IA (ou alguém) usar uma palavra estranha. Em ordem alfabética.

**ANPD** — Autoridade Nacional de Proteção de Dados: o órgão do governo brasileiro que fiscaliza a LGPD e recebe comunicações de incidentes. *O "Procon" dos dados pessoais.*

**anon key (Supabase)** — A chave pública do Supabase, feita para ficar no frontend; só é segura se o RLS estiver ligado. *O crachá de visitante: pode circular, desde que as salas tenham fechadura.*

**API (chave de API)** — O canal por onde programas conversam entre si; a chave é a credencial que identifica (e cobra) quem chama. *A chave de API é um cartão de crédito corporativo: quem tem, gasta em seu nome.*

**Autenticação** — Provar quem você é (login, senha, biometria). *A catraca do prédio: confirma o crachá.*

**Autorização** — Definir o que cada pessoa autenticada pode ver e fazer. *As fechaduras internas: crachá que abre a catraca não abre o cofre da diretoria.*

**Backend / Servidor** — A parte do app que roda nos computadores da hospedagem, invisível ao usuário; o único lugar capaz de guardar segredos e tomar decisões confiáveis. *O cofre e o escritório dos fundos.*

**Base legal (LGPD)** — A justificativa que a lei exige para tratar um dado pessoal (ex.: consentimento, execução de contrato). *O "motivo válido" carimbado para cada dado que você coleta.*

**Consentimento (LGPD)** — Autorização livre, informada e ativa do titular para um uso específico dos dados; pode ser retirada. *Um "sim" de verdade — caixa pré-marcada não vale.*

**Controlador (LGPD)** — Quem decide o que fazer com os dados pessoais: você, dono do app. *O responsável legal — mesmo sem CNPJ.*

**CSP (Content Security Policy)** — Cabeçalho que diz ao navegador de onde o app pode carregar código e conteúdo; barra scripts injetados. *A lista de convidados da festa: quem não está nela não entra, nem disfarçado.*

**Dado pessoal / dado sensível** — Qualquer informação que identifique uma pessoa (nome, email, CPF...); sensível é a categoria superprotegida (saúde, biometria, religião, etc.). *Tudo que aponta para alguém; sensível é o que pode machucar se vazar.*

**Deploy / Publicar** — Colocar (uma versão d)o app no ar, acessível pela internet. *Abrir a loja para a rua.*

**F12 / DevTools** — O painel do navegador que mostra o código e o tráfego de qualquer site — disponível para qualquer visitante. *A janela pela qual todo mundo pode olhar a vitrine por dentro.*

**Frontend** — A parte do app que roda no navegador/celular do usuário: telas, botões — e todo o código que as desenha, 100% público. *A vitrine: tudo à vista, inclusive os bastidores dela.*

**Hardcoded** — Valor (às vezes um segredo) escrito diretamente no código, em vez de configurado fora dele. *O segredo anotado na parede em vez de guardado no cofre.*

**HSTS** — Cabeçalho que obriga o navegador a só falar com seu app por conexão segura (HTTPS). *"Nesta casa, só se entra pela porta blindada."*

**HTTPS** — A versão criptografada da comunicação web; o cadeado na barra de endereços. *O envelope lacrado, em vez do cartão-postal que todo mundo no caminho lê.*

**Idempotência** — Propriedade de uma operação que, executada várias vezes, produz efeito de uma só. *O mesmo aviso de pagamento chegando três vezes libera o produto uma vez.*

**IDOR** — Falha em que trocar um identificador (o número na URL) dá acesso ao recurso de outra pessoa, porque ninguém confere o dono. *Trocar o 47 pelo 48 e ver o pedido do vizinho.*

**Injection (injeção)** — Família de ataques em que um comando é contrabandeado dentro do que deveria ser só dado (SQL injection, no banco). *O formulário do cartório com uma ordem escondida no campo do nome.*

**LGPD** — Lei Geral de Proteção de Dados: a lei brasileira que rege o tratamento de dados pessoais — aplicável ao seu app desde o primeiro email coletado. *As regras do jogo para qualquer dado de gente.*

**LLM** — Modelo de linguagem, a IA que entende e gera texto (a que constrói seu app e a que pode morar dentro dele). *O funcionário genial, poliglota e ingênuo.*

**Logs** — Os registros automáticos do que acontece no app; ficam no servidor. *O diário de bordo — que não pode virar um segundo banco de dados desprotegido.*

**Middleware** — Código que roda "no meio" de toda requisição do servidor, ideal para aplicar regras (permissão, limites, cabeçalhos) de uma vez. *O segurança postado no corredor por onde todo mundo passa.*

**Minimização (LGPD)** — Princípio de coletar apenas os dados necessários à finalidade. *Dado que você não tem é dado que não vaza.*

**Operador (LGPD)** — Quem trata dados por ordem do controlador: Supabase, Vercel, OpenAI, Asaas... *Os fornecedores que executam — escolhidos (e respondidos) por você.*

**Parametrização** — Técnica que envia o dado do usuário ao banco num "envelope" separado do comando, impedindo que vire instrução. *A transcrição entre aspas à prova de truque.*

**PCI-DSS** — O rígido padrão internacional de segurança para quem lida com dados de cartão. *Problema do provedor de pagamento — desde que o cartão nunca toque no seu app.*

**PII** — Sigla em inglês para informações que identificam uma pessoa; na prática, o mesmo campo semântico de "dado pessoal". *O que aponta para alguém, na sigla que aparece em ferramenta gringa.*

**Prompt** — A instrução em linguagem natural que você dá à IA. *O pedido — e, neste livro, a ferramenta de trabalho.*

**Prompt injection** — Ataque em que o usuário embute instruções na conversa para fazer a IA do app desobedecer suas regras. *Convencer o funcionário ingênuo — o carro vendido por um dólar.*

**Rate limiting** — Limitar quantas vezes alguém pode fazer algo num período (tentar senha, chamar a IA). *O porteiro que estranha a vigésima chave testada no mesmo cadeado.*

**RLS (Row Level Security)** — Regras no próprio banco que fazem cada linha ter dono e negam acesso a quem não é. *O bibliotecário desconfiado dentro do arquivo de fichas: "essa ficha é sua?"*

**Rota / Endpoint** — Um endereço do seu app que responde a pedidos — uma página ou uma porta de API, com ou sem tela. *Cada porta do prédio, inclusive as sem placa.*

**Sanitização / Escape** — Tratar o texto vindo do usuário para que seja exibido como texto, nunca executado como código. *Mostrar o bilhete na moldura, sem obedecer ao que ele manda.*

**Security Rules (Firebase)** — O equivalente do RLS no ecossistema Firebase: regras de acesso escritas no banco. *O mesmo bibliotecário, falando outro idioma.*

**Seed / rotas de obra** — Rotas e ferramentas criadas durante a construção (dados de teste, debug) que não deveriam existir em produção. *Os andaimes — escada para invasor se ficarem na fachada.*

**service_role (Supabase)** — A chave suprema do Supabase, que ignora o RLS por completo; só pode existir no servidor. *A chave-mestra que dispensa o bibliotecário — jamais na vitrine.*

**System prompt** — As instruções permanentes que definem o comportamento da IA do seu app. *O manual do funcionário — que ele pode recitar de volta, então nada de segredos ali.*

**Titular (LGPD)** — A pessoa dona dos dados: seu usuário. *Quem a lei protege.*

**Token** — Um código que representa algo (uma sessão, um cliente, um cartão) sem ser a coisa em si. *O crachá de referência: aponta para o cofre sem carregar o conteúdo.*

**Variável de ambiente (.env)** — O lugar certo para guardar segredos: configurado no painel/servidor, fora do código e do navegador. *A gaveta do cofre com o nome da chave na etiqueta.*

**Webhook** — Aviso automático que um serviço envia para uma rota do seu app quando algo acontece (ex.: pagamento confirmado). *O motoboy do banco — só confiável com o lacre (assinatura) conferido.*

**XSS** — Ataque em que código malicioso salvo por um usuário executa no navegador dos outros. *O comentário que vira código na tela alheia — seu app como entregador do golpe.*


---

← [Índice de prompts](README.md)
