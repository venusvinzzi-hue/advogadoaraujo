# Instruções para agentes de IA

Projeto estático: HTML, CSS e JavaScript puros. Não há build, bundler, framework nem dependências. Edite os arquivos diretamente.

## Arquivos

- `index.html`: todo o conteúdo.
- `css/style.css`: estilos. Cores e fontes ficam em variáveis no `:root` (topo do arquivo). Responsivo nos `@media` do fim do arquivo (1400px, 1200px, 900px, 600px).
- `js/main.js`: apenas abrir/fechar o menu do celular. Não coloque lógica que dependa do número de WhatsApp.
- `img/`: imagens otimizadas.

## Mapa das seções (index.html)

| Seção | Trecho / classe |
|---|---|
| Cabeçalho e menu | `<header class="topo">`, `.menu`, `.menu-botao` |
| 1. Hero | `<section class="hero" id="inicio">` (`.hero__visual` com 3 imagens sobrepostas, `.hero__conteudo`) |
| 2. Erros trabalhistas | `<section class="erros" id="visao">` (`.erros__topo`, `.cartoes` com 4 `.cartao`, `.faixa-escura`, `.erros__chamada`) |
| 3. Estratégia | `<section class="estrategia" id="solucao">` (`.estrategia__foto`, `.lista-check`) |
| 4. Serviços | `<section class="servicos" id="atuacao">` (`.servicos__grade` com 4 `.servico`, `.servicos__nota`) |
| 5. Diferencial | `<section class="diferencial">` |
| 6. Estrutura | `<section class="estrutura" id="escritorio">` (`.lista-caixas`, `.estrutura__midia`, `.galeria`) |
| 7. Chamada final | `<section class="chamada-final">` |
| Rodapé | `<footer class="rodape">` |

## Cores e fontes

- Cores: `--preto #0b0b0b`, `--dourado #c8a96a`, `--grafite #1a1a1a`, `--cinza-fundo #f5f5f5`, textos `#333/#444/#555/#666` e variações do dourado.
- Fontes: `--fonte-titulo` Playfair Display, `--fonte-texto` Inter, `--fonte-italica` Instrument Serif (trecho itálico do título do hero), `--fonte-helvetica` pilha do sistema Helvetica Neue.

## Regras

1. Mantenha o site responsivo. Confira em 390 px e 768 px: nada pode criar rolagem horizontal.
2. Não adicione framework, biblioteca de UI nem etapa de build.
3. Mantenha a acessibilidade: `alt` descritivo, `aria-*` do menu, contraste, foco visível, `lang="pt-BR"`.
4. Imagens novas: otimize antes (fotos até 1920 px de largura, JPEG/WebP ~80%; PNG/WebP com transparência só quando necessário), sempre com `width`, `height` e `loading="lazy"` abaixo da dobra.
5. Os links de WhatsApp usam `https://wa.me/5500000000000` e estão marcados com `<!-- TROCAR: número do WhatsApp -->`. Troque todos.
6. As quebras `<br class="so-desktop">` só existem para reproduzir a quebra de linha do layout no desktop; somem no celular.
7. Ao trocar cores, altere as variáveis do `:root` em vez de espalhar valores novos.
8. Advocacia: respeite as regras de publicidade da OAB (sem promessa de resultado, sem preços).
