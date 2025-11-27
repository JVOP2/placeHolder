# PlaceholderApp

Aplicação Angular com Bootstrap para exibir dados do endpoint JSONPlaceholder.

## Funcionalidades

- Exibe posts do endpoint: https://jsonplaceholder.typicode.com/posts
- Tabela responsiva com Bootstrap
- Limitação de texto em 30 caracteres por coluna
- Tooltip para visualizar texto completo

## Como executar

1. Instalar dependências:
```bash
npm install
```

2. Executar a aplicação:
```bash
npm start
```

3. Acessar: http://localhost:4200

## Tecnologias

- Angular 17
- Bootstrap 5
- TypeScript
- RxJS

## Estrutura

- `src/app/post.model.ts` - Interface do Post
- `src/app/post.service.ts` - Serviço para consumir API
- `src/app/app.component.ts` - Componente principal com tabela