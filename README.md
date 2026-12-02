<!-- Repo name must be exactly: anasatta-1/anasatta-1  (public) -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,20&height=200&section=header&text=Anas%20Atta&fontSize=64&fontColor=ffffff&animation=fadeIn&desc=Software%20Engineer%20%C2%B7%20Muscat%2C%20Oman&descSize=20&descAlignY=72" alt="Anas Atta banner" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=58A6FF&center=true&vCenter=true&width=620&lines=I+build+things+end+to+end.;Backend+first.+Security+always.;Teaching+LLMs+to+do+useful+work.;Arabic+%7C+English+%7C+Spanish)](https://github.com/anasatta-1)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/anas-attaaabbb2303)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:attaanas444@gmail.com)

</div>

---

## 👋 Hey, I'm Anas

I'm a software engineer based in **Muscat, Oman**. I graduated in **June 2026** (B.Sc. Software Engineering, Cyprus International University) and now work full-time on-site at **DCC**, where I design and ship production systems from the database all the way to deployment.

Over the last 2+ years I've done internships and freelance work for clients across Oman, the UAE and beyond, and I've led a small client-facing team. Most of what I build lives at the intersection of **solid backend engineering** and **practical LLM integration**: things like assistants that actually *do* stuff instead of just chatting.

- 🔭 **Right now:** building internal tooling and AI features at DCC
- 🛡️ **Obsessed with:** getting security right (RBAC, CSRF, prepared statements, encrypted tokens)
- 🤖 **Playing with:** agents with human approval gates, voice interfaces, Gemini and Groq
- 🌍 **Languages:** Arabic (native), English (fluent), Spanish (conversational)

---

## 🧰 Toolbox

**Languages**

![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

**Frameworks and libraries**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Data, APIs and AI**

![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-4479A1?style=for-the-badge&logo=mariadb&logoColor=white)
![Google](https://img.shields.io/badge/Google_OAuth_%26_Calendar-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge&logoColor=white)

**Tools and practices**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Chrome Extensions](https://img.shields.io/badge/Chrome_Extensions_(MV3)-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)

<details>
<summary><b>🔐 Security stuff I actually implement (click to expand)</b></summary>
<br>

- Role-based access control, including reporting-scope permissions
- CSRF protection and input sanitization
- SQL injection prevention with PDO prepared statements
- XSS protection
- bcrypt password hashing and TLS
- Access-controlled file uploads
- Encrypted per-user OAuth tokens

</details>

---

## 🚀 Projects I'm proud of

### 🏢 Matt Carbon (built at DCC)
A self-hosted company workspace in **PHP 8.1 + MySQL/MariaDB**: projects, tickets, team workload, private chat, notifications, and a searchable archive of meetings and documents. It also does audio recording with transcription and translation, AI follow-up ticket suggestions, Google Calendar and email notifications, and ships as an installable mobile PWA.

### 🗣️ Madar (inside Matt Carbon)
A bilingual **English/Arabic AI assistant** (Groq) with text and voice. It answers questions from live, permission-scoped company data, and it can *act*: create projects, assign tickets, send messages. It follows a **plan-then-confirm** flow, and every action runs inside a database transaction that rolls back fully on failure. No half-done chaos.

> The two projects above are proprietary work, so no public repos, but I'm always happy to talk about how they work.

### 🌍 Atlas: Global News Intelligence Platform
`React` `Node.js` `Express` `MySQL` `Gemini 2.0 Flash`

AI geocodes, scores severity, and translates RSS news, then shows it all on a bilingual (RTL/LTR) interactive map with a **Global Tension Index**.

### 🛠️ [Forge](https://github.com/anasatta-1/forge): Local Autonomous Dev Agent
`Python` `Flask` `Groq (LLaMA 3.3 70B)` `SSE`

Planner and executor agents with **user-approved plans**, live streamed logs, and per-step retries. The AI proposes, you approve, then it works.

### 🧭 [LoomPilot](https://github.com/anasatta-1/loom-pilot-): Browser Automation Platform
`Python` `FastAPI` `JavaScript`

Describe a task in natural language, tweak it in a visual workflow builder, and let it run with human approval gates in the loop.

### ✨ Lumina AI: Chrome Extension
`Manifest V3` `Groq` `Web Speech API`

A zero-dependency AI new-tab workspace with an in-page assistant and voice mode. **Live on the Chrome Web Store.**

### 🎓 AI Learning Path Recommender (capstone)
`PHP 8` `MySQL` `Python` `Gemini`

I architected the backend and schema and integrated AI recommendations with **explainable output**, so users can see *why* something was suggested.

---

## 💼 Where I've worked

| When | Role | What I did |
|---|---|---|
| **Aug 2026 – now** | Software Engineer, **DCC** | Designed and built Matt Carbon and Madar from scratch |
| Feb – Mar 2026 | Back End Dev (freelance), Yemeni Student Association | PHP/MySQL library platform for 100+ students and 80+ books |
| Nov 2025 – Feb 2026 | Lead Developer (freelance), Tourism Office, Oman | Led a two-developer team on a quotation and booking system, from planning to release |
| Sep 2025 – Jan 2026 | Software Engineer (freelance), UAE security camera company | Responsive marketing landing page, requirements to release |
| Jun – Aug 2025 | Software Engineer Intern, SIMBIZ | Built and deployed SMEPWA, a multi-tenant e-commerce PWA with offline mode and push notifications |
| Aug – Sep 2024 | Software Intern, beDots | Co-developed Aurora Travel, a PHP booking app, in an Agile Git workflow |

---

## 📫 Let's talk

I'm always up for chatting about backend architecture, AI features that don't fall apart in production, or interesting engineering problems.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/anas-attaaabbb2303)
[![Email](https://img.shields.io/badge/Send_me_an_email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:attaanas444@gmail.com)

<div align="center">

<br>

![GitHub stats](https://github-readme-stats.vercel.app/api?username=anasatta-1&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=anasatta-1&layout=compact&theme=tokyonight&hide_border=true)

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,14,20&height=100&section=footer" alt="footer" />

</div>
