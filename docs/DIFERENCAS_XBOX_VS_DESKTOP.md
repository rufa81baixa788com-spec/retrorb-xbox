# Arquitetura & Diferenças: Xbox (UWP) vs. Desktop

```text
================================================================================
RETRORB v0.1.3 — EDICAO XBOX SERIES S (UWP x64 / DEV MODE)
DIFERENCAS EM RELACAO A VERSAO DE DESKTOP (ELECTRON)
Data do registro: 16/12/2026
Pacote salvo: releases/RetrorbXbox-0.1.3-xbox-2026-12-16/RetrorbXbox_x64.msix
================================================================================

1. VISAO GERAL DA ARQUITETURA
--------------------------------------------------------------------------------
Versao Desktop:
- Empacotada em Electron (Chromium + Node.js) chamando um executavel Go separado
  (api) e executando o RetroArch como processo externo (.exe).

Versao Xbox Series S (UWP x64):
- Aplicativo UWP nativo em C++/WinRT (xbox-uwp/RetrorbXbox), compilado com
  Visual Studio 2022 Toolset v143 (/APPCONTAINER, /MT, C++20, WinUI 2.8).
- A interface React (dist/) e embutida em Assets/www e exibida via WebView2
  nativo (Microsoft.UI.Xaml.Controls.WebView2) com ponte bidirecional
  window.chrome.webview.postMessage / addEventListener('message').
- O backend Go e compilado com build tag `-tags xbox` como DLL CGO embarcada
  (Assets/bin/retrorb.dll) carregada em memoria pelo GoBridge.cpp, rodando
  servidor HTTP local loopback sem precisar abrir processos externos (que o
  sandbox UWP do Xbox bloqueia).
- Os jogos NAO abrem retroarch.exe externo: sao executados in-process por um
  host Libretro nativo em C++ (LibretroHost.cpp) com Direct3D 11 + XAudio2 +
  Windows::Gaming::Input.

Nota: A versao Desktop (Electron) e as interfaces em api/internal/ports/ foram
preservadas intactas; todas as adaptacoes de Xbox sao isoladas via build tag
`xbox` no Go, `desktopApi.isXbox` no React e projeto separado `xbox-uwp/`.


2. HOST NATIVO LIBRETRO PARA XBOX (LibretroHost.h / LibretroHost.cpp)
--------------------------------------------------------------------------------
Diferente do desktop (que delega a emulacao ao executavel RetroArch), no Xbox
foi construido um host Libretro completo adaptado as restricoes do UWP/AppContainer:

2.1. Video D3D11 Hardware & Software + Viewport configuravel
- SwapChainPanel UWP fullscreen ligado a ID3D11Device / IDXGISwapChain1.
- Implementa a interface ABI `retro_hw_render_interface_d3d11` (v1) permitindo
  cores 3D acelerados por hardware no Xbox: ParaLLEl PS2 (PCSX2), Flycast
  (Dreamcast), Dolphin (Wii/GameCube), PPSSPP, SwanStation, etc.
- Corrige orientacao vertical (bottom_left_origin) de cores como Dolphin e
  suporte a renderizacao software (0RGB1555, RGB565, XRGB8888).
- Suporta ajuste de proporcao de video em tempo real (`auto`, `stretch`, `4:3`,
  `16:9`) e margem de TV (Safe Zone / Overscan) aplicada ao D3D11_VIEWPORT.
- Diagnostico de video integrado (FPS real, FPS HW, tempos de run/vid/pres,
  GPU, swapchain e telemetria de memoria).

2.2. Memoria Virtual / JIT no UWP (IAT Shim & Near-VA Loader)
- No Xbox Dev Mode (modo Game, 5 GB RAM disponiveis), APIs Win32 classicas de
  alocacao executavel/mapeada (VirtualAlloc, CreateFileMapping, MapViewOfFile)
  falham ou ficam fora do alcance de +/-2 GB exigido por recompiladores JIT x64.
- Foi implementado um loader near-VA e um IAT shim universal aplicado a TODOS
  os cores Libretro carregados (PCSX2/ParaLLEl PS2, Flycast, Dolphin, PPSSPP,
  etc.), redirecionando alocacoes para as APIs UWP permitidas (*FromApp:
  VirtualAllocFromApp, VirtualProtectFromApp, CreateFileMappingFromApp,
  MapViewOfFileFromApp) com fallback seguro e protecao de pagina para JIT RWX.
- No Dolphin (Wii/GC): desativa fastmem aliased de 4 GB (incompativel com o
  mapeamento do sandbox UWP) e habilita o fallback nativo de tabela de blocos,
  alem de ajustes de estabilidade/performance (Dual Core, GPU Texture Decoding,
  Immediate XFB, Defer EFB Copies, Fast Disc Speed, EFB Access desativado,
  clock configuravel e filtro de spam de logs).
- No Flycast (Dreamcast): corrigido JIT/DSP x64 e aceleracao de framerate
  (pacing de frames sincronizado a 60 Hz).
- No ParaLLEl PS2 / PCSX2: resolvida alocacao dos mapas de 320 MB main e
  305 MB code dentro do alcance do recompilador e corrigido controle DualShock 2.

2.3. Audio XAudio2 + Pacing
- Saida de audio nativa via XAudio2 com coalescencia de micro-pacotes de audio
  (evita chiado/estouro em PCSX2 e Dolphin), ganho equilibrado (sem estourar
  no fone) e limpeza de buffer em pausa/fechamento.

2.4. Save States (4 Slots), SRAM e Encerramento Limpo
- SRAM e Memory Cards sao carregados ao iniciar e gravados (flush) ao pausar
  e ao sair do jogo (`StopSession(sid, false)`).
- Save States com 4 slots visuais (Slots 0, 1, 2 e 3) acessiveis pelo Menu de
  Pausa, mostrando tamanho e data/hora de cada slot salvo (ou "Vazio") e
  desabilitando slots vazios no modo "Carregar Estado".
- Corrigido travamento ao abrir um segundo jogo apos fechar outro (ex.: fechar
  Mario Galaxy e abrir outro titulo) garantindo teardown completo da thread do
  core, audio, contexto D3D11 e locks antes do proximo lancamento.

2.5. Tratamento de Crashes e Isolamento do Botao Home (Guia Xbox)
- Handlers de excecao/crash (SEH + trace de estagios `stage=...`) gravam log
  detalhado e exibem overlay nativo de relatorio de erro sem derrubar o app
  silenciosamente.
- Monitoramento de `Window::Current().Activated`: ao abrir o Guia do Xbox
  (botao Home), o host pausa a leitura dos controles (`SetWindowActive(false)`)
  e trava a entrada no WebView2 (`__RETRORB_INPUT_LOCKED__ = true`), impedindo
  que comandos no menu do Xbox mexam no Retrorb ou no jogo em segundo plano.


3. ARMAZENAMENTO E GERENCIADOR DE ARQUIVOS NATIVO (MainPage.cpp)
--------------------------------------------------------------------------------
- No Desktop, o app usa pastas do sistema operacional e o Windows Explorer.
- No Xbox, o manifesto (Package.appxmanifest) declara `removableStorage`,
  `broadFileSystemAccess` e associacoes de arquivos (.zip, .7z, .rar, .exe,
  .dll, .xml, .json, .bin, .iso, .chd).
- Suporte a 2 destinos configuraveis no First Run Setup e em Configuracoes:
  1) SSD Interno (`ApplicationData::Current().LocalFolder()`) com espaco livre.
  2) Pendrive / HD USB Externo (`KnownFolders::RemovableDevices()`), criando
     obrigatoriamente `<Letra>:\Retrorb` (ex.: `E:\Retrorb`) antes de baixar ou
     extrair qualquer jogo.
- Gerenciador de Arquivos nativo UWP (`m_filePickerOverlay` em modo gerencia):
  - Substitui o Windows Explorer (inexistente no Xbox) ao clicar em "Abrir
    local do arquivo" (nos 3 pontinhos da Biblioteca ou em Configuracoes).
  - Permite navegar em pastas do Pendrive USB / SSD, selecionar BIOS/arquivos
    (`pickFile`), **Renomear** (inline via TextBox) e **Apagar** (com
    confirmacao) arquivos, saves e pastas usando caminhos estendidos `\\?\`.


4. FIRST RUN SETUP E IDIOMA UNIFICADO (LocalizationManager.h / MainPage.cpp)
--------------------------------------------------------------------------------
- Na primeira abertura no Xbox, o fluxo nativo segue exatamente a ordem:
  1) **Seletor Nativo de Idioma** em grade 2x2 (Portugues BR, English, Espanol,
     Deutsch), dimensionado para caber inteiro em 960x540 DIPs sem cortar cards.
  2) **Seletor Nativo de Disco de Instalacao** (SSD Interno vs Pendrive USB).
- `LocalizationManager` em C++ persiste o idioma em `LocalSettings` e aplica
  `ApplicationLanguages::PrimaryLanguageOverride` em 100% da camada nativa:
  telas de First Run, tela de boot ("Iniciando Retrorb / Starting Retrorb"),
  avisos NTFS, Menu de Pausa, Seletor de Slots, mensagens de Save/Load State
  do `LibretroHost`, Gerenciador de Arquivos e overlay de erro.
- Sincronizacao automatica com a camada WebView2 via injecao inicial
  (`window.__RETRORB_LANG__`) e mensagens bidirecionais (`languageChanged` /
  `setLanguage`), traduzindo todas as abas e configuracoes nos 4 idiomas.
- Primeiro setup do React (`ResourceSetup.tsx`) aplica atributo `inert` no
  corpo do app ao fundo (`[data-app-shell-body]`), evitando que o controle
  clique nos elementos de baixo enquanto o usuario marca os termos.


5. INTERFACE 10-FOOT TV / XBOX E CONFIGURACOES DE VIDEO
--------------------------------------------------------------------------------
5.1. Remocao de elementos exclusivos de Desktop (AppShell.tsx / ExplorePage.tsx)
- Removida barra de titulo de janela (minimizar/maximizar/fechar), setas de
  historico do navegador (<- ->), atalhos `Ctrl+K` (em Header e ExplorePage) e
  botao "Recolher menu" (Collapse menu).
- Exibido selo visual do botao `Y` na barra de busca e `LB / RB` no topo da
  barra lateral, com destaque claro do item ativo e dica de botoes na barra
  inferior (`A Selecionar`, `B Voltar`, `Y Buscar`, `View Trocar painel`,
  `LB/RB Abas`).
- Link do Discord mantido na barra lateral e tambem acessivel via `LB/RB` sem
  abrir o Edge automaticamente ao passar por cima (so abre ao apertar `A`; `B`
  devolve o foco para a pagina).

5.2. Nova aba Configuracoes -> Video (SettingsPage.tsx / ScreenCalibrationModal.tsx)
- **Area da tela na TV (Margem / Safe Zone)**:
  - Padrao `0 px` (Tela cheia 100% de ponta a ponta, sem moldura/borda externa).
  - Presets rapidos: Tela cheia (100% / 0 px), Compacto (12 px), Padrao TV
    (24 px), Overscan (36 px) + ajuste fino Reduzir/Expandir (0 a 48 px).
  - **Calibrador visual na tela**: overlay fullscreen com 4 guias laranja nos
    cantos que redimensiona o app em tempo real ate encostar exatamente nas
    bordas fisicas da TV.
- **Escala da interface (UI Scale)**: 85%, 90%, 95%, 100%, 110% e 120%
  aplicados via zoom CSS (`--retro-web-zoom`) mantendo altura 100% exata.
- **Proporcao de video dos jogos**: Original (Core), Preencher tela (Tela
  cheia / Esticar), 4:3 Classico e 16:9 Widescreen — sincronizado com o
  `LibretroHost` em C++ e salvo em `LocalSettings`.
- `App.cpp` configura `ApplicationViewBoundsMode::UseCoreWindow` para eliminar
  o letterboxing forcado pelo sistema do Xbox.

5.3. Performance e Estabilidade no WebView2 do Xbox
- `ConsolesPage.tsx`: renderizacao em lotes de 24 cards no Xbox com
  `thumbWidth={200}` e `useDeferredValue`, evitando congelamento do WebView2.
- `useImageBundle.ts`: agrupa atualizacoes de estado de miniaturas por
  `requestAnimationFrame` para eliminar travamentos durante rolagem/pesquisa.
- `styles.css`: `content-visibility: visible` no Xbox (evita bug de layout do
  Chromium no WebView2), animacoes/blur pesados simplificados e destaque de
  foco 10-foot (`[data-console-focused]`).
- `ConsoleShowcase.tsx`: desativado loop infinito por transform/snap-mandatory
  no Xbox em favor de scroll horizontal nativo previsivel com D-Pad/analogico.
- `HomePage.tsx`: secao "Adicionados recentemente" exibe ate 10 jogos (2 linhas
  de 5) navegaveis vertical e horizontalmente.

5.4. Downloads e Antivirus Pos-Download (antivirus_xbox.go / DownloadsPage.tsx)
- Arquivos grandes (> 500 MB, como ISOs/ZIPs de PS2/Wii no pendrive) pulam
  automaticamente o scan local pesado no Xbox para nao travar em "Scanning
  locally for integrity and viruses".
- Botao **"Pular verificacao"** navegavel por controle disponivel durante scans.
- Cards de download limpos: exibem destino amigavel sem hashes longos (ex.:
  `Salvo em: USB (E:) > Nintendo Wii` com `text-overflow: ellipsis`) e acoes
  diretas apos concluir (`A Jogar` e `X Mods & Configs`).


6. PRINCIPAIS ARQUIVOS CRIADOS / MODIFICADOS PARA O XBOX
--------------------------------------------------------------------------------
Camada Nativa UWP (C++/WinRT):
- xbox-uwp/RetrorbXbox/App.cpp, App.h
- xbox-uwp/RetrorbXbox/MainPage.cpp, MainPage.h, MainPage.xaml
- xbox-uwp/RetrorbXbox/LibretroHost.cpp, LibretroHost.h, libretro.h
- xbox-uwp/RetrorbXbox/GoBridge.cpp, GoBridge.h
- xbox-uwp/RetrorbXbox/LocalizationManager.h
- xbox-uwp/RetrorbXbox/Package.appxmanifest, RetrorbXbox.vcxproj, package-msix.ps1

Camada Backend Go (tags xbox):
- api/cmd/xboxdll/
- api/internal/application/antivirus_xbox.go, antivirus_default.go
- api/internal/application/installed_service.go
- api/internal/infrastructure/challenge/xbox_webview2.go
- api/internal/infrastructure/emulation/process_xbox.go, xbox_libretro_adapter.go
- api/internal/infrastructure/localai/mode_xbox.go, runtime_xbox.go

Camada Frontend React / WebView2:
- src/api/desktop.ts
- src/components/AppShell.tsx
- src/components/ConsoleNavigation.tsx
- src/components/ConsoleShowcase.tsx
- src/components/ConsoleCard.tsx
- src/components/LibrarySidebar.tsx
- src/components/Listbox.tsx
- src/components/ScreenCalibrationModal.tsx
- src/features/resources/ResourceSetup.tsx
- src/hooks/useImageBundle.ts
- src/i18n/core.ts
- src/lib/spatialNavigation.ts, spatialNavigation.test.ts
- src/pages/ConsolesPage.tsx, DownloadsPage.tsx, ExplorePage.tsx, HomePage.tsx,
  InstalledGamePage.tsx, SettingsPage.tsx
- src/store/useLibrary.ts
- src/styles.css
- scripts/build-xbox.mjs
```
