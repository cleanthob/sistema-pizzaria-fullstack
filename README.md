# 🍕 Sistema de Pizzaria — Mais Sabor

Sistema full stack para gerenciamento de pedidos de uma pizzaria, composto por um painel administrativo web, uma API REST e um aplicativo mobile utilizado no atendimento das mesas.

O projeto integra o fluxo de abertura de pedidos, seleção de produtos por categoria, gerenciamento dos itens e acompanhamento dos pedidos pela equipe da cozinha.

## ✨ Funcionalidades

### Painel web
- Autenticação de usuários.
- Visualização e acompanhamento dos pedidos enviados para produção.
- Consulta dos detalhes de cada pedido e dos respectivos itens.
- Cadastro e listagem de categorias.
- Cadastro, listagem e exclusão de produtos.
- Controle de acesso às funcionalidades administrativas.

### Aplicativo mobile
- Login de funcionários.
- Abertura de pedido informando o número da mesa.
- Consulta de categorias e produtos.
- Seleção de produtos e definição de quantidades.
- Adição e remoção de itens do pedido.
- Identificação do cliente e finalização do pedido.

### API e backend
- Cadastro e autenticação de usuários.
- Autenticação baseada em JWT e autorização por perfil (`ADMIN` e `STAFF`).
- Gerenciamento de categorias e produtos.
- Criação, consulta, atualização do fluxo e exclusão de pedidos.
- Adição e remoção de itens dos pedidos.
- Validação de dados com Zod.
- Upload de imagens de produtos para o Cloudinary.

## 🧱 Arquitetura

O repositório está dividido em três aplicações independentes:

```text
sistema-pizzaria-fullstack/
├── backend/   # API REST com Node.js, Express e Prisma
├── frontend/  # Painel web com Next.js e React
├── mobile/    # Aplicativo mobile com Expo e React Native
└── README.md
```

O backend segue uma organização em camadas, com separação entre rotas, middlewares, controllers e services:

```text
Cliente (Web ou Mobile)
        │
        ▼
     API REST
        │
        ▼
      Rotas
        │
        ▼
   Middlewares
        │
        ▼
   Controllers
        │
        ▼
     Services
        │
        ▼
 Prisma ORM ───── PostgreSQL
        │
        └──────── Cloudinary (imagens)
```

## 🛠️ Tecnologias

| Camada | Tecnologias |
|---|---|
| Frontend web | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Node.js, Express 5, TypeScript |
| ORM e banco de dados | Prisma ORM, PostgreSQL |
| Autenticação e segurança | JSON Web Token (JWT), bcryptjs, middlewares de autorização |
| Validação | Zod |
| Upload e imagens | Multer, Cloudinary |
| Aplicativo mobile | React Native, Expo 54, Expo Router |
| Comunicação HTTP | Fetch API, Axios |

## 🗃️ Modelagem de dados

O banco de dados utiliza PostgreSQL e Prisma. As principais entidades são:

- **User:** usuários do sistema, com nome, e-mail, senha e perfil de acesso.
- **Category:** categorias utilizadas para organizar os produtos.
- **Product:** produtos cadastrados, com nome, descrição, preço, imagem e categoria.
- **Order:** pedidos associados a uma mesa, com status e identificação opcional do cliente.
- **Item:** itens e quantidades vinculados a um pedido e a um produto.

Os preços dos produtos são armazenados como inteiros em centavos. Os identificadores são UUIDs e os campos de criação e atualização são gerenciados pelo Prisma.

## 🔐 Autenticação e autorização

A API utiliza tokens JWT. Após autenticar, o cliente deve enviar o token nas requisições protegidas por meio do cabeçalho:

```http
Authorization: Bearer SEU_TOKEN
```

O sistema possui dois perfis:

- `ADMIN`: acesso às operações administrativas, como gerenciamento de categorias e produtos.
- `STAFF`: acesso às operações permitidas para a equipe, como abertura e gerenciamento de pedidos.

As senhas são protegidas com `bcryptjs`, e os dados recebidos são validados com schemas Zod.

## 🚀 Como executar o projeto

### Pré-requisitos

- Node.js e npm.
- PostgreSQL.
- Conta no [Cloudinary](https://cloudinary.com/) para configurar o armazenamento de imagens.
- Expo Go ou emulador Android/iOS para executar o aplicativo mobile.

### 1. Backend

Entre na pasta do backend e instale as dependências:

```bash
cd backend
npm install
```

Crie um arquivo `.env` dentro de `backend/` com as variáveis abaixo:

```env
DATABASE_URL="postgresql://USUARIO:SENHA@localhost:5432/pizzaria?schema=public"
JWT_SECRET="uma-chave-secreta-forte"
PORT=3333
CLOUDINARY_CLOUD_NAME="seu-cloud-name"
CLOUDINARY_API_KEY="sua-api-key"
CLOUDINARY_API_SECRET="sua-api-secret"
```

Configure o banco PostgreSQL e execute as migrações e a geração do Prisma Client:

```bash
npx prisma migrate deploy
npx prisma generate
```

Inicie a API em modo de desenvolvimento:

```bash
npm run dev
```

Por padrão, o servidor utiliza a porta `3333`.

> Para criar novas migrações durante o desenvolvimento, utilize `npx prisma migrate dev --name nome_da_migracao`.

### 2. Frontend web

Em outro terminal, instale as dependências:

```bash
cd frontend
npm install
```

Crie o arquivo `.env.local` dentro de `frontend/` e informe a URL da API:

```env
NEXT_PUBLIC_API_URL=http://localhost:3333
```

Execute o painel web:

```bash
npm run dev
```

A aplicação ficará disponível em [http://localhost:3000](http://localhost:3000).

### 3. Aplicativo mobile

Instale as dependências:

```bash
cd mobile
npm install
```

Antes de iniciar o Expo, configure o endereço da API em `mobile/config/api.config.ts`:

```ts
export const API_CONFIG = {
  BASE_URL: "http://SEU_IP_LOCAL:3333",
  TIMEOUT: 12000,
};
```

Substitua `SEU_IP_LOCAL` pelo endereço IP da máquina que está executando o backend. Para testar em um dispositivo físico, computador e celular devem estar acessíveis na mesma rede. Não utilize `localhost` no celular para apontar para o backend executado no computador.

Inicie o aplicativo:

```bash
npm start
```

Comandos adicionais:

```bash
npm run android
npm run ios
npm run web
```

## 🔌 Principais rotas da API

As rotas são registradas diretamente no Express. A tabela abaixo resume os endpoints implementados:

| Método | Endpoint | Descrição |
|---|---|---|
| `POST` | `/users` | Cadastro de usuário |
| `POST` | `/session` | Autenticação e geração de token |
| `GET` | `/me` | Dados do usuário autenticado |
| `POST` | `/category` | Criação de categoria (ADMIN) |
| `GET` | `/category` | Listagem de categorias |
| `POST` | `/product` | Cadastro de produto com imagem (ADMIN) |
| `GET` | `/products` | Listagem de produtos |
| `DELETE` | `/product` | Exclusão de produto (ADMIN) |
| `GET` | `/category/product` | Produtos por categoria |
| `POST` | `/order` | Abertura de pedido |
| `GET` | `/orders` | Listagem de pedidos |
| `GET` | `/order/detail` | Detalhes de um pedido |
| `DELETE` | `/order` | Exclusão de pedido |
| `POST` | `/order/add` | Adição de item ao pedido |
| `DELETE` | `/order/remove` | Remoção de item do pedido |
| `PUT` | `/order/send` | Envio do pedido |
| `PUT` | `/order/finish` | Finalização do pedido |

As rotas protegidas exigem autenticação. As operações administrativas também exigem o perfil `ADMIN`.

## 📌 Observações

- O backend aceita imagens JPEG, JPG e PNG de até 4 MB no upload de produtos.
- O Multer processa os arquivos em memória e o Cloudinary é utilizado para armazenamento das imagens.
- O endereço da API usado pelo aplicativo mobile está configurado em `mobile/config/api.config.ts`.
- O frontend utiliza a variável `NEXT_PUBLIC_API_URL` para localizar a API.
- Não inclua arquivos `.env`, tokens ou credenciais no repositório.

## 👨‍💻 Autor

**Cleantho Beltrão**

- GitHub: [@cleanthob](https://github.com/cleanthob)
- Repositório: [sistema-pizzaria-fullstack](https://github.com/cleanthob/sistema-pizzaria-fullstack)
