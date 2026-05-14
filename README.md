<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:7aa2f7,100:bb9af7&height=190&section=header&text=Yousef%20Emad%20Mikhail&fontSize=36&fontAlignY=36&desc=Backend%20%E2%80%A2%20Node.js%20%E2%80%A2%20NestJS%20%E2%80%A2%20Web%20Security&descAlignY=54&descSize=17&animation=twinkling" alt="header" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=3000&pause=800&color=7AA2F7&center=true&vCenter=true&multiline=true&width=920&height=100&lines=Backend-focused+Node.js+developer+%7C+NestJS+%2F+Express;MERN+stack+%7C+production-ready+APIs+%26+integrations;Web+penetration+testing+%26+secure-engineering+mindset" alt="typing intro" />

<br/>

<a href="https://github.com/yous0001"><img src="https://komarev.com/ghpvc/?username=yous0001&label=Profile%20views&color=7aa2f7&style=for-the-badge" alt="profile views"/></a>
<a href="https://github.com/yous0001?tab=followers"><img src="https://img.shields.io/github/followers/yous0001?color=bb9af7&label=Followers&logo=github&style=for-the-badge" alt="followers"/></a>
<a href="https://github.com/yous0001?tab=repositories"><img src="https://img.shields.io/badge/Repositories-1a1b27?style=for-the-badge&logo=github&logoColor=7aa2f7" alt="repos"/></a>
</div>

<br/>

<table align="center">
<tr>
<td width="46%" valign="top" align="center">

<img src="https://github.com/yous0001.png" width="240" alt="Yousef Emad Mikhail — GitHub avatar"/>

<p align="center"><sub>Scalable backends · hardened APIs · security-aware delivery</sub></p>

<img src="./github-snake.svg" alt="Contribution snake animation" width="96%"/>

<p align="center"><sub>The snake redraws nightly via Actions — run <code>workflow_dispatch</code> once after enabling Actions.</sub></p>

</td>
<td width="54%" valign="middle" align="left">

### Highlights

<table>
<tr>
<td width="96" valign="middle" align="center">
<img src="https://skillicons.dev/icons?i=react&theme=dark&perline=1" height="36" alt="React"/>
<img src="https://skillicons.dev/icons?i=nodejs&theme=dark&perline=1" height="36" alt="Node"/>
</td>
<td valign="middle">Growing <b>React</b>, <b>Node</b>, <b>modern backend patterns</b>, <b>OWASP Top 10</b>, and scalable service design</td>
</tr>
<tr><td colspan="2"><br/></td></tr>
<tr>
<td align="center" valign="middle">
<img src="https://skillicons.dev/icons?i=nextjs&theme=dark&perline=1" height="36" alt="Next"/>
<img src="https://skillicons.dev/icons?i=express&theme=dark&perline=1" height="36" alt="Express"/>
</td>
<td valign="middle">Ship end-to-end with the <b>MERN stack</b>: APIs, realtime features, dashboards, ops-minded delivery</td>
</tr>
<tr><td colspan="2"><br/></td></tr>
<tr>
<td align="center" valign="middle"><img src="https://img.shields.io/badge/OWASP-black?style=flat-square&logo=owasp&logoColor=white" height="32" alt="OWASP"/></td>
<td valign="middle">Passion for <b>pentesting workflows</b>, bug hunting, and <b>secure defaults</b> across the codebase</td>
</tr>
</table>

<br/>

### Quick links

<table>
<tbody>
<tr>
<td align="center"><img src="https://skillicons.dev/icons?i=github&theme=dark&perline=1" height="36" alt="GitHub"/></td>
<td><b><a href="https://github.com/yous0001">github.com/yous0001</a></b> — projects & OSS</td>
</tr>
<tr>
<td align="center"><img src="https://skillicons.dev/icons?i=vercel&theme=dark&perline=1" height="36" alt="Vercel"/></td>
<td><b><a href="https://yousefemad.vercel.app">yousefemad.vercel.app</a></b> — portfolio</td>
</tr>
<tr>
<td align="center"><img src="https://img.shields.io/badge/email-EA4335?style=flat-square&logo=gmail&logoColor=white" height="28" alt="Email"/></td>
<td><b>mad33833@gmail.com</b></td>
</tr>
</tbody>
</table>
</td>
</tr>
</table>

<br/>

<div align="center">

### Connect

<a href="https://www.linkedin.com/in/yousefemadmikhail" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://yousefemad.vercel.app" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="mailto:mad33833@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/yous0001" target="_blank" rel="noreferrer"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

<img src="https://capsule-render.vercel.app/api?type=rect&color=7aa2f7,bb9af7&height=3&section=footer&descSize=8" alt="divider" width="88%"/>

</div>

<br/>

## Architecture & security snapshot

*Interactive diagrams render on GitHub — scroll to preview how I typically structure systems and reasoning.*

<details open>
<summary><b> Typical full-stack slice (APIs ↔ clients ↔ data)</b></summary>

```mermaid
flowchart TB
 subgraph FE["Frontend and edge"]
  R["React / Next.js dashboards"]
 end
 subgraph API["Services and realtime"]
  N["NestJS and Express APIs"]
  S["Socket.IO channels"]
 end
 subgraph DATA["Persistence and cache"]
  M["MongoDB primary"]
  P["PostgreSQL / MySQL"]
  RD["Redis"]
 end
 subgraph OPS["Shipping and posture"]
  DKR["Docker and K8s"]
  CI["Jenkins pipelines"]
 end
 FE -->|"REST · GraphQL"| N
 N --> S
 N --> M
 N --> P
 N --> RD
 N --> DKR
 N --> CI
```

</details>

<details>
<summary><b> Lifecycle of an HTTP request — validation and defense in depth</b></summary>

```mermaid
sequenceDiagram
    autonumber
    participant C as Browser SPA
    participant G as Reverse proxy LB
    participant A as NestJS Express
    participant V as Validation RBAC
    participant Q as DB Redis
    participant T as Logging Jest
    C->>G: HTTPS request plus headers
    G->>A: Routed traffic
    A->>V: Normalize input and authorize
    alt invalid payload
        V-->>A: Reject hardened response
    end
    V->>Q: Persist or cache least privilege
    Q-->>A: Result set or cache hit
    A->>T: Record audits and signals
    A-->>G: Typed response headers
    G-->>C: Body cookies policies
```

</details>

<details>
<summary><b> Typical engineering focus blend (illustrative — not telemetry)</b></summary>

```mermaid
pie title Typical engineering effort mix illustrative
    "Backend APIs services": 40
    "Security reviews fixes": 25
    "React Next dashboards": 20
    "DevOps CI CD reliability": 15
```

</details>

<details>
<summary><b> Threat modeling loop I keep repeating</b></summary>

```mermaid
graph LR
  A["Enumerate assets and trust boundaries"]
  --> B["Threat model STRIDE-lite"]
  --> C["Automate scans and manual OWASP hunts"]
  C --> D["Patch validate retest via Jest and integrations"]
  D --> E["Secure PR templates rollout"]
  E --> A
```

</details>

<br/>

<div align="center">

## Badge wall — toolchain

<sub>Stacks you will see repeatedly in repos and infra discussions</sub>

<br/>

<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"/>
<img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/>
<img src="https://img.shields.io/badge/Express.js-404040?style=for-the-badge&logo=express&logoColor=white" alt="Express"/>
<img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket.IO"/>
<img src="https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white" alt="Bun"/>
<img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white" alt="GraphQL"/>

<br/><br/>

<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis"/>

<br/><br/>

<img src="https://img.shields.io/badge/Mongoose-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="Mongoose"/>
<img src="https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white" alt="Sequelize"/>
<img src="https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=white" alt="TypeORM"/>
<img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma"/>

<br/><br/>

<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
<img src="https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap"/>
<img src="https://img.shields.io/badge/Sass-CC6699?style=for-the-badge&logo=sass&logoColor=white" alt="Sass"/>

<br/><br/>

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="Jenkins"/>
<img src="https://img.shields.io/badge/Bitbucket-0052CC?style=for-the-badge&logo=bitbucket&logoColor=white" alt="Bitbucket"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux"/>
<img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman"/>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>

<br/><br/>

<img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
<img src="https://img.shields.io/badge/OWASP-000000?style=for-the-badge&logo=owasp&logoColor=white" alt="OWASP"/>

<img src="https://capsule-render.vercel.app/api?type=rect&color=30363d&height=2&section=footer" alt="" width="90%"/>

## Icon matrix — Skillicons overview

<sub>Grouped composite tiles rendered by <code>skillicons.dev</code> — aligns with repos and CV keywords</sub>

<br/>

<table align="center">
<tr>
<th>Runtime & APIs</th>
<th>Databases · ORMs</th>
<th>UI layer</th>
</tr>
<tr>
<td valign="top" align="center"><img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,socketio,bun,graphql,jest,postman&theme=dark&perline=4" alt="Backend"/></td>
<td valign="top" align="center"><img src="https://skillicons.dev/icons?i=mongodb,postgres,mysql,redis,sequelize,prisma&theme=dark&perline=3" alt="Data"/></td>
<td valign="top" align="center"><img src="https://skillicons.dev/icons?i=nextjs,react,bootstrap,tailwind,sass,html,css&theme=dark&perline=4" alt="Frontend"/></td>
</tr>
<tr>
<th colspan="3">Dev lifecycle & languages</th>
</tr>
<tr>
<td colspan="3" align="center">
<img src="https://skillicons.dev/icons?i=docker,kubernetes,jenkins,bitbucket,git,github,linux&theme=dark&perline=12" alt="Ops"/>
&nbsp;&nbsp;
<img src="https://skillicons.dev/icons?i=js,ts,python,cpp&theme=dark&perline=8" alt="Languages"/>
</td>
</tr>
</table>

</div>

<details>
<summary><b>Full textual skills checklist</b> (same wording as legacy profile)</summary>

- **Primary backend:** Node.js, NestJS, Express.js, Socket.IO, Bun, REST APIs, GraphQL  
- **Databases & ORMs:** MongoDB (main), PostgreSQL, MySQL, Redis, Mongoose, Sequelize, TypeORM, Prisma  
- **Frontend:** React, Next.js (full‑stack & dashboards), JavaScript (ES6+), TypeScript, HTML5, CSS3, Bootstrap, Tailwind CSS, Sass  
- **DevOps & tools:** Docker, Kubernetes, Jenkins, Bitbucket, Git, GitHub, Postman, Linux  
- **Testing:** Jest  
- **Programming languages:** JavaScript, TypeScript, Python, C++  
- **Security & pentesting:** Web application penetration testing, OWASP Top 10, API security, input validation & hardening, basic network and infrastructure security concepts  

</details>

<br/>

---

<br/>

<div align="center">

## Activity & contribution radar

<img src="https://github-readme-activity-graph.vercel.app/graph?username=yous0001&theme=github-compact&color=58a6ff&line=7aa2f7&point=c9d1d9&hide_border=true&area=true" alt="Contribution activity graph" width="98%"/>

<br/><br/>

## Analytics board

<img src="https://readme-stats-fast.vercel.app/api?username=yous0001&show_icons=true&theme=github_dark&hide_border=true&border_radius=12" alt="GitHub stats" height="165"/>
<img src="https://readme-stats-fast.vercel.app/api/top-langs/?username=yous0001&layout=compact&theme=github_dark&hide_border=true&border_radius=12" alt="Top languages" height="165"/>
<img src="https://streak-stats.demolab.com/?user=yous0001&theme=github-dark&hide_border=true&border_radius=12&date_format=j%20M%5B%20Y%5D" alt="Streak stats" height="165"/>

<br/><br/>

<img src="https://github-profile-trophy.vercel.app/?username=yous0001&theme=onedark&no-frame=false&margin-w=10&margin-h=10&column=7" alt="GitHub trophies" width="96%"/>

<br/><br/>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=yous0001&theme=github_dark" alt="Profile details" width="96%"/>

<br/><br/>

<img src="https://github-stats-alpha.vercel.app/api?username=yous0001&cc=0d1117&tc=58a6ff&ic=ffffff&bc=30363d" alt="GitHub rank"/>

<sub>Embedded cards rely on third-party uptime — refresh caching can lag a few minutes.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:bb9af7,50:7aa2f7,100:1a1b27&height=110&section=footer&animation=twinkling" alt="footer" width="100%"/>

</div>
