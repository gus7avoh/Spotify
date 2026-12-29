# Spotify Imersão

Página inspirada na interface do Spotify, feita com HTML, CSS e JavaScript puro durante uma imersão de front-end. Inclui uma busca de artistas que consome uma API local.

## Funcionalidades

- Layout com menu lateral, cabeçalho e cartões de playlists
- Adaptação a diferentes tamanhos de tela
- Busca de artistas com atualização a cada letra digitada

## Tecnologias

- HTML5, CSS3 e JavaScript
- json-server, para simular a API
- Font Awesome

## Como executar

Pré-requisito: Node.js.

```bash
git clone https://github.com/gus7avoh/Spotify.git
cd Spotify
npx json-server@0.17.4 --port 3000 api-artists/artists.json
```

Com a API ativa, abra o `index.html` no navegador e digite o nome de um artista na busca. Use a versão indicada do json-server, porque a busca depende do filtro `name_like`.

A base de exemplo tem 7 artistas. Quando a busca encontra mais de um, a página mostra o último resultado.

## Estrutura

```text
Spotify/
├── index.html
├── script.js      # busca de artistas
├── api-artists/   # dados da API simulada
└── src/
    ├── assets/    # ícones e capas
    └── styles/    # estilos por área da página
```

## Aviso

Projeto de estudo, sem vínculo com o Spotify.

## Autor

**Gustavo Henrique Alves Maciel** · [GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
