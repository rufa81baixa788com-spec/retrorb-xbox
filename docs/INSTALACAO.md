# Guia de Instalação — Retrorb Xbox (Dev Mode)

```text
================================================================================
COMO INSTALAR O RETRORB NO XBOX SERIES S / X (DEV MODE)
================================================================================

ARQUIVOS NECESSARIOS (ja estao nesta pasta):
  1. RetrorbXbox_x64.msix
  2. Microsoft.UI.Xaml.2.8.appx
  3. RetrorbDev.cer (opcional no Xbox Device Portal, usado se pedir certificado)

PASSO A PASSO:
1. No Xbox, entre no "Dev Mode" (Modo de Desenvolvedor).
2. No Dev Home, anote o endereco do Xbox Device Portal
   (ex.: https://192.168.x.x:11443) e abra no navegador do PC ou celular.
3. Na secao "My games & apps", clique em "Add".
4. Em "Choose a package", selecione:
     RetrorbXbox_x64.msix
5. Clique em "Next".
6. Na tela de dependencias ("Add dependency"), selecione:
     Microsoft.UI.Xaml.2.8.appx
7. Clique em "Start" e aguarde finalizar a instalacao.

CONFIGURACAO IMPORTANTE NO DEV HOME:
- Deixe o Retrorb configurado como "App" (padrao) para que o WebView2 abra
  corretamente na primeira vez.
  (Obs.: em modo "Game" o Xbox libera mais RAM, mas pode desativar o WebView2
  dependendo da versao do OS do Dev Mode — teste primeiro como "App".)
- Pendrive / HD USB externo: formate em NTFS no PC e configure como "Midia"
  no Xbox (NAO formate para jogos Xbox). O Retrorb criara automaticamente a
  pasta "<Letra>:\Retrorb" na raiz do USB.

ATALHOS UTEIS NO CONTROLE:
- View + Menu (juntos): abre o Menu Rapido / Pausa (Save States 0-3, troca de
  disco, idioma, clock do Wii/GC e sair do jogo).
- LB / RB: alterna as abas do menu lateral.
- Y: abre/fecha a busca.
- B: voltar (nunca fecha o app por acidente).

Veja "CONTROLES_MAPEAMENTO_E_FOCO_XBOX.txt" para o guia completo de controles.
```
