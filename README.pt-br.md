🌐 [English](README.md) | **Português (BR)** | [Français](README.fr.md)

# CasaNews

## 1. Descrição do projeto

    CasaNews é uma aplicação web que permite aos usuários consultar notícias, pesquisar artigos, criar e gerenciar seus próprios artigos e salvar artigos nos favoritos.

    A aplicação é baseada em uma arquitetura cliente-servidor com front-end em HTML, CSS e JavaScript Vanilla e back-end desenvolvido com Node.js e Express.js.

---

## 2. Versão online

    Uma versão do projeto está hospedada em um servidor AlwaysData e acessível online:

    **Aplicação online:** https://js-hepl.alwaysdata.net/

    A versão online permite testar diretamente as funcionalidades da aplicação sem precisar instalar o projeto localmente.

---

## 3. Tecnologias utilizadas

   ### Frontend:
    - HTML5
    - CSS3
    - JavaScript Vanilla
    - Bootstrap 5.3.3

   ### Backend:
    - Node.js
    - Express.js

   ### Banco de dados:
    - MySQL

   ### API Externa:
    - News API

   ### Autenticação:
    - JWT
    - bcryptjs

---

## 4. Funcionalidades

    - Criação de conta
    - Login e logout
    - Autenticação com JWT
    - Consulta de notícias
    - Pesquisa de notícias
    - Criação de artigos
    - Visualização de artigos
    - Edição de artigos
    - Exclusão de artigos
    - Compartilhamento de artigos
    - Gerenciamento de artigos favoritos
    - Adição e edição de notas nos favoritos
    - Gerenciamento de perfil do usuário
    - Alteração de senha
    - Exclusão de conta
    - Interface responsiva

---

## 5. Arquitetura do projeto

    ```text
    project/
    │
    ├── config/
    │   ├── database.js
    │   └── schema.sql
    │
    ├── controllers/
    │   ├── articlesController.js
    │   ├── favoritesController.js
    │   ├── newsController.js
    │   └── userController.js
    │
    ├── middlewares/
    │   ├── authMiddleware.js
    │   └── errorMiddleware.js
    │
    ├── repositories/
    │   ├── articlesRepository.js
    │   ├── favoritesRepository.js
    │   └── userRepository.js
    │
    ├── routes/
    │   ├── articles.js
    │   ├── favorites.js
    │   ├── news.js
    │   └── users.js
    │
    ├── services/
    │   ├── articlesService.js
    │   ├── favoritesService.js
    │   ├── newsService.js
    │   └── userService.js
    │
    ├── public/
    │   ├── add-article.html
    │   ├── article-details.html
    │   ├── edit-article.html
    │   ├── favorites.html
    │   ├── index.html
    │   ├── login.html
    │   ├── my-articles.html
    │   ├── profile.html
    │   ├── register.html
    │   └── shared-articles.html
    │
    ├── js/
    │   ├── add-article.js
    │   ├── api.js
    │   ├── article-details.js
    │   ├── auth.js
    │   ├── edit-article.js
    │   ├── favorites.js
    │   ├── home.js
    │   ├── my-articles.js
    │   ├── navigation.js
    │   ├── page-guard.js
    │   ├── profile.js
    │   └── shared-articles.js
    │
    ├── css/
    │   └── style.css
    │
    ├── server.js
    ├── README.md
    └── tests.md
    ```

   ### Organização do back-end

    O back-end é organizado em várias camadas para separar responsabilidades:

    - **Routes**: definem as diferentes rotas da API.
    - **Controllers**: gerenciam as requisições HTTP e as respostas.
    - **Services**: contêm a lógica de negócios da aplicação.
    - **Repositories**: gerenciam as interações com o banco de dados.
    - **Middlewares**: gerenciam a autenticação e o tratamento de erros.
    - **Config**: contém a configuração do banco de dados e o script de criação do esquema.

   ### Organização do front-end

    O front-end é organizado em três partes principais:

    - **public/**: contém as páginas HTML da aplicação.
    - **js/**: contém a lógica JavaScript das diferentes funcionalidades.
    - **css/**: contém os estilos da aplicação.

    Essa organização permite separar a interface do usuário, a lógica da aplicação e a API.

---

## 6. Instalação

   ### Pré-requisitos

    Para executar o projeto, é necessário instalar:

    - Node.js
    - npm
    - MySQL

   ### Instalação do projeto

    Clone o repositório do GitHub:

    ```bash
    git clone [URL_DO_REPOSITÓRIO_GITHUB]
    ```

    Entre na pasta do projeto:

    ```bash
    cd casa-news
    ```

    Instale as dependências:

    ```bash
    npm install
    ```

---

## 7. Configuração do banco de dados

    O projeto utiliza um banco de dados MySQL para armazenar usuários, artigos e favoritos.

    O script de criação da estrutura do banco de dados encontra-se em:

    ```text
    config/schema.sql
    ```

    Para criar o banco de dados localmente:

    1. Crie um banco de dados MySQL.
    2. Abra o arquivo `config/schema.sql`.
    3. Execute seu conteúdo no MySQL ou no phpMyAdmin.
    4. O script cria as tabelas necessárias, bem como seus relacionamentos.

    O script contém, entre outras, as seguintes tabelas:

    - `users`
    - `articles`
    - `favorites`

    Os relacionamentos entre as tabelas também são definidos no script, incluindo as chaves estrangeiras que vinculam os artigos e os favoritos aos usuários.

---

## 8. Variáveis de ambiente

    O projeto utiliza um arquivo `.env` para armazenar informações de configuração e dados sensíveis.

    Crie um arquivo `.env` na pasta do back-end com as seguintes variáveis:

    ```env
    PORT=3000
    DB_HOST= xxx
    DB_USER= xxx
    DB_PASSWORD= xxx
    DB_NAME= xxx
    JWT_SECRET= xxx
    NEWS_API_KEY= xxx
    ```

    Os valores devem ser substituídos pelas informações correspondentes ao ambiente local.

---

## 9. Execução do projeto

    Inicie o servidor com:

    ```bash
    npm start
    ```

    Assim que o servidor iniciar, abra a aplicação no navegador no endereço indicado pelo servidor.

    Por padrão, a aplicação fica acessível em:

    ```text
    http://localhost:3000
    ```

---

## 10. Uso

   ### Criar uma conta
    - Abra a página de cadastro;
    - Insira um nome, um endereço de e-mail e uma senha;
    - Envie o formulário;
    - A conta é criada e o usuário é autenticado.

   ### Fazer login
    - Abra a página de login;
    - Insira as credenciais;
    - Envie o formulário;
    - O usuário é autenticado e pode acessar as funcionalidades privadas.

   ### Gerenciar seus artigos
    Após fazer login:
    - Abra a página "Meus artigos";
    - Crie um novo artigo;
    - Consulte os detalhes do artigo;
    - Edite o artigo, se necessário;
    - Compartilhe ou deixe de compartilhar o artigo;
    - Exclua o artigo.

   ### Gerenciar favoritos
    A partir das notícias:
    - Selecione uma notícia;
    - Adicione o artigo aos favoritos;
    - Abra a página "Meus favoritos";
    - Adicione ou edite uma nota;
    - Remova um favorito, se necessário.

   ### Pesquisar notícias
    A partir da página inicial:
    - Consulte as notícias disponíveis;
    - Insira uma palavra-chave na busca;
    - Confirme a pesquisa;
    - As notícias correspondentes à palavra-chave serão exibidas.

   ### Gerenciar seu perfil
    A partir da página de perfil, o usuário pode:
    - consultar suas informações pessoais;
    - alterar seu nome;
    - alterar seu endereço de e-mail;
    - alterar sua senha;
    - excluir sua conta.

---

## 11. Testes

    Os testes funcionais manuais do projeto estão documentados no arquivo [`tests.md`](tests.md).

    Este arquivo contém os cenários de teste realizados para verificar, entre outros:

    - autenticação;
    - autorizações;
    - operações CRUD;
    - gerenciamento de artigos;
    - gerenciamento de favoritos;
    - gerenciamento de perfil do usuário;
    - busca de notícias;
    - operações no banco de dados.
