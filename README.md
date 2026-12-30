<div align="center">

# Mohammad Kassem

**Backend Engineer · CS Graduate, American University of Beirut · HES Scholar**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/mohammad---kassem/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=for-the-badge)](https://mmk119.github.io/portfolio/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mohammad15kassem@gmail.com)

</div>

## About

I build backends. Mostly REST APIs in Node.js, Express and TypeScript, and lately PHP and Laravel, with PostgreSQL or MySQL behind them. More and more of that work puts AI inside the backend, where the hard part is checking what the model says before anyone relies on it.

The work I'm proudest of isn't the flashiest. At Tawasoul I reviewed a live Supabase backend, found real gaps in auth and access control, and fixed them myself.

I graduated from the American University of Beirut in May 2026 on a full scholarship through the HES University Scholarship Program. I'm looking for a full time backend, full stack or AI engineering role, and I'm open to remote work and relocation.

## Experience and training

**Software Engineer Trainee** · The Digital Hub with UNRWA · Oct 2026 to present · Hybrid

A developer training program. I lead a team of three trainees on the Digital Hub Platform, and with another team of three I built a hospital management API. Both are below.

**App Development Instructor** · Beit Atfal Assomoud · Nov 2026 to present · Onsite, part time

I teach a 20 hour React Native workshop to 20 young people aged 15 to 24. I wrote the 7 session curriculum, and everyone builds and runs their own app.

**Technology Generalist Intern, Product and R&D** · SiiRA Inc. · Jun 2026 to Aug 2026 · Hybrid

Three R&D projects in eight weeks. I built the backend of an AI copilot, 20+ endpoints answering open questions across 250k+ candidate profiles. I built an n8n workflow that sorts inbound email and drafts replies: 300+ emails handled, two to three hours saved a week. I also built an internal AI tools hub, now used by 20+ employees.

**Backend Software Engineer Intern** · Tawasoul · Apr 2026 to Jul 2026 · Remote

Reviewed the security of a Supabase backend serving 500+ users and gave the founder a ranked fix list. Then I rebuilt the authentication: JWT, login and password recovery.

**Earlier**

* **Computer Science Tutor**, Our Easy Game Tutoring (OEG) · Jun 2025 to Apr 2026 · Remote
* **Excel Lab Assistant**, American University of Beirut · Sep 2025 to Dec 2025
* **Data Management Intern**, Beit Atfal Assomoud · Jun 2024 to Aug 2024

## Projects

### Digital Hub Platform
`TypeScript · React · Express 5 · PostgreSQL · OpenAI API · Zod` · [Repo](https://github.com/mmk119/Digital-Hub-Platform)

An internal app for The Digital Hub with UNRWA, where staff follow each trainee from the first class to the first job. I led a team of three. I built the sign in, the access checks and the AI matching of trainees to jobs. Names, emails, phones and links are removed before anything goes to OpenAI, every answer is checked with Zod, and our own rules take over if the AI fails. The AI suggests, the trainer decides. 24 tables, 69 API routes and 907 automated tests.

### Sho el Zbde, Voice Note Digest
`PHP · Laravel · OpenAI API · Whisper · TypeScript · MCP` · [Repo](https://github.com/mmk119/Sho-el-zbde)

Turns a long voice note into a short digest: a summary, the questions you were asked, the key details and the full transcript. The hard part was Lebanese Arabic, which mixes in French and English and trips up speech models. 192 automated tests. It also ships with an MCP server, so Claude Desktop can call the app as a tool. Built with Claude Code.

### Hospital Management API
`Node.js · Express 5 · TypeScript · PostgreSQL · Docker · Zod` · [Repo](https://github.com/mmk119/Backend-Project)

Team of three at The Digital Hub. 15 tables, 5 roles and refresh tokens that work only once. I built the API core, the patients and appointments modules and their Swagger docs. The database itself blocks double booking, so two receptionists can't take the same slot. 451 unit tests and 69 integration tests.

### CivicConnect, Volunteering Platform
`Node.js · Express · MySQL · JavaScript · JWT`

My final year project at AUB, in a team of three. I worked mainly on the backend: 59 REST endpoints, email verification, password reset, and separate permissions for admins, NGOs and volunteers.

### Rally, Padel Court Booking
`React · Tailwind · OpenAI API` · [Repo](https://github.com/mmk119/Rally)

A front end prototype with demo data. You can book, move or cancel a court by chatting with an assistant, and it asks before it cancels anything.

### Alzheimer's Detection from EEG Signals
`Python · Pandas · Scikit-learn`

848,640 rows from 16 electrodes, five classifiers, 79.4% accuracy and 0.88 ROC AUC with logistic regression. The tree models scored above 99%, which looked great until I traced it to data leakage from missing patient IDs.

### MoodakLyom, Voice Journaling App
`Python · FastAPI · Whisper · Vosk` · [Team repo](https://github.com/Zeinab2756/MoodakLyom)

A team Android app. I wrote the Python speech backend that turns a voice entry into text.

## Tools

**Backend and languages**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)

**Data**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

**AI and automation**

![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square)
![Whisper](https://img.shields.io/badge/Whisper-111111?style=flat-square)
![MCP](https://img.shields.io/badge/MCP%20Servers-111111?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Front end and workflow**

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)

## Certifications

* Model Context Protocol: Advanced Topics, Claude Academy, 2026
* Advanced Laravel, LinkedIn Learning, 2026
* PHP with MySQL Essential Training: 1 The Basics, LinkedIn Learning, 2026
* DevOps Foundations: Continuous Delivery and Continuous Integration, LinkedIn Learning, 2026
* React Essential Training, LinkedIn Learning, 2026
* Offensive Cybersecurity Bootcamp, Semicolon and Google Developer Group

## Beyond the code

* **AUB Palestinian Cultural Club**: finance and budget management for large events
* **HES Scholar**: training in entrepreneurship, public speaking and leadership
* **Volunteer**: Beit Atfal Assomoud and HEAVEN, working with children and patients

<div align="center">

Lebanon · Open to backend, full stack and AI engineering roles, remote or relocation

</div>
