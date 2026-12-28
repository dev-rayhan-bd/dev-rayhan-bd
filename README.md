<a href="https://portfolio-frontend-lemon-alpha.vercel.app">
  <img src="./assets/hero.svg" width="100%" alt="MD Rayhan Shorker, Full Stack Developer. Backend architecture, DevOps and AI.">
</a>

<p align="center">
  <a href="https://portfolio-frontend-lemon-alpha.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2563eb?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/rayhan-shorker-6205192b3"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0b1a33?style=for-the-badge"></a>
  <a href="mailto:raihanshorker56@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-0b1a33?style=for-the-badge"></a>
</p>

I design and build backends for marketplaces, real-time apps and learning platforms, then deploy and run them on AWS. I work as a Full Stack Developer at **Sparktech Agency** in Dhaka, Bangladesh, where I started on the frontend team.

- **Architecture:** modular TypeScript backends with clear domain boundaries and role-based access
- **Payments:** Stripe checkout, subscriptions and payouts, with webhooks that never process the same event twice
- **Real time:** chat, live tracking and timed exams over Socket.IO
- **DevOps:** Docker on AWS EC2 behind Nginx and Cloudflare, deployed with GitHub Actions
- **AI:** GPT-4o and Llama 3.3 features that return structured, validated JSON

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### K10 Football

Talent, scouting and academy platform. Rates players from 36 match events, runs paid tournaments with live standings, and splits payments with Stripe Connect.

<sub>Next.js, Node.js, MongoDB, Redis, BullMQ, Docker, AWS</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/6b2ff607704ebb8e6ec3e33a)** &nbsp;·&nbsp; **[Live site](https://dev.k10football.com/)**

</td>
<td width="50%" valign="top">

### WePlan

Multi-vendor event marketplace. Customers post a budget, vendors send quotes, and both sides negotiate with a full offer history.

<sub>Node.js, MongoDB, Socket.IO, Firebase, Twilio, AWS S3</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/6b2ff607704ebb8e6ec3e338)** &nbsp;·&nbsp; **[Live site](https://weplan.com.pk)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### VitaKinetic

Fitness marketplace for trainers and gyms, with one-time and recurring billing, trainer payouts and location-based search.

<sub>Node.js, Prisma, MongoDB, Stripe Connect, Socket.IO</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/6b2ff607704ebb8e6ec3e334)** &nbsp;·&nbsp; **[Live site](https://vitakinetic.com/)**

</td>
<td width="50%" valign="top">

### El-Afrik

Restaurant ordering, catering and loyalty. A verified webhook confirms each payment, updates stock and awards points.

<sub>Node.js, MongoDB, Stripe, AWS EC2, Nginx, GitHub Actions</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/69f62ec41ff62c70da96b0cd)** &nbsp;·&nbsp; **[Live site](https://el-afrik.vercel.app)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Dental-Logistics

Delivery and rider app. Sends each request to riders nearby and shows their live location until drop-off.

<sub>Node.js, MongoDB geospatial queries, Socket.IO, Firebase</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/69f62fa61ff62c70da96b0e2)**

</td>
<td width="50%" valign="top">

### Code Lumina

AI code security auditor. Finds vulnerabilities with Llama 3.3, then measures its own accuracy, precision, recall and F1 score.

<sub>Next.js, Node.js, Groq SDK, MongoDB, Recharts</sub>

**[Case study](https://portfolio-frontend-lemon-alpha.vercel.app/projects/69f6305fa4a101d801075cf2)** &nbsp;·&nbsp; **[Live site](https://code-lumina-frontend.vercel.app/)**

</td>
</tr>
</table>

More case studies are on [my portfolio](https://portfolio-frontend-lemon-alpha.vercel.app/projects).

## How I put a system together

```mermaid
flowchart LR
    U([Web and mobile apps]) --> CF[Cloudflare]
    subgraph EC2[AWS EC2 with Docker]
        NG[Nginx] --> API[Node.js API and Socket.IO]
        API --> R[(Redis)]
        R --> W[BullMQ workers]
    end
    CF --> NG
    API --> DB[(MongoDB)]
    W --> DB
    W --> S3[(AWS S3)]
    ST[Stripe webhooks] --> CF
    GH[GitHub Actions] -. deploys .-> EC2
```

## Skills

**Architecture:** system design, modular monoliths, multi-tenant systems, event-driven webhooks, queue-based processing, caching, database and API design

**Backend**

<p>
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0b1a33?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-0b1a33?style=for-the-badge&logo=typescript&logoColor=3178C6">
  <img alt="Express" src="https://img.shields.io/badge/Express-0b1a33?style=for-the-badge&logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-0b1a33?style=for-the-badge&logo=mongodb&logoColor=47A248">
  <img alt="Mongoose" src="https://img.shields.io/badge/Mongoose-0b1a33?style=for-the-badge&logo=mongoose&logoColor=F04D35">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-0b1a33?style=for-the-badge&logo=postgresql&logoColor=699ECA">
  <img alt="Prisma" src="https://img.shields.io/badge/Prisma-0b1a33?style=for-the-badge&logo=prisma&logoColor=white">
  <img alt="Drizzle" src="https://img.shields.io/badge/Drizzle-0b1a33?style=for-the-badge&logo=drizzle&logoColor=C5F74F">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-0b1a33?style=for-the-badge&logo=redis&logoColor=FF4438">
  <img alt="BullMQ" src="https://img.shields.io/badge/BullMQ-0b1a33?style=for-the-badge">
  <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-0b1a33?style=for-the-badge&logo=socketdotio&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-0b1a33?style=for-the-badge&logo=stripe&logoColor=8B85FF">
  <img alt="Zod" src="https://img.shields.io/badge/Zod-0b1a33?style=for-the-badge&logo=zod&logoColor=6E9FFF">
</p>

**DevOps**

<p>
  <img alt="AWS EC2" src="https://img.shields.io/badge/AWS%20EC2-0b1a33?style=for-the-badge">
  <img alt="AWS S3" src="https://img.shields.io/badge/AWS%20S3-0b1a33?style=for-the-badge">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0b1a33?style=for-the-badge&logo=docker&logoColor=2496ED">
  <img alt="Nginx" src="https://img.shields.io/badge/Nginx-0b1a33?style=for-the-badge&logo=nginx&logoColor=2BC46A">
  <img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-0b1a33?style=for-the-badge&logo=cloudflare&logoColor=F38020">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-0b1a33?style=for-the-badge&logo=githubactions&logoColor=2088FF">
  <img alt="Ubuntu" src="https://img.shields.io/badge/Ubuntu-0b1a33?style=for-the-badge&logo=ubuntu&logoColor=E95420">
  <img alt="PM2" src="https://img.shields.io/badge/PM2-0b1a33?style=for-the-badge&logo=pm2&logoColor=8A80FF">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-0b1a33?style=for-the-badge&logo=vercel&logoColor=white">
</p>

**AI**

<p>
  <img alt="OpenAI API" src="https://img.shields.io/badge/OpenAI%20API-0b1a33?style=for-the-badge">
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-0b1a33?style=for-the-badge&logo=langchain&logoColor=7FC8FF">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-0b1a33?style=for-the-badge">
  <img alt="Vector databases" src="https://img.shields.io/badge/Vector%20databases-0b1a33?style=for-the-badge">
  <img alt="Prompt engineering" src="https://img.shields.io/badge/Prompt%20engineering-0b1a33?style=for-the-badge">
</p>

**Frontend**

<p>
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-0b1a33?style=for-the-badge&logo=nextdotjs&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-0b1a33?style=for-the-badge&logo=react&logoColor=61DAFB">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0b1a33?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4">
  <img alt="Redux" src="https://img.shields.io/badge/Redux-0b1a33?style=for-the-badge&logo=redux&logoColor=A78BFA">
  <img alt="TanStack Query" src="https://img.shields.io/badge/TanStack%20Query-0b1a33?style=for-the-badge&logo=reactquery&logoColor=FF4154">
  <img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn%2Fui-0b1a33?style=for-the-badge&logo=shadcnui&logoColor=white">
</p>

**Tools**

<p>
  <img alt="Jest" src="https://img.shields.io/badge/Jest-0b1a33?style=for-the-badge&logo=jest&logoColor=E0526F">
  <img alt="Swagger" src="https://img.shields.io/badge/Swagger-0b1a33?style=for-the-badge&logo=swagger&logoColor=85EA2D">
  <img alt="Postman" src="https://img.shields.io/badge/Postman-0b1a33?style=for-the-badge&logo=postman&logoColor=FF6C37">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-0b1a33?style=for-the-badge&logo=firebase&logoColor=FFCA28">
</p>

## Education

Graduated from City University with a B.Sc. in Computer Science and Engineering.
