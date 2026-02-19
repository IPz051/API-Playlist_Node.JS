##  API REST Playlist

API simples de playlists construída com Node.js e Express, com uma página minimalista inspirada no visual do Deezer para interagir com a API.

### Tecnologias
- Node.js
- Express
- HTML/CSS/JS (página estática)

### Instalação
Na pasta do projeto:
```bash
npm install
```

### Execução
```bash
npm start
```
Servidor: http://localhost:3000  
Página (UI): http://localhost:3000/app

### Endpoints
- GET `/playlists` – Lista todas as playlists
- GET `/playlists/:id` – Retorna uma playlist
- POST `/playlists` – Cria playlist `{ nome, tags?: string[], musicas?: [] }`
- PUT `/playlists/:id` – Atualiza `nome` e/ou `tags`
- DELETE `/playlists/:id` – Remove uma playlist
- GET `/playlists/:id/musicas` – Lista músicas da playlist
- POST `/playlists/:id/musicas` – Adiciona música `{ titulo, artista?, album?, ano? }`
  - Valida `titulo` obrigatório
  - Evita duplicadas (mesmo `titulo` e `artista`)
  - Retorna a música criada com `id`
- DELETE `/playlists/:id/musicas` – Remove música informando `trackId` ou `titulo`

### Observações
- Os dados são mantidos em memória apenas enquanto o servidor roda.
- A UI em `/app` consome os endpoints acima para criar, listar e editar playlists.
