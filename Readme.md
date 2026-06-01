e · TXT
═══════════════════════════════════════════════
  SignageTV — Instruções de uso e publicação
═══════════════════════════════════════════════
 
ARQUIVOS DO PROJETO
───────────────────
  index.html  →  Painel de administração (você usa no computador)
  tv.html     →  Tela da TV (abre na Smart TV)
  README.txt  →  Este arquivo
 
 
COMO FUNCIONA
─────────────
  1. Você abre index.html no computador e adiciona vídeos,
     imagens ou textos à playlist.
 
  2. A Smart TV abre tv.html e exibe o conteúdo em loop automático.
 
  3. Os dois arquivos se comunicam via localStorage — ou seja,
     se estiverem hospedados no MESMO domínio e a TV acessar
     pelo mesmo navegador/dispositivo, sincronizam em tempo real.
 
 
OPÇÃO 1 — PUBLICAR NO NETLIFY (mais fácil, grátis)
────────────────────────────────────────────────────
  1. Acesse https://netlify.com e crie uma conta gratuita
  2. Clique em "Add new site" → "Deploy manually"
  3. Arraste a PASTA com os dois arquivos HTML para a área indicada
  4. O Netlify gera uma URL tipo: https://seusite.netlify.app
  5. Acesse index.html no computador:  https://seusite.netlify.app/index.html
  6. Abra tv.html na Smart TV:         https://seusite.netlify.app/tv.html
 
 
OPÇÃO 2 — PUBLICAR NO GITHUB PAGES (grátis)
─────────────────────────────────────────────
  1. Crie uma conta em https://github.com
  2. Crie um repositório público (ex: "signage")
  3. Faça upload dos dois arquivos HTML
  4. Vá em Settings → Pages → Source: "Deploy from branch" (main)
  5. Aguarde ~1 minuto e acesse:
       https://seuusuario.github.io/signage/index.html
       https://seuusuario.github.io/signage/tv.html
 
 
COMO USAR NA SMART TV
──────────────────────
  1. Conecte a TV no Wi-Fi da empresa (mesma rede do computador)
  2. Abra o navegador da Smart TV (Samsung, LG, etc.)
  3. Digite o endereço: https://seusite.netlify.app/tv.html
  4. Pressione o botão de tela cheia do controle remoto
  5. A TV vai ficar exibindo o conteúdo em loop automaticamente
  6. Para atualizar o conteúdo: mude no index.html e a TV
     sincroniza automaticamente em até 3 segundos
 
 
TIPOS DE CONTEÚDO SUPORTADOS
──────────────────────────────
  ✔ Vídeo MP4  →  URL direta para um arquivo .mp4
  ✔ YouTube    →  Cole o link do YouTube (ex: https://youtube.com/watch?v=...)
  ✔ Imagem     →  URL de uma imagem JPG, PNG ou GIF
  ✔ Texto      →  Mensagem com título, subtítulo e cor de fundo
 
 
DICAS
──────
  • Para vídeos MP4, hospede-os em serviços como Google Drive
    (gere link público) ou Dropbox
  • Para imagens, use o link direto (termina em .jpg ou .png)
  • YouTube funciona melhor na TV — cole só o link normal
  • Se a TV não tiver navegador, use um Chromecast, Fire Stick
    ou Raspberry Pi conectado à entrada HDMI
 
 
SUPORTE
────────
  Criado com SignageTV — sistema de digital signage gratuito
═══════════════════════════════════════════════# Digital-Signage-Fy
