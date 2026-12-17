# Gustavo Themyus Freitas Lima

### Junior Developer — Java · Spring Boot · React · Next.js · Node.js · TypeScript

João Pessoa, Brazil

- Portfolio: https://gustavothemyus.vercel.app/
- Resume (PDF): https://gustavothemyus.vercel.app/CV-GustavoThemyus.pdf
- LinkedIn: https://www.linkedin.com/in/gustavothemyus/
- Email: gustavothemyusflima@gmail.com

---

### Summary

Third-year Computer Science student with professional experience in technical support. I build web and mobile applications in Java, Spring Boot, JavaScript and TypeScript using React, Next.js, React Native, Node.js and PostgreSQL, with public, version-controlled projects on GitHub, including a full-stack application with a Java and Spring Boot back end, a production site with continuous delivery and an app with an AI assistant.

Looking to work as a junior developer in web or mobile.

Outside of code, I like Formula 1, cars and simulators.

---

### Experience

**Technical Support Intern** · Tely, João Pessoa, Brazil · Mar 2026 – Nov 2026

- Handled an average of 30 support tickets per day on authentication, connectivity, ONT/ONU, routers, PON and IP addressing.
- Resolved 90% of tickets at first level without escalation, analyzing optical signal and reconfiguring equipment.

---

### Projects

#### [Vestiarium — Digital Wardrobe (PWA)](https://github.com/GustavoThemyus/vestiarium) · [Live](https://vestiarium.vercel.app)

- Full-stack application (Java 21, Spring Boot, PostgreSQL, Next.js, TypeScript) built from a real user's problem, from requirements gathering (34 functional requirements and 26 business rules) to deployment.
- Outfit-suggestion engine based on dress code, climate and color rules, with a 58-route REST API, Spring Security with JWT, 17 Flyway migrations and 128 automated back-end tests (JUnit and Testcontainers).
- AI on the device (ONNX Runtime Web) and in the cloud (Gemini, Cloudflare Workers AI) for cutout, registration and suggestions.
- Deployed on Vercel, Render and Neon (Docker, GitHub Actions), cutting server startup from 135 s to about 35 s.

#### [Apostolado NSN — Liturgical Guide in Production](https://github.com/GustavoThemyus/apostolado-nsn) · [Live](https://ansn.com.br/)

- Website of Apostolado Nossa Senhora das Neves, built and maintained in production with React, Vite and TypeScript, on its own domain and on a Cloudflare Worker, with automatic deployment on every push to the main branch.
- The 1962 liturgical calendar implemented as a computation engine rather than a lookup table: Easter computus, feast precedence and transfer rules, with seven test suites verifying fourteen years of calendar output.
- Admin panel behind Cloudflare Access, saving each text as a commit, with no database.

#### [Full-Stack E-Commerce Application](https://github.com/GustavoThemyus/e-commerce) · [Live](https://e-commerce-self-eight-74.vercel.app/)

- Online store in Next.js and Express with cart and checkout on PostgreSQL, live on Vercel, Render and Supabase.
- Back end organized into modules per bounded context, in domain, application and infrastructure layers, with a REST API.
- JWT, bcrypt and permission-based RBAC (customer and admin), with routes checking permissions.
- Item-item collaborative filtering recommendations (cosine similarity), falling back to top-rated products without history.
- 136 back-end tests (100% line, branch and function coverage) and 5 front-end tests, validated with deliberate defects.
- Production-ready: audited Git, prices recalculated on the server, restricted CORS, rate limiting, helmet and RLS.

#### [Garage64 — Car Configurator with AI](https://github.com/GustavoThemyus/garage64-mobile) · [Live](https://garage64-mobile.vercel.app/)

- Car configurator in React Native, Expo and TypeScript, with accounts and builds on Supabase and 109 commits.
- Gemini AI assistant in a serverless function: server-side key, mandatory login and daily per-user quota.
- 482 automated checks (calculation, data, accounts and assistant), run on GitHub Actions on every push.

#### [Portfolio](https://gustavothemyus.vercel.app/)

- Single-page portfolio in React, Vite and Tailwind.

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

#### 🔹 Support and Networking

Troubleshooting · TCP/IP · fiber optics (GPON/FTTH) · ONT/ONU and routers

---

### Education

**Bachelor of Science in Computer Science** · Centro Universitário de João Pessoa (UNIPÊ), João Pessoa, Brazil · 2024 – 2027 (expected)

**Self-Directed Study in Web and Mobile Development** · Aug 2025 – Mar 2026

- Full-time study of JavaScript and TypeScript, applied to the Full-Stack E-Commerce Application and Garage64, with public history on GitHub.

### Languages

- Portuguese: Native
- English: Intermediate (B1), technical reading of documentation and code

---

### Status

<p>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/3-stats.svg" width="32%" alt="GitHub stats"/>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/1-repos-per-language.svg" width="32%" alt="Repositories per language"/>
  <img src="https://raw.githubusercontent.com/GustavoThemyus/GustavoThemyus/main/profile-summary-card-output/github_dark/2-most-commit-language.svg" width="32%" alt="Most used languages by commits"/>
</p>

5 projects live · 482 automated checks in Garage64 · 136 back-end tests with 100% coverage in the E-Commerce · 128 back-end tests in Vestiarium
