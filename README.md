<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:1a1b27,50:7aa2f7,100:bb9af7&amp;height=110&amp;section=header" width="100%" alt="" />
</p>

<p align="center">
  <img src="https://github.com/yous0001.png?size=224" width="112" height="112" alt="" />
</p>

<h1 align="center">Yousef Emad Mikhail</h1>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://capsule-render.vercel.app/api?type=transparent&amp;height=54&amp;text=Backend%20APIs%20%26%20Web%20Security&amp;fontSize=19&amp;fontColor=7C3AED" />
    <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;weight=600&amp;size=19&amp;duration=2800&amp;pause=1000&amp;color=7C3AED&amp;center=true&amp;vCenter=true&amp;width=470&amp;height=54&amp;lines=Backend%20APIs%20with%20Node.js%20and%20NestJS;MERN%20apps%20and%20real-time%20features;Web%20app%20security%20and%20API%20hardening" width="470" height="54" alt="Backend APIs with Node.js and NestJS, MERN apps and real-time features, web application security and API hardening" />
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yousefemadmikhail"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="Connect on LinkedIn"/></a>
  <a href="https://yousefemad.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" alt="Visit my portfolio"/></a>
  <a href="mailto:mad33833@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email me"/></a>
  <a href="https://github.com/yous0001?tab=repositories"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Browse my GitHub repositories"/></a>
</p>

I build APIs, real-time features, and dashboards with the MERN stack. I’m interested in scalable backend architecture, web application penetration testing, and using OWASP guidance to make APIs safer through input validation, access controls, and secure defaults.

## Skills and tools

### Backend and APIs

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=nodejs,nestjs,expressjs,bun,api,graphql,socketio,swagger&amp;perline=6" alt="" />
</p>

Node.js, NestJS, Express, Bun, REST, GraphQL, Socket.IO, Swagger / OpenAPI.

### Databases and ORMs

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=mongodb,postgresql,mysql,redis,mongoose,sequelize,typeorm,prisma&amp;perline=6" alt="" />
</p>

MongoDB, PostgreSQL, MySQL, Redis, Mongoose, Sequelize, TypeORM, Prisma.

### Frontend and state

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=react,nextjs,vite,zustand,tanstack,html,css,tailwindcss,bootstrap,sass&amp;perline=6" alt="" />
</p>

React, Next.js, Vite, Zustand, TanStack Query, HTML, CSS, Tailwind CSS, Bootstrap, Sass.

### Programming languages

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=typescript,javascript,python,cpp&amp;perline=6" alt="" />
</p>

TypeScript, JavaScript, Python, C++.

### Testing and API tools

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=jest,postman&amp;perline=6" alt="" />
  <img src="./assets/skills/supertest.svg" width="48" height="48" alt="" />
</p>

Jest, Supertest, Postman.

### DevOps and version control

<p>
  <img src="https://go-skill-icons.vercel.app/api/icons?i=docker,kubernetes,jenkins,githubactions,git,bitbucket,linux&amp;perline=6" alt="" />
</p>

Docker, Kubernetes, Jenkins, GitHub Actions, Git, Bitbucket, Linux.

### Application security

<p>
  <img src="./assets/skills/security.svg" width="329" height="48" alt="" />
</p>

OWASP Top 10, web application penetration testing, API hardening, input and request validation, authentication and authorization, and network security fundamentals.

## Selected projects

- **[Bill My Plate](https://yousefemad.vercel.app/project/bill-my-plate)** — NestJS backend for site operations, event reporting, and real-time notifications.
- **[Reciplore](https://yousefemad.vercel.app/project/2)** — React and Vite frontend with route-level code splitting, session handling, and cart and favorites integration.
- **[Edrakna landing page](https://yousefemad.vercel.app/project/edrakna)** — TypeScript and React site built with Vite and React Router.

---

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

---

[View my contribution calendar](https://github.com/yous0001?tab=overview)

<p align="center">
  <img src="./github-snake.svg" width="100%" alt="Animated snake moving through my GitHub contribution calendar" />
</p>

<details>
<summary>Contribution graph and stats</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=yous0001&amp;days=31&amp;custom_title=Daily%20contributions%20over%20the%20last%2031%20days&amp;height=300&amp;radius=10&amp;bg_color=161b22&amp;border_color=30363d&amp;color=e6edf3&amp;title_color=c4b5fd&amp;line=c4b5fd&amp;point=ddd6fe&amp;area=true&amp;area_color=c4b5fd" />
    <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=yous0001&amp;days=31&amp;custom_title=Daily%20contributions%20over%20the%20last%2031%20days&amp;height=300&amp;radius=10&amp;bg_color=f6f8fa&amp;border_color=d0d7de&amp;color=24292f&amp;title_color=6d28d9&amp;line=6d28d9&amp;point=5b21b6&amp;area=true&amp;area_color=6d28d9" width="780" alt="Line graph of daily GitHub contributions for yous0001 over the last 31 days" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=yous0001&amp;card_width=780&amp;card_height=174&amp;border_radius=10&amp;background=161b22&amp;border=30363d&amp;stroke=30363d&amp;ring=c4b5fd&amp;fire=c4b5fd&amp;currStreakLabel=c4b5fd&amp;currStreakNum=e6edf3&amp;sideNums=e6edf3&amp;sideLabels=e6edf3&amp;dates=aab4c0&amp;disable_animations=true" />
    <img src="https://streak-stats.demolab.com/?user=yous0001&amp;card_width=780&amp;card_height=174&amp;border_radius=10&amp;background=f6f8fa&amp;border=d0d7de&amp;stroke=d0d7de&amp;ring=6d28d9&amp;fire=6d28d9&amp;currStreakLabel=6d28d9&amp;currStreakNum=24292f&amp;sideNums=24292f&amp;sideLabels=24292f&amp;dates=57606a&amp;disable_animations=true" width="780" alt="GitHub streak for yous0001 showing total contributions, current streak, and longest streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-stats-fast.vercel.app/api?username=yous0001&amp;show_icons=true&amp;custom_title=GitHub%20Statistics&amp;card_width=437&amp;border_radius=10&amp;bg_color=161b22&amp;border_color=30363d&amp;title_color=c4b5fd&amp;icon_color=c4b5fd&amp;text_color=e6edf3&amp;disable_animations=true" />
    <img src="https://readme-stats-fast.vercel.app/api?username=yous0001&amp;show_icons=true&amp;custom_title=GitHub%20Statistics&amp;card_width=437&amp;border_radius=10&amp;bg_color=f6f8fa&amp;border_color=d0d7de&amp;title_color=6d28d9&amp;icon_color=6d28d9&amp;text_color=24292f&amp;disable_animations=true" width="437" alt="GitHub statistics for yous0001" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-stats-fast.vercel.app/api/top-langs/?username=yous0001&amp;layout=compact&amp;langs_count=8&amp;card_width=335&amp;border_radius=10&amp;bg_color=161b22&amp;border_color=30363d&amp;title_color=c4b5fd&amp;icon_color=c4b5fd&amp;text_color=e6edf3&amp;disable_animations=true" />
    <img src="https://readme-stats-fast.vercel.app/api/top-langs/?username=yous0001&amp;layout=compact&amp;langs_count=8&amp;card_width=335&amp;border_radius=10&amp;bg_color=f6f8fa&amp;border_color=d0d7de&amp;title_color=6d28d9&amp;icon_color=6d28d9&amp;text_color=24292f&amp;disable_animations=true" width="335" alt="Most-used languages in my public repositories" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yous0001&amp;theme=github_dark" />
    <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yous0001&amp;theme=github" width="780" alt="GitHub contribution activity over time for yous0001" />
  </picture>
</p>

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:bb9af7,50:7aa2f7,100:1a1b27&amp;height=80&amp;section=footer" width="100%" alt="" />
</p>
