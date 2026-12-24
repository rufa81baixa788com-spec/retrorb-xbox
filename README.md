<div align="center">

# Retrorb — Edição Xbox Series S / X (Dev Mode)

**Dê play nas suas melhores memórias direto no Xbox.**  
Launcher moderno de clássicos para **Xbox Series S | X (UWP x64 / Dev Mode)** com navegação 100% por controle, suporte a fontes `.yaml`, verificação local de segurança e host Libretro nativo em C++ (`Direct3D 11` + `XAudio2`).

[![Versão](https://img.shields.io/badge/vers%C3%A3o-v0.1.3--alpha-F68742?style=for-the-badge)](../../releases)
[![Plataforma](https://img.shields.io/badge/Xbox-Series%20S%20%7C%20X%20(Dev%20Mode)-107C10?style=for-the-badge&logo=xbox&logoColor=white)](docs/INSTALACAO.md)
[![Arquitetura](https://img.shields.io/badge/UWP-x64%20%7C%20D3D11%20Libretro-35A6AA?style=for-the-badge)](docs/DIFERENCAS_XBOX_VS_DESKTOP.md)

> **Aviso:** Aplicativo em estado inicial (`v0.1.3-alpha`) destinado a testes em **Xbox Dev Mode**. Mais atualizações e melhorias estão em desenvolvimento.

<br/>

![Preview do Showcase Retrorb Xbox](docs/media/showcase_preview.gif)

**[Assista ou baixe o Vídeo Showcase completo em 1080p60 na aba Releases](../../releases/latest)**

</div>

---

## Principais Recursos

- **Interface 100% pensada para o controle Xbox:** navegação fluida por abas (`LB` / `RB`), busca rápida (`Y`), voltar seguro (`B` nunca fecha o app por acidente) e foco espacial otimizado para TV.
- **Suporte a múltiplas fontes (`.yaml`):** importe e gerencie fontes diretamente pelo gerenciador de arquivos integrado do console (USB ou armazenamento interno).
- **140+ consoles catalogados:** explore, baixe e organize jogos de Nintendo DS, GBA, SNES, PS1, PS2, Dreamcast, Wii/GameCube, PSP e dezenas de outras plataformas em um só lugar.
- **Verificação local de segurança:** cada arquivo baixado passa por checagem de integridade e segurança antes de entrar na biblioteca.
- **Host Libretro nativo em C++ (sem RetroArch externo):** aceleração por hardware **Direct3D 11**, áudio **XAudio2** e loader JIT adaptado ao UWP/Dev Mode.
- **Menu Rápido & Save States (`View + Menu`):** salve e carregue estados nos **Slots 0–3**, troque idioma/disco e saia do jogo de volta para o Retrorb sem sair do controle.

---

## Capturas de Tela

| Tela Inicial & Catálogo | Downloads & Verificação Local |
| :---: | :---: |
| ![Home Retrorb Xbox](docs/media/01_home.jpg) | ![Downloads e Antivírus](docs/media/02_downloads_antivirus.jpg) |

| Biblioteca & Jogos | Menu Rápido / Save States (`View + Menu`) |
| :---: | :---: |
| ![Biblioteca](docs/media/03_biblioteca_zelda.jpg) | ![Save States no Xbox](docs/media/04_save_state_menu.jpg) |

---

## Downloads (Releases)

Todos os pacotes oficiais estão disponíveis na aba **[Releases](../../releases/latest)**:

| Arquivo | Descrição |
| :--- | :--- |
| **`Retrorb-Xbox-v0.1.3-DevMode.zip`** | Pacote completo de instalação no Xbox (`RetrorbXbox_x64.msix`, dependência `Microsoft.UI.Xaml.2.8.appx`, certificado `RetrorbDev.cer`, `SHA256SUMS.txt` e guias). |
| **`Retrorb-Fontes-YAML-v0.1.3.zip`** | Pacote opcional com arquivos `.yaml` prontos (`edgeemu.yaml`, `romspure-flaresolverr.yaml`) para importar na aba **Fontes**. |
| **`Retrorb-Xbox-v0.1.3-Showcase-1080p60.mp4`** | Vídeo de demonstração oficial em `1080p60` ensinando as principais mecânicas no Xbox. |

---

## Instalação Rápida (Xbox Dev Mode)

1. Baixe e extraia **`Retrorb-Xbox-v0.1.3-DevMode.zip`** no PC ou celular.
2. No Xbox, entre no **Dev Mode** e abra o endereço do **Xbox Device Portal** (ex.: `https://192.168.x.x:11443`) no navegador.
3. Em **My games & apps**, clique em **Add** e selecione **`RetrorbXbox_x64.msix`**.
4. Clique em **Next**, adicione a dependência obrigatória **`Dependencias/Microsoft.UI.Xaml.2.8.appx`** e clique em **Start**.
5. No **Dev Home**, mantenha o Retrorb configurado como **`App`** na primeira execução (garante inicialização do WebView2).
6. Para usar armazenamento externo, formate seu Pendrive/HD USB em **NTFS** no PC e configure como **Mídia** no Xbox (*não* formate para jogos Xbox).

> Consulte o passo a passo completo em [docs/INSTALACAO.md](docs/INSTALACAO.md).

---

## Atalhos do Controle Xbox

| Botão | Ação |
| :---: | :--- |
| **`LB` / `RB`** | Alterna entre as abas do menu lateral |
| **`A`** | Confirmar / Selecionar / Abrir teclado virtual em campos de busca |
| **`B`** | Voltar / Fechar modal ou menu *(nunca fecha o app)* |
| **`Y`** | Abrir ou fechar a barra de busca global |
| **`X`** | Ação secundária contextual (ex.: *Mods & Configs*) |
| **`View` + `Menu`** | Abre o **Menu Rápido / Pausa** dentro do jogo (*Save States 0–3*, idioma, disco, sair) |

> Documentação completa das 3 camadas de foco e controles em [docs/CONTROLES.md](docs/CONTROLES.md).

---

## Documentação Técnica & Integridade

- [Guia de Instalação no Xbox Dev Mode](docs/INSTALACAO.md)
- [Mapeamento Completo de Controles e Foco](docs/CONTROLES.md)
- [Arquitetura e Diferenças: Xbox (UWP) vs. Desktop](docs/DIFERENCAS_XBOX_VS_DESKTOP.md)
- [Checksums SHA-256 oficiais (`SHA256SUMS.txt`)](SHA256SUMS.txt)

---

## Comunidade & Feedback (Testes)

Encontrou algum bug ou quer sugerir melhorias durante os testes?  
Entre no **Discord do Retrorb** diretamente pelo botão na barra lateral do aplicativo ou abra uma **Issue** aqui no repositório.
