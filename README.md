<p>
  <img src="./assets/header.svg" width="100%" alt="Fabricio Lopez, DevOps and AI Engineering. Career pipeline: Backend and QA passed, DevOps and AI Engineering running, DevSecOps queued." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/fabricio-lopez-dev/"><img src="https://img.shields.io/badge/LinkedIn-7aa2f7?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:u202215695@upc.edu.pe"><img src="https://img.shields.io/badge/Email-7aa2f7?style=for-the-badge&logo=gmail&logoColor=1a1b26" alt="Email" /></a>
  <a href="https://github.com/FabricioLop/FabricioLop/actions/workflows/profile.yml"><img src="https://img.shields.io/github/actions/workflow/status/FabricioLop/FabricioLop/profile.yml?style=for-the-badge&label=profile%20pipeline&labelColor=1f2335" alt="Profile pipeline status" /></a>
</p>

## About me

<img align="right" src="./qin-shi.gif" width="24%" alt="Animated avatar" />

```yaml
name: Fabricio Lopez
alias: ShadowLopez
location: Lima, Peru
studies: Software Engineering @ UPC
experience: QA Trainee @ Visma (2026)

focus:
  - DevOps: CI/CD, containers, cloud
  - AI Engineering: models in real apps
next: DevSecOps

fuel: Iced Latte
hobbies: [Anime, Gym, Reading, Tech]
```

## Projects

### Wawa Qhali: skin photo screening with AI

Android app that helps parents of children aged 1 to 4 decide whether a rash needs a doctor. The image model runs on the phone, and an LLM with RAG writes the guidance. University project, team of 4.

**What I did**

- Software architecture, cloud and DevOps on Azure
- Continuous deployment of the API and web app to Azure Container Apps, with database migrations and secrets from Key Vault
- Retraining service that decrypts donated photos, filters faces and duplicates, fine-tunes MobileNetV3 and exports it to TFLite
- In-app model updates with integrity checks, and signed APKs delivered through Firebase App Distribution

| | |
|:---|:---|
| **Technologies** | Python, FastAPI, PostgreSQL + pgvector, TensorFlow / TFLite, Flutter, Vue, Docker |
| **Services** | Azure Container Apps, Container Instances, Container Registry, Key Vault, Blob Storage, Azure OpenAI, Firebase, GitHub Actions |

[Organization](https://github.com/WawaQhali)

### EMSafe: electromagnetic exposure monitoring

IoT platform that measures electromagnetic fields in homes and industrial plants, warns people in real time and forecasts worker exposure. Team project.

**What I did**

- Backend reorganized into bounded contexts (DDD), including the occupational health module with shifts, alerts and compliance reports
- AI Forecasting and MQTT ingestion as separate microservices
- Angular web app: dashboards, radiation maps, live alerts and the safety officer portal
- Docker images, CI and deployment to Azure; the first version ran on AWS EC2 and S3

| | |
|:---|:---|
| **Technologies** | Java, Spring Boot, Angular, Flutter, Python, Flask, MySQL, Flyway, MQTT, WebSocket, ESP32, Docker |
| **Services** | Azure Container Apps, Container Registry, Static Web Apps, TiDB Cloud, Gemini API, AWS EC2 and S3, GitHub Actions |

[Organization](https://github.com/Aquitectura-Emergente) · [First version](https://github.com/EMSafeUPC)

### RingenSoft: anchovy route optimizer

Plans fishing routes off the Peruvian coast using satellite and weather data, to cut fuel costs and travel time.

**What I did**

- Backend and frontend development, plus the current refactor
- Route optimizer (greedy, Or-opt and 2-opt) that balances distance and fuel use
- Live ocean data: sea temperature and chlorophyll from NOAA, weather and currents from Open-Meteo
- Fleet dashboard with maps, trip catches, closed seasons, sea alerts and SOS
- CI and deployment of both apps

| | |
|:---|:---|
| **Technologies** | Python, FastAPI, SQLAlchemy, PostgreSQL, scikit-learn, Angular, Leaflet, Chart.js, PWA, Docker |
| **Services** | Supabase, Render, Vercel, NOAA ERDDAP, Open-Meteo, Twilio, GitHub Actions |

[Live demo](https://ringen-soft-front-end.vercel.app) · [Organization](https://github.com/RingenSoft)

### HogarFin: mortgage finance platform

Builds MiVivienda credit schedules for real estate advisors in Peru, with VAN, TIR and TCEA, grace periods, PEN and USD, and 18 banking entities. Built by two people.

**What I did**

- Credit simulation module, simulation history and side-by-side comparison
- Landing page, dashboard, settings and help center
- Refactor of simulations, clients and properties into hooks, components and utilities

| | |
|:---|:---|
| **Technologies** | Next.js, React, TypeScript, Tailwind CSS, Recharts |
| **Services** | Supabase (database and auth), Vercel |

[Live demo](https://hogar-fin-web-app.vercel.app/) · [Organization](https://github.com/Finanzas-e-Ingeneria-Economica)

## Stack

**Cloud and DevOps**

![Azure](https://img.shields.io/badge/Azure-1f2335?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-1f2335?style=for-the-badge)
![Vercel](https://img.shields.io/badge/Vercel-1f2335?style=for-the-badge&logo=vercel&logoColor=7aa2f7)
![Render](https://img.shields.io/badge/Render-1f2335?style=for-the-badge&logo=render&logoColor=7aa2f7)
![Firebase](https://img.shields.io/badge/Firebase-1f2335?style=for-the-badge&logo=firebase&logoColor=7aa2f7)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1f2335?style=for-the-badge&logo=githubactions&logoColor=7aa2f7)
![Docker](https://img.shields.io/badge/Docker-1f2335?style=for-the-badge&logo=docker&logoColor=7aa2f7)
![Linux](https://img.shields.io/badge/Linux-1f2335?style=for-the-badge&logo=linux&logoColor=7aa2f7)
![Git](https://img.shields.io/badge/Git-1f2335?style=for-the-badge&logo=git&logoColor=7aa2f7)

**AI and backend**

![Python](https://img.shields.io/badge/Python-1f2335?style=for-the-badge&logo=python&logoColor=7aa2f7)
![TensorFlow](https://img.shields.io/badge/TensorFlow-1f2335?style=for-the-badge&logo=tensorflow&logoColor=7aa2f7)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-1f2335?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini-1f2335?style=for-the-badge&logo=googlegemini&logoColor=7aa2f7)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f2335?style=for-the-badge&logo=scikitlearn&logoColor=7aa2f7)
![FastAPI](https://img.shields.io/badge/FastAPI-1f2335?style=for-the-badge&logo=fastapi&logoColor=7aa2f7)
![Java](https://img.shields.io/badge/Java-1f2335?style=for-the-badge&logo=openjdk&logoColor=7aa2f7)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1f2335?style=for-the-badge&logo=springboot&logoColor=7aa2f7)
![.NET](https://img.shields.io/badge/.NET-1f2335?style=for-the-badge&logo=dotnet&logoColor=7aa2f7)
![MQTT](https://img.shields.io/badge/MQTT-1f2335?style=for-the-badge&logo=mqtt&logoColor=7aa2f7)

**Testing**

![Playwright](https://img.shields.io/badge/Playwright-1f2335?style=for-the-badge)
![Cypress](https://img.shields.io/badge/Cypress-1f2335?style=for-the-badge&logo=cypress&logoColor=7aa2f7)
![Postman](https://img.shields.io/badge/Postman-1f2335?style=for-the-badge&logo=postman&logoColor=7aa2f7)

**Data**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2335?style=for-the-badge&logo=postgresql&logoColor=7aa2f7)
![pgvector](https://img.shields.io/badge/pgvector-1f2335?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-1f2335?style=for-the-badge&logo=mysql&logoColor=7aa2f7)
![SQL Server](https://img.shields.io/badge/SQL%20Server-1f2335?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-1f2335?style=for-the-badge&logo=mongodb&logoColor=7aa2f7)
![Supabase](https://img.shields.io/badge/Supabase-1f2335?style=for-the-badge&logo=supabase&logoColor=7aa2f7)

**Learning now**

![Terraform](https://img.shields.io/badge/Terraform-1f2335?style=for-the-badge&logo=terraform&logoColor=e0af68)
![Kubernetes](https://img.shields.io/badge/Kubernetes-1f2335?style=for-the-badge&logo=kubernetes&logoColor=e0af68)
![Ansible](https://img.shields.io/badge/Ansible-1f2335?style=for-the-badge&logo=ansible&logoColor=e0af68)

<details>
<summary><b>Also worked with</b></summary>
<br>

TypeScript, JavaScript, C++, Angular, Vue.js, Next.js, Flutter, Flask, Tailwind CSS, Spring Security, JWT, Flyway, WebSocket, Redis, TiDB Cloud, Twilio, Jenkins, Figma

</details>

## Roadmap

**1. DevOps** (running)

- [x] Ship an app to Azure with CI/CD in GitHub Actions
- [x] Deploy to AWS with EC2 and S3
- [ ] AWS Certified Cloud Practitioner
- [ ] Infrastructure as Code with Terraform
- [ ] Kubernetes

**2. AI Engineering** (running)

- [x] Train an image model for a mobile app
- [ ] AWS Certified AI Practitioner
- [ ] LLM apps with RAG and evaluations
- [ ] MLOps: version, deploy and monitor models

**3. DevSecOps** (queued)

- [x] Google cybersecurity courses
- [ ] Dependency, image and secret scanning in every pipeline
- [ ] SAST and DAST as merge gates
- [ ] Policy as code and cloud hardening

## Certifications

<details>
<summary><b>Security, cloud and infrastructure (10)</b></summary>
<br>

| Certificate | Institution | Issued | Verify |
|:---|:---|:---|:---|
| Foundations of Cybersecurity | Google | Nov 2025 | [TEZN8JZRYLK3](https://www.coursera.org/verify/TEZN8JZRYLK3) |
| Play It Safe: Manage Security Risks | Google | Nov 2025 | [KS7VWKBOLS2Q](https://www.coursera.org/verify/KS7VWKBOLS2Q) |
| Connect and Protect: Networks and Network Security | Google | Nov 2025 | [ZS9LITG87PMD](https://www.coursera.org/verify/ZS9LITG87PMD) |
| Tools of the Trade: Linux and SQL | Google | Nov 2025 | [HACZMH08QR3F](https://www.coursera.org/verify/HACZMH08QR3F) |
| Assets, Threats, and Vulnerabilities | Google | Dec 2025 | [QAGDM920ZX5D](https://www.coursera.org/verify/QAGDM920ZX5D) |
| Sound the Alarm: Detection and Response | Google | Dec 2025 | [MA2XWMWIV4AH](https://www.coursera.org/verify/MA2XWMWIV4AH) |
| Automate Cybersecurity Tasks with Python | Google | Dec 2025 | [CXAZT4OI5UXY](https://www.coursera.org/verify/CXAZT4OI5UXY) |
| IT Security: Defense against the Digital Dark Arts | Google | Nov 2025 | [RSIVPCGB6BXN](https://www.coursera.org/verify/RSIVPCGB6BXN) |
| System Administration and IT Infrastructure Services | Google | Nov 2025 | [NRGPJ7O8PZSW](https://www.coursera.org/verify/NRGPJ7O8PZSW) |
| Cloud Security Basics | University of Minnesota | Jun 2023 | [5NSUEBNZ6VL8](https://www.coursera.org/verify/5NSUEBNZ6VL8) |

</details>

<details>
<summary><b>Data and supply chain analytics (6)</b></summary>
<br>

| Certificate | Institution | Issued | Verify |
|:---|:---|:---|:---|
| Supply Chain Analytics Specialization | Rutgers University | Nov 2023 | [29TXXN27EK2X](https://www.coursera.org/verify/29TXXN27EK2X) |
| Supply Chain Analytics Essentials | Rutgers University | Sep 2023 | [26YYP3X3JJVU](https://www.coursera.org/verify/26YYP3X3JJVU) |
| Inventory Analytics | Rutgers University | Sep 2023 | [ZE2NYTC4R6UX](https://www.coursera.org/verify/ZE2NYTC4R6UX) |
| Demand Analytics | Rutgers University | Nov 2023 | [3U36VM2E8PKA](https://www.coursera.org/verify/3U36VM2E8PKA) |
| Supply Chain Analytics | Rutgers University | Nov 2023 | [7XBV2RETWWUP](https://www.coursera.org/verify/7XBV2RETWWUP) |
| Business Intelligence and Competitive Analysis | Rutgers University | Oct 2023 | [VS44XHSP2SVZ](https://www.coursera.org/verify/VS44XHSP2SVZ) |

</details>

<details>
<summary><b>Programming, Agile, Excel and marketing (9)</b></summary>
<br>

| Certificate | Institution | Issued | Verify |
|:---|:---|:---|:---|
| Excel Skills for Business: Essentials | Macquarie University | Jun 2025 | [BUVAMD2X7R4K](https://www.coursera.org/verify/BUVAMD2X7R4K) |
| Excel Skills for Business: Intermediate I | Macquarie University | Jun 2025 | [2AV50BPHO58E](https://www.coursera.org/verify/2AV50BPHO58E) |
| A Programar! Una Introducción a la Programación | U. ORT Uruguay & U. of Edinburgh | Apr 2023 | [TUU7286GZCY4](https://www.coursera.org/verify/TUU7286GZCY4) |
| Scrum Fundamentals Certified | SCRUMStudy | Jun 2023 | [982605](https://www.scrumstudy.com/certification/verify?type=SFC&number=982605) |
| Introducción al Marketing en Redes Sociales | Meta | Mar 2024 | [NVU9SCY5F4LY](https://www.coursera.org/verify/NVU9SCY5F4LY) |
| Gestión de Redes Sociales | Meta | Mar 2024 | [EWQTRHRD25P9](https://www.coursera.org/verify/EWQTRHRD25P9) |
| Fundamentos de la Publicidad en Redes Sociales | Meta | Apr 2024 | [4F8UGL7JZE5F](https://www.coursera.org/verify/4F8UGL7JZE5F) |
| Publicidad con Meta | Meta | Apr 2024 | [EP7D5KXUVHQU](https://www.coursera.org/verify/EP7D5KXUVHQU) |
| Medir y Optimizar Campañas de Marketing | Meta | Apr 2024 | [9XGS52VTJ9MT](https://www.coursera.org/verify/9XGS52VTJ9MT) |

</details>

## GitHub activity

<p align="center">
  <img src="./profile/stats.svg" height="170" alt="GitHub stats" />
  <img src="./profile/top-langs.svg" height="170" alt="Most used languages" />
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile/snake-dark.svg" />
  <img src="./profile/snake.svg" width="100%" alt="Snake eating my contribution graph" />
</picture>

<sub>These cards are built every day by [my own GitHub Actions workflow](./.github/workflows/profile.yml), with pinned actions and least-privilege permissions.</sub>

---

<p align="center">Open to junior DevOps, cloud and AI engineering roles, and internships. <a href="https://www.linkedin.com/in/fabricio-lopez-dev/"><b>Let's talk on LinkedIn</b></a>.</p>
