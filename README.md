🌐 **English** | [Português (BR)](README.pt-br.md) | [Français](README.fr.md)

# CasaNews

## 1. Project Description

    CasaNews is a web application that allows users to browse news, search for articles, create and manage their own articles, and save articles to their favorites.

    The application is built on a client-server architecture with a front-end in HTML, CSS, and Vanilla JavaScript, and a back-end developed with Node.js and Express.js.

---

## 2. Online Deployment

    A live version of the project is deployed on an AlwaysData server and accessible online:

    **Live Application:** https://js-hepl.alwaysdata.net/

    The online version allows you to directly test the application's features without having to install the project locally.

---

## 3. Technologies Used

   ### Frontend:
    - HTML5
    - CSS3
    - Vanilla JavaScript
    - Bootstrap 5.3.3

   ### Backend:
    - Node.js
    - Express.js

   ### Database:
    - MySQL

   ### External API:
    - News API

   ### Authentication:
    - JWT
    - bcryptjs

---

## 4. Features

    - Account creation
    - Login and logout
    - Authentication with JWT
    - News browsing
    - News search
    - Article creation
    - Article viewing
    - Article editing
    - Article deletion
    - Article sharing
    - Favorite articles management
    - Adding and editing notes on favorites
    - User profile management
    - Password change
    - Account deletion
    - Responsive interface

---

## 5. Project Architecture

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

### Back-end Organization

    The back-end is organized into several layers to separate responsibilities:

    - **Routes**: define the various API endpoints.
    - **Controllers**: handle HTTP requests and responses.
    - **Services**: contain the application's business logic.
    - **Repositories**: manage database interactions.
    - **Middlewares**: handle authentication and error management.
    - **Config**: contains database configuration and the schema creation script.

### Front-end Organization

    The front-end is organized into three main parts:

    - **public/**: contains the application's HTML pages.
    - **js/**: contains the JavaScript logic for the various features.
    - **css/**: contains the application's styles.

    This structure separates the user interface, application logic, and API.

---

## 6. Installation

   ### Prerequisites

    To run the project, you need to install:

    - Node.js
    - npm
    - MySQL

   ### Project Setup

    Clone the GitHub repository:

    ```bash
    git clone [GITHUB_REPOSITORY_URL]
    ```

    Enter the project directory:

    ```bash
    cd casa-news
    ```

    Install dependencies:

    ```bash
    npm install
    ```

---

## 7. Database Configuration

    The project uses a MySQL database to store users, articles, and favorites.

    The database structure creation script is located at:

    ```text
    config/schema.sql
    ```

    To create the database locally:

    1. Create a MySQL database.
    2. Open the `config/schema.sql` file.
    3. Run its contents in MySQL or phpMyAdmin.
    4. The script creates the necessary tables along with their relationships.

    The script includes the following tables:

    - `users`
    - `articles`
    - `favorites`

    Relationships between tables are also defined in the script, including foreign keys linking articles and favorites to users.

---

## 8. Environment Variables

    The project uses a `.env` file to store configuration details and sensitive data.

    Create a `.env` file in the back-end directory with the following variables:

    ```env
    PORT=3000
    DB_HOST= xxx
    DB_USER= xxx
    DB_PASSWORD= xxx
    DB_NAME= xxx
    JWT_SECRET= xxx
    NEWS_API_KEY= xxx
    ```

    Replace the values with the information corresponding to your local environment.

---

## 9. Running the Project

    Start the server with:

    ```bash
    npm start
    ```

    Once the server is running, open the application in your browser at the address indicated by the server.

    By default, the application is accessible at:

    ```text
    http://localhost:3000
    ```

---

## 10. Usage

   ### Create an Account
    - Open the registration page;
    - Enter a name, email address, and password;
    - Submit the form;
    - The account is created and the user is authenticated.

   ### Log In
    - Open the login page;
    - Enter your credentials;
    - Submit the form;
    - The user is authenticated and can access private features.

   ### Manage Your Articles
    After logging in:
    - Open the "My Articles" page;
    - Create a new article;
    - View article details;
    - Edit the article if needed;
    - Share or unshare the article;
    - Delete the article.

   ### Manage Favorites
    From the news feed:
    - Select a news item;
    - Add the article to favorites;
    - Open the "My Favorites" page;
    - Add or edit a note;
    - Remove a favorite if needed.

   ### Search News
    From the home page:
    - Browse available news;
    - Enter a keyword in the search bar;
    - Submit the search;
    - News matching the keyword will be displayed.

   ### Manage Your Profile
    From the profile page, the user can:
    - view personal information;
    - change their name;
    - change their email address;
    - change their password;
    - delete their account.

---

## 11. Tests

    The project's manual functional tests are documented in the [`tests.md`](tests.md) file.

    This file contains the test scenarios carried out to verify:

    - authentication;
    - authorizations;
    - CRUD operations;
    - article management;
    - favorites management;
    - user profile management;
    - news retrieval;
    - database operations.
