# Controles, Mapeamento de Botões e Foco — Retrorb Xbox

```text
================================================================================
RETRORB v0.1.3 — EDICAO XBOX SERIES S (UWP x64)
DOCUMENTACAO DE CONTROLES, MAPEAMENTO DE BOTOES E SISTEMA DE FOCO
Data do registro: 16/12/2026
================================================================================

Este documento detalha como os controles do Xbox, o mapeamento de botoes e o
sistema de foco funcionam nas 3 camadas do aplicativo:
  1. Interface Principal (React / WebView2)
  2. Overlays Nativos UWP (C++ / XAML)
  3. Jogos / Emuladores Libretro (Host Nativo C++)


================================================================================
1. INTERFACE PRINCIPAL (WEBVIEW2 / REACT)
Arquivos: src/components/ConsoleNavigation.tsx, src/lib/spatialNavigation.ts,
          src/components/Listbox.tsx, src/components/AppShell.tsx
================================================================================

1.1. MAPEAMENTO DE BOTOES DO CONTROLE XBOX (Gamepad API padrao W3C)
--------------------------------------------------------------------------------
Indice | Botao Xbox         | Acao na Interface do Retrorb
-------+--------------------+---------------------------------------------------
  0    | A                  | Confirmar / Selecionar item focado.
       |                    | - Em dropdowns (Listbox): abre ou confirma opcao.
       |                    | - Em campos protegidos (Find console / Search
       |                    |   library com `data-xbox-tap-input`): desbloqueia
       |                    |   o campo e abre o teclado virtual do Xbox (OSK).
       |                    | - No link do Discord (barra lateral): abre o link.
-------+--------------------+---------------------------------------------------
  1    | B                  | Voltar / Cancelar / Fechar (NUNCA fecha o app).
       |                    | - Se um dropdown (Listbox) estiver aberto: fecha
       |                    |   o dropdown e devolve o foco ao botao dele.
       |                    | - Se um campo `data-xbox-tap-input` estiver
       |                    |   editando: sai da edicao e fecha o teclado.
       |                    | - Se a busca global (`[role="search"]`) ou o link
       |                    |   do Discord estiver focado: devolve o foco para
       |                    |   o ultimo card selecionado em `<main>`.
       |                    | - Se um modal ou menu de 3 pontos (`[role="menu"]`)
       |                    |   estiver aberto: fecha o modal/menu.
       |                    | - Caso contrario: volta a pagina anterior no
       |                    |   historico (`navigate(-1)`).
-------+--------------------+---------------------------------------------------
  2    | X                  | Acao secundaria contextual (`[data-console-x-action]`).
       |                    | - Ex.: "Mods & Configs" nos cards de download.
       |                    | - Desativado enquanto dropdown/modal/busca aberto.
-------+--------------------+---------------------------------------------------
  3    | Y                  | Alterna foco na barra de busca global
       |                    | (`[data-console-search]`):
       |                    | - Se fora da busca: salva `lastMainFocused`, foca
       |                    |   e seleciona o campo de busca.
       |                    | - Se ja estiver na busca: desfoca e devolve o foco
       |                    |   imediatamente para o ultimo item em `<main>`.
-------+--------------------+---------------------------------------------------
  4    | LB                 | Muda para a aba ANTERIOR da barra lateral primaria
       |                    | (`[data-console-nav-tab]`: Home, Explore, Consoles,
       |                    | Sources, Library, Downloads, RetroArch, Settings,
       |                    | Discord) com wrap circular e debounce de 220 ms.
-------+--------------------+---------------------------------------------------
  5    | RB                 | Muda para a PROXIMA aba da barra lateral primaria
       |                    | (`[data-console-nav-tab]`) com wrap circular e
       |                    | debounce de 220 ms.
       |                    | (Corrige pulo de 2 em 2 inicializando
       |                    | `previousButtons` a partir do estado atual do pad
       |                    | e estabilizando `navigateRef`.)
-------+--------------------+---------------------------------------------------
  8    | View (Back/Select) | Alterna o foco entre o painel lateral secundario
       |                    | (`[data-secondary-sidebar]` na Biblioteca e no
       |                    | RetroArch) e o conteudo principal (`<main>`).
       |                    | (Ignorado se pressionado junto com Menu/Start.)
-------+--------------------+---------------------------------------------------
  9    | Menu (Start)       | No Xbox fora de jogo: restaura o foco no conteudo
       |                    | principal (`restoreMainFocus`) se perdido.
       |                    | (Combinacao View + Menu tambem abre o menu rapido
       |                    | nativo de configuracoes/idioma/disco.)
-------+--------------------+---------------------------------------------------
 12-15 | D-Pad (Cima/Baixo/ | Navegacao direcional entre cards, listas e botoes
       | Esquerda/Direita)  | (repeticao inicial: 350 ms; continua: 150 ms).
-------+--------------------+---------------------------------------------------
Eixo   | Analogico Esquerdo | Navegacao direcional equivalente ao D-Pad
0 / 1  | (zona morta 0.55)  | (escolhe o eixo dominante |x| > |y|).
-------+--------------------+---------------------------------------------------
Eixo 3 | Analogico Direito  | Rolagem vertical continua e suave a 60 fps no
       | (zona morta 0.16)  | container rolavel atualmente focado (curva nao
       |                    | linear `pow((|ry|-0.16)/0.84, 1.4) * 22`),
       |                    | sincronizada com a barra de rolagem.
-------+--------------------+---------------------------------------------------


1.2. CONFINAMENTO DE FOCO (SPATIAL NAVIGATION LOCK)
--------------------------------------------------------------------------------
- O escopo padrao no Xbox e travado em `[data-console-workspace]` (funcao
  `mainContainer()`), EXCLUINDO explicitamente:
  * `<header>` (barra superior de busca e icones de topo)
  * `[data-primary-sidebar]` (menu lateral principal)
  * `[data-console-skip]`
- Por isso, o D-Pad e o analogico NUNCA sobem para a barra superior nem fogem
  para a barra lateral primaria:
  * Barra lateral primaria: acessada exclusivamente via `LB` e `RB`.
  * Barra de busca: acessada exclusivamente via `Y` (e ao apertar `B` ou `Baixo`
    na busca, o foco retorna direto para `lastMainFocused`).
- Ao trocar de aba via `LB`/`RB`, o sistema limpa `lastMainFocused` e foca
  automaticamente o primeiro controle valido em `<main>` (`preferredMainControl`),
  pulando campos de texto para nao abrir o teclado virtual sozinho.
- O foco visual 10-foot e aplicado via atributo `[data-console-focused]`
  (contorno laranja de 3 px + glow em `src/styles.css`).


1.3. ALGORITMO DE NAVEGACAO ESPACIAL, ISOLAMENTO E WRAP HORIZONTAL
--------------------------------------------------------------------------------
A) Navegacao Vertical (Cima / Baixo) — `spatialTarget()` em `spatialNavigation.ts`:
   - Exige meia-plano estrito na borda lider (impede voltar ou pular de lado):
     * `down`: centro Y do candidato >= `origin.top + origin.height - 2`
     * `up`:   centro Y do candidato <= `origin.top + 2`
   - Formula de pontuacao (menor vence):
     `score = distance * 2 + cross * 1.5 + (sobreposicaoHorizontal ? 0 : 220)`
   - Isolamento de paineis em paginas divididas (`Library` e `RetroArch`):
     * Se o foco esta em `[data-secondary-sidebar]` (lista de jogos a esquerda),
       `up`/`down` filtram candidatos SOMENTE dentro de `[data-secondary-sidebar]`.
       Descer ate o final da lista NUNCA pula para o painel da direita.
     * Se o foco esta em `<main>`, `up`/`down` ficam estritamente em `<main>`.
   - Se nao houver proximo item abaixo/acima, rola suavemente o container focado
     (`smoothScrollContainerTo`, interpolacao 60 fps).

B) Navegacao Horizontal (Esquerda / Direita) com Wrap Circular na Mesma Linha:
   - Em `move()` (`ConsoleNavigation.tsx`), agrupa todos os controles focaveis
     na mesma linha horizontal dentro do mesmo painel (`sameRow`), definidos por
     sobreposicao vertical > `min(r.height, origin.height, 24) * 0.35`,
     ordenados por `rect.left` crescente.
   - Pressionando **Direita**:
     * Vai para o proximo item a direita na mesma linha.
     * Se estiver no ultimo item da direita:
       - Se estiver em `[data-secondary-sidebar]`, cruza para a direita rumo a
         `<main>` via `spatialTarget`.
       - Caso contrario (ex.: prateleira de consoles em Featured, abas de marca,
         fileiras de jogos em Home/Explore/Consoles), faz **wrap circular** de
         volta ao **primeiro item da esquerda** da mesma linha (e rola a
         prateleira horizontal para o inicio), sem nunca pular para cima.
   - Pressionando **Esquerda**:
     * Vai para o item anterior a esquerda na mesma linha.
     * Se estiver no primeiro item da esquerda:
       - Se existir `[data-secondary-sidebar]` visivel (Library / RetroArch),
         cruza para a esquerda entrando na lista secundaria.
       - Caso contrario, faz **wrap circular** para o **ultimo item da direita**
         da mesma linha (rolando a prateleira ate o final), sem pular para cima.
   - Em linhas com apenas 1 item, Esquerda/Direita nao saltam para outra linha.

C) Protecao contra Diagonais do D-Pad Circular do Xbox e Eventos Duplicados:
   - O D-Pad circular do controle Xbox gera acionamentos diagonais acidentais
     (ex.: apertar Baixo e encostar levemente em Esquerda).
   - Em `ConsoleNavigation.tsx`:
     1) Prioriza a direcao recem-pressionada (`pressed(12..15)`), dando
        prioridade a Cima/Baixo sobre Esquerda/Direita.
     2) Se nenhuma for recem-pressionada, mantem a direcao ja segurada
        (`lastDirection`).
     3) Deduplica `keydown` de setas sintetizado pelo WebView2 do Xbox quando o
        loop do Gamepad API ja esta ativo (`hasConnectedPad` + janela de 180 ms
        em `lastGamepadDirAt`), evitando movimento duplo/erratico.

D) Rolagem Sincronizada (Vertical e Horizontal):
   - Vertical: `smoothScrollContainerTo` usa `requestAnimationFrame` com easing
     exponencial a 60 fps e margens de seguranca no topo/rodape; `findScrollContainer`
     nunca cai de volta para `<main>` quando o foco esta em um modal ou na
     `[data-secondary-sidebar]`.
   - Horizontal: `scrollHorizontalIntoSafeView` acompanha automaticamente o foco
     em prateleiras horizontais (como Featured) tanto no D-Pad quanto no
     analogico esquerdo, zerando para `0` perto do inicio e indo ate `maxScrollLeft`
     perto do fim.


1.4. MODAIS, DROPDOWNS (LISTBOX), MENUS DE 3 PONTOS E TECLADO VIRTUAL
--------------------------------------------------------------------------------
- **Modais e Menus de 3 Pontos (`activeModal()`)**:
  * Reconhece `dialog[open]`, `[role="dialog"][aria-modal="true"]` e `[role="menu"]`
    (menu dos 3 pontinhos em `InstalledGamePage.tsx`: Configurar emulador, Abrir
    local do arquivo, Desinstalar).
  * `ensureModalFocus()` mantem o foco preso dentro do modal/menu ativo e foca
    automaticamente `[data-console-autofocus]` ou o primeiro item habilitado.
  * `ResourceSetup.tsx` (First Run Setup) aplica `inert` em `[data-app-shell-body]`
    para impedir completamente que controles vazem para a tela por baixo.
- **Dropdowns (`Listbox.tsx` + `ConsoleNavigation.tsx`)**:
  * No Xbox, `ArrowUp`/`ArrowDown` NAO abrem dropdowns fechados ao passar por
    cima (ex.: All Consoles, Most Downloaded, All Sources no Explore) — eles so
    abrem ao apertar **`A`**.
  * Enquanto um dropdown esta aberto (`aria-expanded="true"`), `getOpenListbox()`
    prende Cima/Baixo dentro das opcoes, bloqueia Esquerda/Direita para nao
    escapar para fora, confirma com `A` e fecha com `B` devolvendo o foco ao
    proprio botao.
  * Guarda de 140 ms contra `Enter` duplicado ao abrir o dropdown.
- **Teclado Virtual sob Demanda (`data-xbox-tap-input`)**:
  * Campos como `Find console` (`ConsolesPage.tsx`) e `Search library`
    (`LibrarySidebar.tsx`) iniciam em `readOnly` no Xbox para nao disparar o
    teclado virtual ao navegar por eles.
  * Pressionar **`A`** remove `readOnly` e abre o teclado; pressionar **`B`**
    ou `Escape` volta para `readOnly` sem sair da pagina.


================================================================================
2. OVERLAYS NATIVOS UWP E TRAVA DE INPUT (C++ / XAML)
Arquivos: xbox-uwp/RetrorbXbox/MainPage.cpp, MainPage.h, App.cpp
================================================================================

- `App::App()` define `RequiresPointerMode(WhenRequested)`, desativando o cursor
  de mouse virtual do Xbox e usando navegacao nativa de controle.
- **Botao B (`SystemNavigationManager::BackRequested`)**:
  * Sempre marcado `args.Handled(true)` para que o sistema do Xbox NUNCA feche
    ou suspenda o app ao apertar `B`.
  * Ordem de tratamento do `B` na camada nativa:
    1) Overlay de relatorio de crash visivel -> fecha (com trava de 1,5 s apos
       abrir para evitar fechar sem querer se o jogador estava apertando B no
       jogo — ex.: B no Xbox = A no Wii).
    2) Gerenciador de arquivos / seletor de arquivos visivel -> sobe pasta ou
       fecha devolvendo foco ao WebView2.
    3) Menu de Pausa visivel:
       - Se o subpainel de **Slots de Save/Load State** estiver aberto -> volta
         para os botoes principais do Menu de Pausa.
       - Caso contrario -> fecha o Menu de Pausa e retoma o jogo (ou devolve
         foco ao WebView2).
    4) Seletor de Disco (quando aberto via Configuracoes) -> cancela e fecha.
- **Atalho Global fora do jogo (`StartUiShortcutPolling`, a cada 100 ms)**:
  * **View + Menu** fora de um jogo abre/fecha o Menu Rapido nativo (trocar
    Idioma, trocar Disco de Instalacao, etc.).
- **Trava Bidirecional de Input (`SyncWebViewInputLock`)**:
  * Sempre que qualquer overlay nativo UWP estiver visivel (First Run Idioma,
    Seletor de Disco, Gerenciador de Arquivos, Menu de Pausa, Relatorio de
    Crash, Modal de Verificacao) OU quando o usuario abrir o **Guia do Xbox**
    (`m_windowActive == false`), `MainPage.cpp` seta:
    - `m_retrorbWebView.IsEnabled(false)` (impede foco XAML vazar pro WebView2)
    - Injeta `window.__RETRORB_INPUT_LOCKED__ = true` e posta mensagem
      `nativeOverlayState { open: true }`.
  * Ao destravar, `ConsoleNavigation.tsx` aplica um cooldown de **280 ms**
    (`resumeGamepadAt`) e marca `previousButtons` como pressionados para que o
    botao `A` ou `B` usado para fechar o overlay nativo nao dispare acao
    indesejada no WebView2.


================================================================================
3. MAPEAMENTO DE CONTROLES NOS EMULADORES (HOST LIBRETRO NATIVO)
Arquivo: xbox-uwp/RetrorbXbox/LibretroHost.cpp
================================================================================

3.1. DETECCAO AUTOMATICA DE DISPOSITIVO POR CORE
--------------------------------------------------------------------------------
- Suporte a ate **4 controles Xbox** simultaneos (`Windows::Gaming::Input::Gamepad`),
  com polling limitado a 250 Hz (intervalo minimo de 4 ms) para performance.
- Nunca conecta controles fantasmas em portas vazias (`RETRO_DEVICE_NONE` nas
  portas sem controle fisico), evitando ativar Multitap no PS2 ou WiiMotes
  extras no Dolphin.
- Ao receber `RETRO_ENVIRONMENT_SET_CONTROLLER_INFO` (incluindo cores que
  registram tardiamente no primeiro `retro_run()`, como o Dolphin), pontua e
  seleciona automaticamente o melhor controle suportado:
  * **Nintendo Wii (Dolphin)**: prioriza `Wiimote + Nunchuk` (+60/+40 pts),
    ignorando Real Wiimote / Guitar / Wheel / Gun / Mouse.
  * **PlayStation 2 (ParaLLEl PS2 / PCSX2)**: prioriza `DualShock 2` /
    `RETRO_DEVICE_ANALOG` (+30 pts).
  * **Demais cores 3D**: prioriza `Analog` / `Gamepad`; cores 2D classicos usam
    `RETRO_DEVICE_JOYPAD`.

3.2. MAPEAMENTO PADRAO XBOX -> RETROPAD (SNES, PS1, PS2, Dreamcast, GBA, etc.)
--------------------------------------------------------------------------------
Botao Controle Xbox       | Botao RetroPad (Libretro)        | Obs. PS2 / Wii
--------------------------+----------------------------------+------------------
A                         | RETRO_DEVICE_ID_JOYPAD_B         | PS2: X (Confirmar)
                          |                                  | Wii: Botao B
B                         | RETRO_DEVICE_ID_JOYPAD_A         | PS2: O (Circulo)
                          |                                  | Wii: Botao A
X                         | RETRO_DEVICE_ID_JOYPAD_Y         | PS2: Quadrado
                          |                                  | Wii: Botao 1
Y                         | RETRO_DEVICE_ID_JOYPAD_X         | PS2: Triangulo
                          |                                  | Wii: Botao 2
View (Back)               | RETRO_DEVICE_ID_JOYPAD_SELECT    | Select / Minus (-)
Menu (Start)              | RETRO_DEVICE_ID_JOYPAD_START     | Start / Plus (+)
D-Pad Cima/Baixo/Esq/Dir  | JOYPAD_UP / DOWN / LEFT / RIGHT  | D-Pad
LB (Left Shoulder)        | RETRO_DEVICE_ID_JOYPAD_L         | L1 / Nunchuk C
RB (Right Shoulder)       | RETRO_DEVICE_ID_JOYPAD_R         | R1 / Shake/Home
LT (Left Trigger > 0.25)  | RETRO_DEVICE_ID_JOYPAD_L2        | L2 (digital + analog)
                          |                                  | Wii: Nunchuk Z
RT (Right Trigger > 0.25) | RETRO_DEVICE_ID_JOYPAD_R2        | R2 (digital + analog)
L3 (Click Analogico Esq.) | RETRO_DEVICE_ID_JOYPAD_L3        | L3
R3 (Click Analogico Dir.) | RETRO_DEVICE_ID_JOYPAD_R3        | R3
Analogico Esquerdo (X/Y)  | ANALOG_LEFT (X, -Y)              | Em cores 2D sem
                          |                                  | analogico dedicado,
                          |                                  | espelha no D-Pad
                          |                                  | (zona morta 0.5).
                          |                                  | Em cores 3D (PS2,
                          |                                  | Wii, GC, DC, PSP),
                          |                                  | fica separado do
                          |                                  | D-Pad.
Analogico Direito (X/Y)   | ANALOG_RIGHT (X, -Y)             | Camera / Ponteiro
                          |                                  | IR no Wii (Dolphin)
--------------------------+----------------------------------+------------------

3.3. ATALHO IN-GAME E SEGURANCA
--------------------------------------------------------------------------------
- **View + Menu (simultaneo no Controle 1)**:
  * Pausa imediatamente a emulacao e o audio (`XAudio2::Stop`), faz flush dos
    saves (SRAM/Memory Card) e abre o **Menu de Pausa nativo** (Retomar Jogo,
    Salvar Estado [Slots 0-3], Carregar Estado [Slots 0-3], Trocar Idioma /
    Disco, Sair para o Menu).
- **Botao Home (Guia Xbox)**:
  * `SetWindowActive(false)` zera imediatamente `m_pads[0..3]` e
    `m_prevPauseChord`, evitando comandos travados ou vazados enquanto o usuario
    navega no painel do Xbox.
```
