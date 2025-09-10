# thr-event-bridge

Este projeto é um serviço para receber webhooks do GitHub e publicá-los em uma fila de mensagens para processamento posterior.

## Tecnologias

- Node.js
- Fastify
- TypeScript
- Docker

## Pré-requisitos

- Node.js
- Docker

## Como começar

1. **Clone o repositório:**
   ```bash
   git clone <url-do-repositorio>
   cd thr-event-bridge
   ```

2. **Instale as dependências:**
   ```bash
   npm install
   ```

## Executando a Aplicação

Para iniciar o ambiente de desenvolvimento com hot-reload, execute o seguinte comando:

```bash
npm run docker:dev
```

Isso irá iniciar o container Docker em modo interativo. O servidor estará disponível em `http://localhost:3000`. O Nodemon irá monitorar as alterações nos arquivos da pasta `src` e reiniciar o servidor automaticamente.
