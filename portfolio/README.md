# Portfolio — João Marcos Marra

Site estático (HTML puro, sem build) pronto para publicar no GitHub Pages.

## Estrutura

- `index.html` — página inicial (sobre, experiência, projetos, contato)
- `investimentos.html`, `credito-imobiliario.html`, `credito-rural.html`, `trocas-devolucoes.html` — estudos de caso
- imagens (`.png` / `.jpg`) usadas pelos estudos de caso e pelos thumbnails da home
- `Slide3.jpg`, `Slide4.jpg`, `Slide5.jpg`, `Slide7.jpg`, `Slide27.jpg` — imagens do material original, não usadas em nenhuma página no momento; ficam no repositório para uso futuro (ex. novo estudo de caso)

## Como publicar no GitHub Pages

1. Crie um repositório novo no GitHub (ex. `portfolio`).
2. Suba todos os arquivos desta pasta para a raiz do repositório (não dentro de uma subpasta).
3. No repositório, vá em **Settings → Pages**.
4. Em "Build and deployment", selecione **Deploy from a branch**, branch `main`, pasta `/ (root)`.
5. Salve. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/portfolio/`.

## Observações

- Todos os arquivos foram renomeados sem espaços ou parênteses para funcionar bem em URLs.
- Cada estudo de caso tem um link "← Voltar ao portfólio" que aponta para `index.html`.
- As imagens `home_etapas.png`, `home_dores.png` e `home_oportunidades.png` são grandes (vários MB). Se quiser um carregamento mais rápido, posso comprimi-las antes da publicação.
