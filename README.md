<p align="center">
  <img src="./assets/header.jpg" alt="Rainy night pixel art window banner" width="100%" />
</p>

# Hi, I'm Trọng Nghĩa 👋

**Final-year Computer Science Student @ HCMUT (BKU) · Backend & Full-stack Developer**

[Portfolio](https://nghiaut.github.io/my-portfolio/) · [LinkedIn](https://www.linkedin.com/in/tr%E1%BA%A7n-ngh%C4%A9a-23ba28339/) · [Email](mailto:nghia.trantrong0905@gmail.com)

---

## About Me

- 🎓 Final-year **Computer Science** student at **Ho Chi Minh City University of Technology (HCMUT - BKU)**
- 💼 Former **Software Engineering Intern** at **NUS Technology**
- ⚙️ Focused on **Backend Engineering** — building reliable APIs, transactional workflows, concurrency-safe systems, and async job pipelines
- 🌐 **TOEIC 955 (L&R)** — comfortable working with English technical documentation and engineering teams

## Tech Stack

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Backend & Databases**

![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![React Query](https://img.shields.io/badge/React%20Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)

**DevOps & Observability**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

## Featured Projects

### Ticket Booking API — High-Concurrency Event Ticketing Backend

[Source Code](https://github.com/NghiaUT/TicketBooking-Java) · [Swagger UI](https://ticketbooking-java.onrender.com/swagger-ui/index.html) *(may take ~30s to wake up on free tier)*

Event ticketing backend engineered to handle flash-sale seat reservations without double-booking, supporting multi-role access, payment webhooks, and real-time seat updates.

- **Concurrency control:** Prevented double-booking via PostgreSQL atomic Compare-and-Swap (`UPDATE ... WHERE status = 'AVAILABLE'`) paired with a scheduled safety-net job that releases expired held seats after 5 minutes.
- **Real-time & Payments:** Broadcast live seat availability over **WebSocket STOMP** and implemented extensible Strategy/Factory payment flows (VNPay, Mock) with async IPN webhook handling.
- **Security & Cloud:** Built stateless **JWT** auth with DB-backed refresh token rotation, RBAC (`CUSTOMER`, `ORGANIZER`), and **AWS S3** media uploads.
- **Observability & Deployment:** Instrumented latency metrics (`p50`/`p95`/`p99`) with **Micrometer, Prometheus, and Grafana**, documented with **OpenAPI 3.0**, and deployed via **Docker** on Render.

**Tech stack:** Java 21 · Spring Boot · PostgreSQL · Spring Security (JWT) · WebSocket STOMP · AWS S3 · Prometheus · Grafana · Docker

---

### Fotobook — Full-stack Photo Sharing Platform

[Source Code](https://github.com/NghiaUT/NUS-Final-App) · [Live Demo](https://nus-final-app.vercel.app) · [Video Demo](https://youtu.be/VR6SAapPzCo)

Capstone project for a software engineering internship at **NUS Technology**. Built from a Figma design as a TypeScript **monorepo** to keep types and workflows consistent across frontend and backend.

- **Data integrity:** Wrapped multi-step photo uploads in **Prisma Transactions** to roll back cleanly on network or validation failures instead of leaving orphaned DB records.
- **Concurrency:** Resolved a **race condition** during rapid consecutive uploads to prevent duplicate or lost records.
- **Async job queues:** Decoupled verification emails (Nodemailer / Resend) and image processing from the request/response cycle using **Redis + BullMQ**.
- **Auth & Uploads:** Implemented **JWT** authentication and **Multer** media upload handling.

**Tech stack:** TypeScript · Node.js · Express · Prisma ORM · PostgreSQL · Redis · BullMQ · React 19 · Vite · TailwindCSS · React Query

---

### EventPass — Event Ticketing & QR Check-in Platform

[Frontend Repo](https://github.com/NghiaUT/EventPass_Frontend) · [Live Demo](https://qldapm-front-end.vercel.app/)

Scrum-based event ticketing platform supporting **dynamic QR code check-in** and social login via **Google and Facebook**.

- **Business Analysis:** Gathered requirements and mapped booking and check-in business flows during early sprints.
- **Engineering:** Transitioned into development in later sprints to ship backlog features, OAuth login integration, and a responsive React UX tailored for fast feedback during live-event QR check-in.

**Tech stack:** React · Vite · TailwindCSS

---

More projects and coursework (DBMS experiments, NestJS, CourseCamp) are available on my [Portfolio](https://nghiaut.github.io/my-portfolio/) and [GitHub Repositories](https://github.com/NghiaUT?tab=repositories).
