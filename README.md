# Rebel Chronicles: site

Site oficial do servidor de heavy RP Rebel Chronicles, publicado pelo GitHub Pages.

- Página única com rotas por `#` (início, lore, sistemas, allowlist, regras, atualizações, painel).
- Painel do usuário com login pelo Discord (OAuth2 implícito, escopos `identify` e `guilds.members.read`). Só vincula quem está no servidor do Rebel.
- Os vídeos em `v/` foram gerados a partir das artes do Rebel (`tools/site/render.py` no repositório principal).

Para mudar o ID do aplicativo, o servidor ou os cargos, edite o objeto `DISCORD` no fim do `index.html`. O endereço do site precisa estar em OAuth2 → Redirects no Discord Developer Portal.
