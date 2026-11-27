<p align="right">🇺🇸 English · <a href="README.pt-BR.md">🇧🇷 Português</a></p>

<h1 align="center">Hi, I'm Janailson Almeida 👋</h1>

<p align="center">
  <b>Backend Developer</b> · PHP / Laravel · Python · Node.js · Linux & Infra
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/janailson-firmino-de-almeida-117360246">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://janailsonf-a.github.io/projeto-portifolio/home/index.html">
    <img src="https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
  </a>
</p>

---

## 🧠 About me

I build backend systems that run in production — and I take care of the servers they run on.

- 💼 Backend developer at a nonprofit, shipping internal systems used every day: logistics & inventory, a digital asset manager, and network monitoring
- 🧱 Main stack: **Laravel/PHP**. Also **Python (FastAPI)** and **Node.js (Fastify / Next.js)**
- 🐧 Comfortable on the ops side: Linux, Docker, Nginx/Caddy, monitoring with Zabbix + Grafana
- 🎓 Software Engineering student at Estácio
- 🎯 Currently building an **event-driven microservices** project on Azure (see below)

---

## 🚀 Tech stack

**Backend**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Livewire](https://img.shields.io/badge/Livewire-4E56A6?style=flat-square&logo=livewire&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Frontend**

![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00758F?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)

**Infra & DevOps**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square&logo=zabbix&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

---

## 🔥 Featured projects

### 🎟️ Fila — event-driven ticketing (in progress)

A mini ticket-sales platform built as microservices, to practice distributed systems the right way.

- **Laravel** services talking through **RabbitMQ**
- **Saga** with compensation for the purchase flow (reserve → pay → confirm / roll back)
- **Azure Container Apps + KEDA** for queue-based autoscaling
- Infra as code with **Terraform**, CI/CD with **GitHub Actions + OIDC** (no stored secrets)
- Observability with **OpenTelemetry + Grafana**

### 🔎 Noxis — file indexing & search

Fast file indexing and search API built with **FastAPI**.

- Full-text search with **SQLite FTS5**
- System monitoring (CPU, RAM, disk)
- Safe file handling and validation

➡️ [Noxis-Python](https://github.com/janailsonf-a/Noxis-Python)

### 🛠 Central Desk — help desk

Ticket and internal request management built with **Laravel**: authentication, API and web interface.

➡️ [Central-Desk](https://github.com/janailsonf-a/Central-Desk)

### 📊 Mini ERP

ERP for business operations and workflows, in **PHP**.

➡️ [mini-erp-php](https://github.com/janailsonf-a/mini-erp-php)

### 💰 Porquinho Turbo

Personal finance management app.

➡️ [Porquinho-Turbo](https://github.com/janailsonf-a/Porquinho-Turbo)

---

## 🏭 In production (private repos)

Systems I build and run at work. Code is private, so they don't show here — but they count in the stats below.

| System | What it does | Stack |
|---|---|---|
| **[Institutional website](https://amigosdobem.org)** | amigosdobem.org — headless WordPress with custom plugins (partners, transparency) exposing REST APIs, plus automated build & publish to staging/production | Vue · WordPress · PHP · Cloudflare Pages |
| **Maintenance tickets** | Tracks maintenance requests across the NGO's units (Startup do Bem) — I built the API | Laravel · REST API |
| **Warehouse & logistics** | Inventory, stock ledger and shipping manifests for a distribution warehouse; ERP catalog import (~28k products) | Next.js · Fastify · JWT · PostgreSQL |
| **Digital asset manager** | Indexes and searches a large photo/video archive, with ML-based search and a mobile PWA | Python · Vue · Docker · GPU |
| **IoT thermo-hygrometer** | ESP32 device monitoring temperature and humidity where the NGO stores medicines | ESP32 · IoT |
| **Network monitoring** | 200+ hosts across 2 networks, remote collector, Telegram alerts, wall dashboard | Zabbix · Grafana · Docker · Tailscale |

---

## 📊 GitHub stats

<p align="center">
  <img src="https://api-gamma-khaki-16.vercel.app/?user=janailsonf-a&theme=radical&hide_border=true" alt="GitHub streak"/>
</p>

---

## 🤝 How I work

- Clear business rules first, code second
- Small PRs, readable commits, tests where they matter
- If it goes to production, it needs logs, monitoring and a way to roll back
- I use AI tools to move faster — and I review everything they produce

---

<p align="center">
  📫 Open to <b>Backend Developer</b> opportunities. Let's talk on <a href="https://www.linkedin.com/in/janailson-firmino-de-almeida-117360246">LinkedIn</a>.
</p>
