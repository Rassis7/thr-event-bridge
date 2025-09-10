# Contexto do Projeto para o Gemini

## Resumo do Projeto

Este é um serviço Node.js que atua como uma ponte de eventos. Ele recebe webhooks do GitHub e os publica em uma fila de mensagens.

## Stack Tecnológica

- **Linguagem:** TypeScript
- **Framework:** Fastify
- **Gerenciador de Pacotes:** npm
- **Containerização:** Docker e Docker Compose
- **Proxy Reverso:** Nginx
- **Ferramentas de Desenvolvimento:** Nodemon para hot-reload e `ts-node` para execução de TypeScript.

## Comandos Chave

- `npm run docker:dev`: Inicia o ambiente de desenvolvimento com Docker Compose, incluindo o serviço da aplicação e o proxy reverso Nginx. Este é o método preferencial para desenvolvimento, pois inclui hot-reload.
- `npm run build`: Compila o código TypeScript para JavaScript, gerando os arquivos na pasta `dist`.
- `npm run dev`: Executa a aplicação em modo de desenvolvimento diretamente com Nodemon (sem Docker).

## Objetivo Principal

O objetivo principal é atuar como um consumidor de webhooks do GitHub. A lógica de negócio específica para processar esses webhooks e a integração com a fila de mensagens ainda serão implementadas.
