# Max Dória Advocacia (template one page)

One page para escritório de advocacia empresarial (trabalhista), com visual escuro, dourado e tipografia serifada. A marca "Max Dória" é fictícia: troque pelos dados do seu cliente. Site estático em HTML, CSS e JavaScript puros, sem framework e sem build.

## Estrutura de pastas

```
index.html       todas as seções do site
css/style.css    estilos (cores e fontes nas variáveis do :root, no topo)
js/main.js       só o menu do celular
img/             imagens otimizadas usadas pelo site
AGENTS.md        instruções para qualquer IA editar o projeto
PROMPT.md        prompt pronto para personalizar o site com IA
```

## Como abrir

- Dê dois cliques no `index.html` para abrir no navegador, ou
- rode `npx serve` dentro da pasta e acesse o endereço que aparecer.

## Onde trocar cada coisa

- **Textos**: direto no `index.html`. Cada seção tem um comentário `<!-- ===== N. NOME ===== -->`.
- **Cores**: variáveis no topo de `css/style.css` (`--preto`, `--dourado`, `--grafite` etc.).
- **Fontes**: Playfair Display, Inter e Instrument Serif vêm do Google Fonts (link no `<head>`). Os textos que no Figma usam Helvetica Neue/Helvetica usam a fonte do sistema (`"Helvetica Neue", Helvetica, Arial, sans-serif`): no Mac aparece Helvetica Neue, no Windows cai para Arial.
- **Imagens**: pasta `img/`. Mantenha o mesmo nome do arquivo para não precisar mexer no HTML, ou troque o `src`. Fotos com no máximo 1920 px de largura e cerca de 80% de qualidade.
  - `logo.png` logo claro (fundo transparente)
  - `hero-advogado.webp` advogado recortado sem fundo; `hero-estatua.webp` estátua da justiça; `hero-sala.jpg` ambiente ao fundo
  - `socios.jpg`, `sala-reuniao.jpg`, `fachada.jpg`, `mapa.jpg`, `escritorio-1.jpg` a `escritorio-4.jpg`
  - `og-image.jpg` imagem de compartilhamento (1200x630); `favicon.svg` ícone da aba
- **WhatsApp**: procure `https://wa.me/5500000000000` (cada um marcado com `<!-- TROCAR: número do WhatsApp -->`) e troque pelo número com DDI e DDD, ex.: `https://wa.me/5579999999999?text=Olá`.
- **Mapa**: o link do Google Maps fica no `<a class="estrutura__mapa">` (comentário `TROCAR`).

## Como publicar

- **Vercel** ou **Netlify**: arraste a pasta inteira no painel (Netlify Drop / Vercel "Deploy"). Não precisa configurar nada: é site estático.
- Qualquer hospedagem comum também serve: envie os arquivos por FTP para a pasta pública.

## Observações

- O layout original é desktop 1920 px. A versão celular e tablet foi adaptada mantendo o visual (colunas empilhadas, menu vira botão).
- Respeite o Provimento da OAB sobre publicidade: sem promessa de resultado e sem preços.
