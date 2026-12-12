# CEEFER · Cassiane Fernandes

Portfólio de Cassiane Fernandes, Product & Web Designer. É um site estático em HTML, CSS e JavaScript puro: não tem build e não depende de nada para instalar.

## Estrutura

| Caminho | O que é |
|---|---|
| `index.html` | Site completo: página, estilos, animações e textos em PT, EN e ES |
| `cassiane-fernandes.webp` | Foto da primeira página, já recortada e com a borda bordô |
| `tm-capa.jpg`, `km-capa.jpg` | Capas dos projetos |
| `tm-full.jpg`, `km-full.jpg` | Páginas inteiras dos projetos, usadas como reserva |
| `projetos/tatica-morais/` | Cópia do site da Tática Morais que abre dentro do case |
| `projetos/keslayne-moraes/` | Cópia do site da Keslayne Moraes que abre dentro do case |
| `favicon.svg` | Ícone da aba (símbolo CE) |
| `icones/` | Ícones soltos para referência: logo CE bordô e branco, bandeiras, setas e fechar |
| `.nojekyll` | Arquivo necessário no GitHub Pages, explicado abaixo |

No site, as setas (→ ↗ ↑) são caracteres de texto da fonte, e as bandeiras e o logo estão desenhados direto no `index.html`. Por isso o site funciona mesmo sem a pasta `icones/`. Ela está aqui só para você ter os arquivos separados.

A fonte Space Grotesk vem do Google Fonts.

## Publicar no GitHub Pages

1. Crie um repositório e envie **todo o conteúdo desta pasta**, incluindo o arquivo oculto `.nojekyll`. O `index.html` precisa ficar na raiz do repositório.
2. No repositório, abra **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)` e salve.
3. Em 1 a 2 minutos, o site fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
4. Para usar um domínio próprio, preencha **Custom domain** na mesma tela e siga as instruções de DNS do GitHub.

> O `.nojekyll` é obrigatório. Sem ele, o GitHub Pages ignora pastas que começam com `_`, e as imagens do site da Tática Morais (`projetos/tatica-morais/__l5e/`) não carregam.

## Idiomas

O idioma é escolhido pelo seletor no menu, com bandeira. Também dá para abrir o site direto em um idioma pelo link: `?lang=pt`, `?lang=en` ou `?lang=es`. Todos os textos traduzidos ficam no objeto `I18N`, dentro do `index.html`.
