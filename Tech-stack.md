# Overall technologies
The following technologies are used throughout our codebase (frontend and backend):
- JavaScript as our programming language
- [Yarn](https://classic.yarnpkg.com/lang/en/) for our package manager
- [Docker](https://www.docker.com/) for consistent development across environment (locally or on the server)
- [Keycloak](https://www.keycloak.org/) for user authentication in our application

## Testing
- [Jest](https://jestjs.io/) for our testing

## Linting
- [ESLint](https://eslint.org/) for linting our code
- [Prettier](https://prettier.io/) for keeping consistency in coding styles (a bit more rafined than ESLint)

## CI/CD
- [OpenShift](https://www.openshift.com/) for our application deployments
- [Jenkins](https://www.jenkins.io/) for linting, testing, deploying, and releasing our application
- [SonarQube](https://www.sonarqube.org/) for static code analysis

# Frontend specific technologies
In addition to the linters mentioned above, the frontend has a custom linter to clean the intl translation files and the frontend has the following technologies:

- [React](https://reactjs.org/) for our frontend framework 
- [Craco](https://github.com/gsoft-inc/craco) for creating our React bundle
- [Ant Design](https://ant.design/) for our main UI library
- [Redux](https://redux.js.org/) for our state management library
- [Chart.js](https://www.chartjs.org/) for our charting library

> For an extensive list of libraries/packages, please look into the [package.json](https://github.com/CDH-Studio/I-Talent/blob/development/services/frontend/package.json) of the frontend service

# Backend specific technologies
- [Node.js](https://nodejs.org/en/) for our backend framework
- [Express.js](https://expressjs.com/) for creating our REST APIs
- [Swagger UI](https://swagger.io/tools/swagger-ui/) for documentation of our REST APIs

## Database
- [Prisma](https://www.prisma.io/) for interacting with our PostgreSQL database 
  - [Prisma Studio](https://www.prisma.io/docs/concepts/components/prisma-studio) for interacting with the database via a web interface
  - [Prisma Client](https://www.prisma.io/docs/concepts/components/prisma-client) for interacting with the database via JavaScript
  - [Prisma Migrate](https://www.prisma.io/docs/concepts/components/prisma-migrate) for database migrations
- [PostgreSQL](https://www.postgresql.org/) for persisting important application information
- [Redis](https://redis.io/) for our session management storage for Keycloak

> For an extensive list of libraries/packages, please look into the [package.json](https://github.com/CDH-Studio/I-Talent/blob/development/services/backend/package.json) of the backend service

# Useful Visual Studio Code extensions
If you are using [Visual Studio Code](https://code.visualstudio.com/), the following extensions are useful

- [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) - automatic file formatting using our configuration and prettier warnings in the code
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) - eslint warnings in the code
- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) - manage docker containers, networks, volumes, images inside Visual Studio Code
- [Prisma](https://marketplace.visualstudio.com/items?itemName=Prisma.prisma) - prisma schema file formatter and warnings