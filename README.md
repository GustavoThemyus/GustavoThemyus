# Gustavo Themyus

### Full-stack developer, João Pessoa, Brazil

I build complete applications, from the database and the API to the interface and the deploy. I work with React, Next.js, React Native, TypeScript, Node.js, Java and Spring Boot on top of PostgreSQL, with automated tests and continuous deployment, and I am looking for my first role as a junior developer (web or mobile).

Outside of code, I like Formula 1, cars and simulators.

- Portfolio: https://gustavothemyus.vercel.app/
- Resume (PDF): https://gustavothemyus.vercel.app/CV-GustavoThemyus.pdf

---

### Projects

- **[Vestiarium](https://github.com/GustavoThemyus/vestiarium)**: digital wardrobe PWA that helps decide what to wear. It started as a real problem of my girlfriend, who needed one outfit to work both for a cold, formal office and a hot, casual university, and it is now open to anyone. Full stack with Java 21, Spring Boot 4 and PostgreSQL on the back end, and Next.js 16, React 19 and TypeScript on the front end. [Live](https://vestiarium.vercel.app)
- **[Garage64](https://github.com/GustavoThemyus/garage64-mobile)**: car catalog and build configurator in React Native, Expo and TypeScript, with accounts and saved builds on Supabase, an AI assistant (Gemini) in a serverless function, and 482 automated checks running on GitHub Actions. [Live](https://garage64-mobile.vercel.app/)
- **[E-Commerce Full Stack](https://github.com/GustavoThemyus/e-commerce)**: online store with Next.js, Express and PostgreSQL, JWT with permission-based access, item-item recommendations and 136 back-end tests with 100% coverage. [Live](https://e-commerce-self-eight-74.vercel.app/)
- **[Apostolado NSN](https://github.com/GustavoThemyus/apostolado-nsn)**: production site on its own domain, running on a Cloudflare Worker, with a liturgical calendar engine computed in code and an admin panel where each edit becomes a Git commit. [Live](https://ansn.com.br/)
- **[Portfolio](https://gustavothemyus.vercel.app/)**: single-page portfolio in React, Vite and Tailwind. [Live](https://gustavothemyus.vercel.app/)

#### Featured: Vestiarium

> A wardrobe app born from a real user's problem: *"what do I wear tomorrow?"*

- **Looks by rules, with the reason shown**: suggestions respect dress code, thermal range (cold office vs. hot campus), a third layer, color combinations and pieces that have been sitting unused the longest. It also learns from accepted and refused suggestions and can take the weather forecast (Open-Meteo) into account.
- **Photos handled on the device**: background removal runs in the browser with the U²-Netp model (ONNX Runtime Web), so the photo is not sent to third parties for that. Photos are straightened, framed 4:5 and compressed to 300 KB.
- **Optional AI** (Gemini and FLUX.2 klein on Cloudflare Workers AI): fills in piece details from the photo, picks the look of the day, writes weekly reminders and redoes the photo as a catalog shot. It can be turned off and the user always confirms what it proposes.
- **Planning**: 30-day agenda, one look per day, with warnings for pieces that are unavailable (in the wash).
- **Product**: installable PWA, mobile-first, Portuguese and English, light and dark theme, accounts with JWT.
- **Engineering**: 128 back-end tests (JUnit and Testcontainers), 58 API routes, 20 tables and 17 Flyway migrations, 34 functional requirements and 26 business rules gathered with the actual user. Server start-up on the free tier went from 135 s to about 35 s using class data sharing and JVM tuning.

| Layer | Stack |
|---|---|
| Front end | TypeScript, Next.js 16 (App Router), React 19 with React Compiler, Tailwind CSS 4, TanStack Query, React Hook Form, Zod, Service Worker |
| Back end | Java 21, Spring Boot 4, Spring Security, JWT, Spring Data JPA, JDBC, Bean Validation, REST API |
| Database | PostgreSQL 16, Flyway |
| AI | ONNX Runtime Web (U²-Netp), Google Gemini, FLUX.2 klein (Cloudflare Workers AI) |
| Tests | JUnit, Testcontainers |
| Infra | Docker, Vercel (front), Render (API), Neon (database), GitHub Actions |

- App: https://vestiarium.vercel.app
- Code: https://github.com/GustavoThemyus/vestiarium

---

### Tech Stack & Tools

#### 🔹 Front-end and Mobile

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-1C1E24?style=for-the-badge&logo=expo&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

#### 🔹 Back-end and AI

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Cloudflare Workers AI](https://img.shields.io/badge/Workers_AI-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

#### 🔹 Databases

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

#### 🔹 Deploy and Tooling

![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-9B1C2E?style=for-the-badge&logo=testcontainers&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

### Status

<p>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/3-stats.svg" width="32%" alt="GitHub stats"/>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/1-repos-per-language.svg" width="32%" alt="Repositories per language"/>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/2-most-commit-language.svg" width="32%" alt="Most used languages by commits"/>
</p>

5 projects live · 482 automated checks in Garage64 · 136 back-end tests with 100% coverage in the E-Commerce · 128 back-end tests in Vestiarium

---

### Contact

- LinkedIn: https://www.linkedin.com/in/gustavothemyus/
- Email: gustavothemyusflima@gmail.com
- Portfolio: https://gustavothemyus.vercel.app/

Computer Science student at UNIPÊ (expected 2027).
