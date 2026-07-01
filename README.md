# Frontend React + Tailwind integrado à API

Aplicação frontend completa em React JavaScript para consumir a API da atividade anterior, com autenticação JWT, refresh token automático, controle de acesso por perfis, rotas protegidas, CRUD completo, paginação, busca, ordenação, toasts, estados de loading/empty e deploy com Docker + Nginx.

## Tecnologias

- React JavaScript com Vite
- Tailwind CSS com tema customizado
- Context API para estado global de autenticação e notificações
- Axios com interceptors para token e refresh token
- React Router com rotas públicas, privadas e privadas por role
- Docker multi-stage
- Nginx configurado para SPA
- Docker Compose com rede dedicada

## Estrutura

```txt
frontend/
  src/
    components/      Componentes reutilizáveis de layout, tabela, modal, loading e confirmação
    context/         AuthContext e ToastContext
    hooks/           Hook de CRUD com paginação, filtro e ordenação
    pages/           Login, cadastro, dashboard, usuários, itens e perfil
    routes/          Rotas protegidas e controle por role
    services/        Axios centralizado e serviços da API
    utils/           Storage, roles e tratamento de erro
  Dockerfile         Build multi-stage Node + Nginx
  nginx.conf         Fallback para index.html

docker-compose.yml   Frontend, backend e banco em rede Docker dedicada
.env.example         Variáveis de ambiente
```

## Rotas esperadas no backend

O frontend está pronto para consumir estes endpoints, configuráveis no `.env`:

- `POST /auth/login`
- `POST /auth/register`
- `POST /auth/refresh`
- `GET /auth/me`
- `GET /users`
- `POST /users`
- `PUT /users/:id`
- `DELETE /users/:id`
- `GET /items`
- `POST /items`
- `PUT /items/:id`
- `DELETE /items/:id`


## Como rodar com Docker

```bash
docker-compose up --build
```

4. Acesse:

```txt
http://localhost:8080
```

## Segurança e UX implementadas

- Token JWT enviado automaticamente no header `Authorization`.
- Refresh token executado automaticamente quando a API retorna `401`.
- Logout automático com aviso caso o refresh token expire ou seja inválido.
- Rotas protegidas para usuário autenticado.
- Rota `/users` restrita ao perfil `admin`.
- Menus e ações ocultos conforme permissão.
- Mensagens globais de sucesso e erro.
- Loading state, empty state e confirmação antes de exclusão.
- SPA servida em produção com Nginx e fallback correto para o React Router.


