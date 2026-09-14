# ALFY

Player de música no navegador, feito só com **HTML5, CSS3 e JavaScript** — sem framework, sem build tool. Busca músicas, mostra o que está bombando no momento, toca arquivos do seu computador e deixa trocar a cor do tema do jeito que você quiser.

![Tela do ALFY](assets/preview.png)

## Funcionalidades

- Busca de músicas em tempo real (usa a API pública do iTunes).
- Aba "Músicas do momento" com o top do Brasil (feed da Apple Music).
- Upload de arquivo de áudio local para tocar na hora.
- Fila de reprodução: adicionar, remover, tocar a partir de qualquer item.
- Player com anterior/próxima, fade suave ao trocar de faixa.
- Tema com cor personalizável (paleta de presets ou seletor de cor livre), salvo no navegador.
- Totalmente responsivo, do desktop ao celular.

## Tecnologias

- HTML5 semântico
- CSS3 (Grid, Flexbox, `color-mix()`, glassmorphism com `backdrop-filter`)
- JavaScript puro (Fetch API, `<audio>`, Web Storage)
- [API do iTunes](https://developer.apple.com/library/archive/documentation/AudioVideo/Conceptual/iTuneSearchAPI/) para busca e prévias de música
- [Google Fonts – Inter & Poppins](https://fonts.google.com/)

## Como rodar

Não precisa instalar nada, é só abrir o `index.html` no navegador. Se preferir servir localmente (recomendado, pra evitar bloqueios de CORS no upload de arquivo):

```bash
npx serve .
```

ou com Python:

```bash
python -m http.server 8000
```

e acessar `http://localhost:8000`.

## Estrutura do projeto

```
ALFY/
├── index.html
├── style.css
├── script.js
└── assets/
    ├── icone.png
    └── capa_padrão.png
```

## Por que esse projeto

Queria treinar consumo de API pública, manipulação de áudio no navegador e um design com glassmorphism que não dependesse de nenhuma lib de UI. O nome e a paleta puxam pro visual de players de streaming que uso no dia a dia — mas todo o código é original, sem framework.

## Autor

Feito por **Franklin** — front-end developer.
Sugestões e feedback são bem-vindos.
