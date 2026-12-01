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

## Tech stack

- **Backend** — Node.js, NestJS, Express, Bun, Socket.IO, REST, GraphQL
- **Data** — MongoDB, PostgreSQL, MySQL, Redis, Mongoose, Sequelize, TypeORM, Prisma
- **Frontend** — React, Next.js, TypeScript, JavaScript, HTML, CSS, Tailwind CSS, Bootstrap, Sass
- **Delivery and testing** — Docker, Kubernetes, Jenkins, Bitbucket, Git, GitHub, Linux, Postman, Jest
- **Other languages** — Python, C++

<p align="center">
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,ts,mongodb,postgres,redis,react,nextjs,docker&amp;perline=5" alt="" />
</p>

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

## GitHub activity

[View my contribution calendar](https://github.com/yous0001?tab=overview)

<p align="center">
  <img src="./github-snake.svg" width="100%" alt="Animated snake moving through my GitHub contribution calendar" />
</p>

<p align="center">
  <img src="https://readme-stats-fast.vercel.app/api?username=yous0001&amp;show_icons=true&amp;theme=github_dark&amp;hide_border=true&amp;border_radius=12" alt="GitHub contribution statistics for yous0001" />
  <img src="https://readme-stats-fast.vercel.app/api/top-langs/?username=yous0001&amp;layout=compact&amp;theme=github_dark&amp;hide_border=true&amp;border_radius=12" alt="Most-used languages in my public repositories" />
</p>
