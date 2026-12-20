# Changelog

Todas as mudanças relevantes deste projeto são registradas aqui.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e o projeto
adota [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [Não publicado]

## [0.2.0] - 2026-12-20

### Painel da bandeja redesenhado com barras em largura total

- O painel da bandeja adota cards arredondados em grafite neutro (um por provedor) e
  janelas em duas linhas: rótulo legível à esquerda, horário exato de renovação
  (`Renova às 15:20`, `Renova dom 14:00`) e percentual à direita, e barra fina em pílula
  ocupando toda a largura do card.
- Paleta simplificada para azul no uso normal e vermelho a partir de 90% (tanto nas barras
  quanto no ícone da bandeja), mantendo o texto acessível por extenso para leitores de tela.
- Coletor do Antigravity recebe folga maior no timeout (`--print-timeout 15s`, processo em
  18 s e `UsageManager` em 20 s) e piso de 55 s (`ANTIGRAVITY_REFRESH_MS`), evitando que o
  ciclo de 60 s do daemon perca a janela de repetição por milissegundos e mantenha o provedor
  em `cache · sem resposta` por dois minutos seguidos.

### Cotas do Antigravity pelo JSON do CLI

- A consulta passa a usar `agy --print /usage --output-format json`, que traz a fração
  restante exata (o texto arredondava, ex.: 99% em vez de 98,99%) e o tipo de janela
  (`5h`/`weekly`) num campo próprio. O TSV continua aceito como reserva.
- Grupo de cota novo deixa de derrubar a coleta inteira: até aqui qualquer combinação
  desconhecida de grupo e período fazia o painel ficar no cache, como aconteceu com o
  Gemini 4 Argon. Agora um grupo novo vira janela própria com rótulo curto tirado do nome,
  e períodos desconhecidos ou buckets desativados são ignorados. IDs e rótulos das
  janelas atuais (`Gem`, `C/G`, `Argon`) não mudam.
- Resposta parcial por prazo esgotado (`finished_reason: "print_timeout"`) vira timeout,
  e login por `GEMINI_API_KEY`, que não tem cota de assinatura, fica indisponível com
  mensagem própria em vez de "falha de rede". Validado com o `agy` 1.5.11.

### Diagnóstico da renovação do token do Claude

- A renovação automática falhava sem deixar rastro: o daemon descartava o resultado do
  `claude auth status`. Agora cada tentativa grava `event: "claude-renew"` no diagnóstico,
  com o código de saída, a duração, se o token ficou válido e um código do motivo tirado do
  log de depuração do CLI (`REFRESH_HTTP_400`, `REFRESH_LOCKED`, `REFRESH_NETWORK`,
  `NO_REFRESH`…). O log vai para `%TEMP%\tokenbar-renew\` e é apagado logo após a leitura.
- O arquivo de credenciais é relido mesmo quando o CLI termina com erro, para aproveitar
  uma renovação que tenha dado certo assim mesmo.

### Estimativa de custo e painel mais compacto

- O painel mostra, ao lado do Claude e do Codex, quanto o uso da assinatura custaria na API
  (`≈$12 hj · $186 7d`). A conta sai dos registros locais das sessões, só dos contadores de
  tokens, com a tabela de preços por modelo; cada resposta conta uma vez. `+` marca piso
  quando há modelo sem preço conhecido. Não é cobrança e fica separado da cota.
- Painel mais compacto: 300 px de largura em vez de 372, linhas mais baixas, título "Cotas"
  e renovação abreviada (`2d 1h` em vez de `renova em 2d 1h`). O texto para leitores de
  tela continua por extenso e passa a incluir a estimativa.

### Token do Claude renovado sem abrir o terminal

- O token de acesso do Claude Code dura 8 horas; depois de o PC ficar desligado à noite, a
  cota ficava em `cache · login` até alguém abrir o Claude Code. Agora, ao achar o token
  vencido, o daemon roda `claude auth status` (executável nativo, sem shell, saída
  descartada), que renova o token com o refresh token, e relê o arquivo. Quem grava as
  credenciais continua sendo o Claude Code. Uma tentativa a cada 15 minutos; se falhar, o
  painel orienta rodar `claude` no terminal ou `/login`.

### Login do Claude Code apagado

- Quando o Claude Code apaga o login local (o arquivo continua, mas com o token vazio), o
  painel dizia "sessão não encontrada". Agora mostra `cache · login encerrado`, com
  `failureCode: "LOGGED_OUT"`, e orienta rodar `claude` no terminal e usar `/login`,
  avisando que o login do app desktop não vale para o TokenBar.

### Login do Claude revogado por outro login

- Quando o app desktop do Claude (ou outro dispositivo) renova a sessão, o token em
  `~/.claude/.credentials.json` é revogado antes de vencer e a API responde `401` com
  "token has been revoked". O painel dizia "a sessão expirou, use /login"; agora mostra
  `cache · login revogado`, com `failureCode: "TOKEN_REVOKED"`, e orienta abrir o Claude
  Code no terminal para renovar o arquivo. O texto remoto só é comparado, nunca gravado.

### Cota do Claude com antivírus inspecionando HTTPS

- A cota do Claude parava de atualizar quando um antivírus (Kaspersky) ou proxy reassinava
  a conexão com `api.anthropic.com`: o Node não reconhece a raiz, que só existe na loja de
  certificados do Windows, e a falha aparecia apenas como "rede". Agora, quando o emissor
  não é reconhecido, a consulta é repetida uma vez aceitando também as raízes do Windows;
  o snapshot e o diagnóstico marcam `tlsTrust: "system"`. Se nem o Windows reconhecer o
  emissor, a falha é `tls`.
- O painel mostra o motivo ao lado de `cache` (`login`, `certificado`, `rede`,
  `HTTP 503`, `limite de consultas`, `sem resposta`, `resposta inesperada`), também no
  texto para leitores de tela.
- Snapshot e `diagnostics.jsonl` ganham `failureCode`, o código técnico da falha
  (`HTTP_503`, `ECONNRESET`, `TOKEN_EXPIRED`…), restrito a maiúsculas, dígitos e sublinhado.
- Token local vencido passa a orientar "abra o Claude Code para renová-la", em vez de pedir
  `/login` direto.

### Inicialização por tarefa agendada

- "Iniciar com o Windows" passa a registrar a tarefa agendada `TokenBar`, disparada no logon
  do usuário, sem elevação e sem o limite padrão de 72 h. O atalho `TokenBar.lnk` na pasta
  de Inicialização (PowerShell oculto via `conhost --headless`) era posto em quarentena pelo
  Kaspersky como `HEUR:Trojan.WinLNK.Agent.gen`; a bandeja apaga esse atalho na abertura e
  registra a tarefa no lugar. Tarefas que apontam para um host inexistente ou para outro
  `tokenbar.ps1` são refeitas.

### Somente bandeja do Windows

- Remove a extensão do VS Code: barra de status, painel webview, comandos
  `tokenbar.openDashboard`/`tokenbar.refresh`, a configuração `tokenbar.refreshInterval`,
  o gerador de capturas `dist/preview.js` e o empacotamento `.vsix` (`@vscode/vsce` e
  `@types/vscode` saem das dependências). O TokenBar passa a ser só o daemon e a bandeja.
- O intervalo de coleta continua configurável por `tray\tokenbar.ps1 -IntervalSeconds`.
- O CI roda apenas no Windows, sem o passo de empacotamento.

### Achados da auditoria de 21/10/2026

- O coletor Codex valida o envelope do app-server: uma linha JSON que não é objeto não
  derruba mais o daemon, `result` malformado vira falha controlada, cada linha tem teto de
  256 KiB e a mensagem de erro do provedor é reduzida a uma linha curta.
- CI em Node 24 LTS via `.node-version`, no lugar do Node 20 fora de suporte.

### Achados da auditoria de 06/11/2026

- Ao fim de cada coleta, o coletor Codex encerra no Windows a árvore de processos que ele
  mesmo iniciou: um wrapper `.cmd`/`.bat` ou o fallback JS não deixa mais o app-server
  descendente vivo após timeout ou cancelamento.
- "Iniciar com o Windows" resolve um host PowerShell existente (Windows PowerShell do
  sistema ou o `pwsh.exe` em uso) antes de criar o atalho e só marca a opção se ele foi
  gravado; atalhos que apontam para um `powershell.exe` inexistente são refeitos.
- O painel da bandeja expõe seu conteúdo em texto para leitores de tela: o nome da janela
  (UI Automation) lista cada janela de cota com percentual usado e renovação, por provedor.

### Bandeja sem padrão de script malicioso

- Remove `tokenbar.vbs`: a inicialização com o Windows deixa de passar por
  `wscript` + `powershell -ExecutionPolicy Bypass`, cadeia marcada por antivírus.
  O atalho chama direto `powershell.exe -ExecutionPolicy RemoteSigned -WindowStyle Hidden`,
  e atalhos antigos são reescritos na próxima abertura da bandeja.
- O relançamento do daemon deixa de ocorrer a cada 3 s: no máximo uma tentativa por
  minuto, com desistência após 5 falhas seguidas. "Atualizar agora" zera a contagem.

### Bandeja sem janela de terminal

- O atalho "Iniciar com o Windows" passa a chamar `conhost.exe --headless powershell.exe ...`.
  Com o Windows Terminal como terminal padrão, `powershell.exe -WindowStyle Hidden`
  deixava uma janela dele aberta, e fechá-la matava a bandeja. Atalhos anteriores são
  reescritos na próxima abertura da bandeja.

### Log da bandeja

- A bandeja grava `%LOCALAPPDATA%\tokenbar\tray.log` (rotacionado em 200 KB): início e
  fim da bandeja, início e saída do daemon (com código) e exceções da interface ou do ciclo
  de atualização. Um "iniciada" sem "encerrada normalmente" indica que o processo foi
  morto por fora.

### Coleta silenciosa do Antigravity

- Desativa o auto-updater do `agy` somente nos processos de consulta do TokenBar,
  evitando os processos internos que abriam flashes do Windows Terminal.
- Mantém o comando público `/usage`, a autenticação do CLI e as atualizações do
  Antigravity executado fora do TokenBar.

### Coleta silenciosa do Codex no Windows

- Executa diretamente o binário nativo das instalações npm reconhecidas, com janela
  oculta e encerramento direto no timeout, incluindo pacotes ligados e layouts antigos.
- Preserva atalhos personalizados por inteiro, sem descartar argumentos, ambiente ou
  diretório de trabalho. Adiciona testes de resolução e execução, sem mudar os painéis.

### Codex Spark

- Inclui as cotas próprias do Codex Spark, antes ignoradas quando a resposta também
  continha o limite principal do Codex.
- Mostra `Spark 5h` e `Spark 7d` na seção Codex da bandeja, mantendo a largura compacta,
  sem somar cotas nem duplicar a consulta ao CLI.
- Preserva respostas legadas e contas sem Spark; adiciona testes de seleção, deduplicação,
  validação, recuperação, persistência e apresentação, além das novas capturas dos painéis.

### Antigravity

- Adiciona cotas pelo comando `/usage` do CLI oficial `agy`, sem ler credenciais do Google.
- Separa Gemini e Claude/GPT em janelas de 5 horas e semanal; converte percentual restante
  para usado e mantém quatro linhas curtas na bandeja, sem aumentar sua largura.
- Adapta o dashboard aos três provedores e resume o tooltip quando necessário para que
  nenhum provedor fique oculto pelo limite de texto do Windows.
- Aplica prazo de consulta, limite de saída, mensagens sanitizadas, cache persistente,
  piso de 60 segundos e espera de 5 minutos após limitação de consultas. Adiciona testes
  de parser, falhas, cancelamento, cache, reinício e apresentação.

### Bandeja compacta

- Restaura as dimensões anteriores do painel da bandeja e remove linhas de coleta,
  tentativas, avisos de sessão, asteriscos e o ícone de exclamação.
- Mantém os coletores e identifica dados antigos discretamente com `cache` e cor cinza.

### Confiabilidade das cotas

- Corrige os cinco achados de 05/09: avisos ocultos pelo cache, resposta HTTP pendurada,
  atualização manual ignorando 429, percentual inválido convertido em zero e contagem
  de tempo arredondada.
- Mostra última coleta e próxima tentativa por provedor. Janelas vencidas não preenchem
  barras nem determinam o maior uso; falhas permanecem visíveis junto dos valores anteriores.
- Persiste o intervalo e a espera de 429, inclusive sem uma primeira coleta válida.
- Cancela HTTP após um prazo total de 10 s e coletores após 15 s, publicando cada provedor
  independentemente. Preserva os últimos valores válidos em falhas.
- Adiciona diagnóstico local com rotação e sem credenciais, testes de regressão com
  HTTP em loopback e testes da bandeja no CI Windows.

### Adicionado

- Documentação do projeto: `README.md` expandido, `docs/arquitetura.md`, `SECURITY.md`,
  `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` e este changelog.
- `.gitignore` e workflow de CI no GitHub Actions (compilação e testes em push e PR).
- Metadados de repositório no `package.json` (`license`, `repository`, `bugs`, `homepage`).
- Capturas do painel da bandeja e do painel da extensão no `README.md`, ambas geradas pelo
  próprio projeto — a primeira pelo `-PreviewPath` do tray, a segunda pelo novo
  `dist/preview.js`.
- `npm run compile-preview` e `src/preview/dashboard.ts`: escrevem o HTML do painel em disco
  para virar captura, a partir do snapshot do daemon ou de um JSON de exemplo.

### Alterado

- **A extensão passa a mostrar o percentual _usado_, não o restante** — o mesmo número da
  bandeja e do `/usage` do Claude Code. Vale para a barra de status, o tooltip e o painel;
  a barra de progresso agora enche conforme a cota é consumida, em vez de esvaziar. As
  faixas de cor da extensão foram alinhadas às da bandeja: verde abaixo de 70%, âmbar a
  partir de 70%, vermelho a partir de 90%.
- O HTML do painel saiu de `src/webview/dashboard.ts` para `src/webview/render.ts`, agora
  livre de `import vscode` — é o que permite renderizá-lo fora do editor. O `dashboard.ts`
  segue responsável pelo `WebviewPanel` e pelas mensagens. Sem mudança de comportamento.

### Corrigido

- **O backoff de 429 e o piso de 5 minutos do coletor Claude passam a valer sem cache.** As
  duas guardas dependiam de haver um snapshot guardado, então uma instalação que ainda não
  tinha coletado com sucesso — ou que tomasse 429 antes da primeira coleta — consultava o
  endpoint a cada refresh (15–60 s), justamente quando o serviço pediu para esperar. A
  decisão de cadência virou a função pura `claudeThrottleReason()`, que não recebe o cache
  e por isso não tem como voltar a acoplar as duas coisas. Coberta por teste.
- **O daemon não morre mais quando a bandeja está lendo o `snapshot.json`.** No Windows,
  renomear por cima de um arquivo aberto para leitura falha com `EPERM`. A exceção subia
  pelo listener do `UsageManager`, rejeitava o refresh e, sem ninguém para capturá-la,
  encerrava o processo — levando junto o `backoffUntil`, que só existe em memória. A
  publicação agora repete a cada 500 ms até passar, e o daemon tem rede de segurança para
  rejeições não tratadas.
- A extensão captura falhas de coleta na ativação e no agendamento, em vez de deixar a
  ativação abortar ou uma promise rejeitada solta no extension host.
- O coletor Codex procura o CLI também no PATH, não só em `%APPDATA%\npm\codex.cmd`. Quem
  usa nvm-windows, Volta, pnpm ou um `npm prefix` próprio via "Codex CLI não foi
  encontrado" mesmo com o `codex` instalado e funcionando.
- A barra de status ignora provedores `ok` sem nenhuma janela, em vez de contar com a
  garantia implícita de que isso nunca acontece.

### Alterado

- `src/version.ts` centraliza a versão anunciada aos provedores (`User-Agent` do Claude e
  `clientInfo` do Codex), que estava congelada em `0.1.0` desde a primeira release. Um
  teste falha se ela divergir do `package.json`.
- `activationEvents` perdeu as entradas `onCommand:`, redundantes desde o VS Code 1.74.
- `@types/vscode` fixado em `1.75.0`, igual ao mínimo declarado em `engines.vscode`, para o
  typecheck não aceitar API que não existe na versão suportada.
- `dist/daemon.js` saiu do `.vsix` — a bandeja roda a partir do repositório, não da
  extensão instalada.
- esbuild 0.17 → 0.28 e TypeScript 4.9 → 7.0 (dependências de desenvolvimento), zerando os
  avisos do `npm audit`. O TypeScript 7 não inclui mais os pacotes `@types` automaticamente,
  então o `tsconfig.json` passou a declarar `"types": ["node"]`.
- `@types/node` segue em 18 e `@types/vscode` em 1.75.0 de propósito: os tipos ficam na
  versão mais antiga que o projeto suporta, para o typecheck não aceitar API inexistente em
  produção. O `npm outdated` vai reclamar dos dois; está documentado no `CONTRIBUTING.md`.

### Segurança

- O painel agora declara `Content-Security-Policy` com nonce por renderização e restringe
  `localResourceRoots` ao diretório da extensão. O handler inline do botão "Atualizar agora"
  virou `addEventListener`, exigido pela CSP. Sem mudança de comportamento visível.

## [0.1.1]

### Adicionado

- Indicador na bandeja do Windows (`tray/tokenbar.ps1`), para acompanhar as cotas fora do
  VS Code — Zed, Antigravity ou qualquer outro editor.
- Daemon (`src/daemon.ts`) que mantém o coletor vivo e publica
  `%LOCALAPPDATA%\tokenbar\snapshot.json` de forma atômica.
- Canal de comando `refresh.flag`: o menu "Atualizar agora" da bandeja pede uma coleta ao
  daemon sem abrir porta de rede.
- Opção "Iniciar com o Windows" e renderização do painel em PNG via `-PreviewPath`.

## [0.1.0]

### Adicionado

- Extensão do VS Code com indicador na barra de status mostrando a janela mais crítica.
- Painel (`TokenBar: Open Dashboard`) com uma barra por janela de cota, estado do provedor
  e horário de renovação.
- Coletor Claude: lê a sessão OAuth do Claude Code e reporta a janela de 5 horas, a semanal
  e os limites semanais separados por modelo. Inclui cache de 5 minutos, backoff de 429 e
  tradução de erros para mensagens acionáveis.
- Coletor Codex: consulta `account/rateLimits/read` via `codex app-server --stdio`,
  identificando as janelas pela duração retornada.
- Configuração `tokenbar.refreshInterval` (15–3600 s, padrão 60).
- Persistência do último snapshot no `globalState`, para o indicador já abrir com número.

[Não publicado]: https://github.com/n3tf4c3/tokenbar/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/n3tf4c3/tokenbar/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/n3tf4c3/tokenbar/releases/tag/v0.1.1
[0.1.0]: https://github.com/n3tf4c3/tokenbar/releases/tag/v0.1.0
