ROLA Flow v0.29

Esta versão foi ajustada para diagnosticar o problema de celular.

O que mudou:
- Adicionei um indicador no topo:
  “JavaScript carregado. Os botões devem funcionar.”
- Se esse indicador NÃO mudar, o arquivo foi aberto numa prévia que bloqueia JavaScript.
- Service Worker/PWA agora só tenta registrar em http/https, não em file://.
- Também incluí um arquivo HTML direto fora do zip: rola_flow_v0_29.html.

Importante no iPhone:
- Abrir o index pelo app Arquivos/Quick Look pode mostrar a tela mas não executar JavaScript.
- Nesse caso, os botões aparecem mas não fazem nada.
- Para jogar de forma confiável:
  1. Abra o HTML no Safari/Chrome, não na prévia do Arquivos; ou
  2. Sirva a pasta por um servidor/hosting; ou
  3. Use a versão hospedada quando a gente publicar em GitHub Pages/Netlify.

Para PWA / Adicionar à tela inicial:
- Precisa ser servido por http/https.
- file:// não ativa service worker/offline.
