<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1a1b27,50:7aa2f7,100:bb9af7&amp;height=110&amp;section=header" width="100%" alt="" />
</p>

<h1 align="center">Yousef Emad Mikhail</h1>

<p align="center"><strong>Backend-focused Node.js developer · NestJS · Express · Web application security</strong></p>

<p align="center">
  <a href="https://yousefemad.vercel.app">Portfolio</a> ·
  <a href="https://github.com/yous0001?tab=repositories">Repositories</a> ·
  <a href="https://www.linkedin.com/in/yousefemadmikhail">LinkedIn</a> ·
  <a href="mailto:mad33833@gmail.com">Email</a>
</p>

I build APIs, real-time features, and dashboards with the MERN stack. I’m interested in scalable backend architecture, web application penetration testing, and using OWASP guidance to make APIs safer through input validation, access controls, and secure defaults.

## Skills and tools

### Backend and APIs

Node.js, NestJS, Express, Bun, REST, GraphQL, Socket.IO, Swagger / OpenAPI, request validation.

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,bun,graphql&amp;perline=6" alt="" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&amp;logo=socketdotio&amp;logoColor=white" alt="" />
  <img src="https://img.shields.io/badge/OpenAPI-6BA539?style=flat-square&amp;logo=openapiinitiative&amp;logoColor=white" alt="" />
</p>

### Databases and data access

MongoDB, PostgreSQL, MySQL, Redis, Mongoose, Sequelize, TypeORM, Prisma.

<p>
  <img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,sequelize,prisma&amp;perline=6" alt="" />
  <img src="https://img.shields.io/badge/Mongoose-880000?style=flat-square&amp;logo=mongoose&amp;logoColor=white" alt="" />
  <img src="https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&amp;logo=typeorm&amp;logoColor=white" alt="" />
</p>

### Frontend and state management

React, Next.js, Vite, Zustand, TanStack Query, HTML, CSS, Tailwind CSS, Bootstrap, Sass.

<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,vite,html,css,tailwind,bootstrap,sass&amp;perline=6" alt="" />
  <img src="https://img.shields.io/badge/TanStack%20Query-FF4154?style=flat-square&amp;logo=reactquery&amp;logoColor=white" alt="" />
</p>

### Testing and delivery

Jest, Supertest, Postman, Docker, Kubernetes, Jenkins, GitHub Actions, Git, Bitbucket, Linux.

<p>
  <img src="https://skillicons.dev/icons?i=jest,postman,docker,kubernetes,jenkins,githubactions,git,bitbucket,linux&amp;perline=6" alt="" />
</p>

### Programming languages

TypeScript, JavaScript, Python, C++.

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,cpp&amp;perline=6" alt="" />
</p>

### Application security

OWASP Top 10, web application penetration testing, API hardening, input validation, authentication and authorization, and network security fundamentals.

<p>
  <img src="https://img.shields.io/badge/OWASP-20232A?style=flat-square&amp;logo=owasp&amp;logoColor=white" alt="" />
</p>

## Selected projects

- **[NestJS e-commerce API](https://github.com/yous0001/nest-ecommerce)** — NestJS and MongoDB backend with JWT authentication, Swagger tooling, request validation, and a Jest and Supertest test setup.
- **[Reciplore](https://github.com/yous0001/Reciplore-frontend)** — React and Vite frontend with route-level code splitting, session handling, and cart and favorites integration.
- **[Edrakna landing page](https://github.com/yous0001/Edrakna-landing)** — TypeScript and React site built with Vite and React Router.

## Architecture and security

<details>
<summary>Example full-stack architecture</summary>

```mermaid
flowchart LR
    UI["React / Next.js client"] -->|"REST or GraphQL"| API["NestJS / Express API"]
    UI <-->|"Realtime events"| RT["Socket.IO"]
    API --> DB["MongoDB or PostgreSQL"]
    API --> CACHE["Redis cache"]
    API --> RT
```

</details>

<details>
<summary>Request validation and authorization</summary>

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant V as Validation and access control
    participant D as Data store
    C->>A: Send HTTPS request
    A->>V: Validate input and check permissions
    V-->>A: Return decision
    alt Invalid input or insufficient permissions
        A-->>C: Return appropriate 4xx response
    else Valid and authorized
        A->>D: Run permitted operation
        D-->>A: Return result
        A-->>C: Return response
    end
```

</details>

<details>
<summary>How I approach threat modeling</summary>

```mermaid
flowchart LR
    A["Map assets and trust boundaries"] --> B["Identify likely threats"]
    B --> C["Prioritize mitigations"]
    C --> D["Verify fixes with regression tests"]
    D --> E["Revisit when the design changes"]
    E --> A
```

</details>

## GitHub activity

[View my contribution calendar](https://github.com/yous0001?tab=overview)

<p align="center">
  <img src="./github-snake.svg" width="100%" alt="Animated snake moving through my GitHub contribution calendar" />
</p>

<p align="center">
  <img src="https://readme-stats-fast.vercel.app/api?username=yous0001&amp;show_icons=true&amp;theme=github_dark&amp;hide_border=true&amp;border_radius=12" alt="GitHub contribution statistics for yous0001" />
  <img src="https://readme-stats-fast.vercel.app/api/top-langs/?username=yous0001&amp;layout=compact&amp;theme=github_dark&amp;hide_border=true&amp;border_radius=12" alt="Most-used languages in my public repositories" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yous0001&amp;theme=github_dark" alt="GitHub activity over time for yous0001" />
</p>
