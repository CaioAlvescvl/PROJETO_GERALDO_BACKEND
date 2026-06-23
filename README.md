# Backend - Dados Recife (Unidades de Saúde)

Este é o backend do projeto desenvolvido para consumir e gerenciar dados da API do Dados Recife. Ele foi construído utilizando **Node.js, Express e MongoDB** e adota uma arquitetura **MVC (Model-View-Controller)**.

## 🚀 Tecnologias Utilizadas
- Node.js
- Express (Servidor web e roteamento)
- MongoDB e Mongoose (Banco de dados e ORM)
- Cors (Para permitir comunicação com o App Mobile)

## 📁 Estrutura do Projeto
- `src/config/db.js`: Conexão com o banco de dados MongoDB.
- `src/models/Checkin.js`: Modelo de dados para armazenar as informações dos usuários.
- `src/controllers/CheckinController.js`: Lógica responsável por criar e listar os dados do banco.
- `src/server.js`: Arquivo principal responsável por iniciar a aplicação.

## ⚙️ Como rodar o projeto localmente

1. **Pré-requisitos:** Você precisa ter o [Node.js](https://nodejs.org/) e o [MongoDB](https://www.mongodb.com/) instalados em sua máquina.
2. Clone este repositório e acesse a pasta.
3. Instale as dependências executando:
   ```bash
   npm install
   ```
4. Certifique-se de que o seu MongoDB local está rodando na porta padrão (27017).
5. Inicie o servidor em modo de desenvolvimento:
   ```bash
   npm run dev
   ```
   *O servidor ficará disponível em `http://localhost:3333`*

## 📍 Rotas da API
- **`GET /checkins`**: Retorna a lista de check-ins registrados no banco de dados.
- **`POST /checkins`**: Salva um novo registro contendo:
  - `localNome` (String)
  - `latitudeUsuario` (Number)
  - `longitudeUsuario` (Number)
