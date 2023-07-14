## Frontend

A decision was made to use Vue for the frontend due to the large adoption on BC Gov projects, alongside Typescript. Once Vue was the selected option there were ponderations about starting the project using Vue 2 vs Vue 3, and the final decision was to start with Vue 3.
To deliver a basic UI/UX to the user, the project is using Prime Vue as a UI Framework because it is already supporting Vue 3 and have a nice set of components. The idea is to replace Prime Vue with Veutify (<https://vuetifyjs.com/en/introduction/roadmap/>) as soon as it reaches the alpha stage.

Please find below some references to the main technologies being used on the application Frontend.

- Typescript: https://www.typescriptlang.org
- Vuejs: v3 (https://v3.vuejs.org/)
- Vuetify: v3 (https://vuetifyjs.com)
- Form.io: https://help.form.io/master/overview
- PrimeVue: v3 https://www.primefaces.org/primevue

## Backend

A decision was made to use technologies based on Node for the backend due to the large adoption of BC Gov projects, alongside Typescript.
On top of Node, the project is using the Nestjs framework because it provides a box set of patterns and good practices that could be used as a great starting point, which means that, if we need a solution for a particular problem we can take a look first on Nestjs docs to ensure that it was not already being solved by the framework.

Please find below some references to the main technologies being used on the application backend.

- Typescript: https://www.typescriptlang.org
- Node: v16 https://nodejs.org/en
- Nestjs: v9 https://docs.nestjs.com
- Camunda: v8 https://camunda.com
- Redis: https://redis.io/
- Openshift: https://www.redhat.com/en/technologies/cloud-computing/openshift

### Testing
- jest: https://jestjs.io/docs/getting-started
- supertest: https://github.com/ladjs/supertest

## CI/CD
- GitHub Actions: https://docs.github.com/en/actions

### Database

A decision was made to use PostgreSQL as the main database for the project due to the large adoption of BC Gov projects. Alongside PostgreSQL, Patroni was adopted to provide a high availability database support.

Please find below some references to the main database-related technologies being used on the application backend.

- PostgreSQL: <https://www.postgresql.org/>
- TypeORM: <https://typeorm.io/>
- Patroni: <https://patroni.readthedocs.io/en/latest/>