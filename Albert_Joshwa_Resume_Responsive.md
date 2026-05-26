# ALBERT JOSHWA A

**Software Engineer | Java Backend & Distributed Systems | AI-Driven Solutions**

+91 99442 70690 | albertjoshrock101@gmail.com | Coimbatore, Tamil Nadu | [linkedin.com/in/albert-joshwa-625511208](https://linkedin.com/in/albert-joshwa-625511208) | [github.com/AlbertJoshwa1802011](https://github.com/AlbertJoshwa1802011)

---

## PROFESSIONAL SUMMARY

Product-minded Software Engineer (Java 17) with 4+ years of experience building enterprise SaaS products at Zoho Corporation — serving millions of users across 150+ countries. Specialized in designing and maintaining distributed systems with high performance, scalability, and reliability. Spearheaded the microservice decomposition of Zoho Books (15+ APIs), engineered real-time sync pipelines handling live production traffic, and built AI-driven multi-agent automation systems. Experienced in Test-Driven Development, cloud-native deployments (AWS), and Agile/Scrum delivery across geographically distributed cross-functional teams. Passionate about leveraging AI and NLP advancements to build intelligent, scalable solutions.

---

## TECHNICAL SKILLS

| Category | Technologies |
|----------|-------------|
| **Languages** | Java (11, 17, 21), Python, JavaScript, SQL, Deluge (Zoho scripting) |
| **Frameworks & Libraries** | Spring Boot, Spring Cloud, Spring Security, Spring Data JPA, Hibernate, Spring MVC, Jersey, Servlets, JDBC, Undertow |
| **AI & Intelligent Systems** | Large Language Models (LLM), Multi-Agent AI, Prompt Engineering, MCP (Model Context Protocol), Human-in-the-Loop AI, NLP-based Pattern Detection |
| **Testing** | JUnit 5, Mockito, Test-Driven Development (TDD), Integration Testing |
| **Databases** | MySQL, PostgreSQL, Google Firebase Realtime DB (NoSQL) |
| **Messaging & Caching** | Apache Kafka, Redis |
| **Cloud & Infrastructure** | AWS (EC2, S3), Zoho Cloud Infrastructure, Docker, Kubernetes |
| **Architecture** | Distributed Systems, Microservices, Monolith Decomposition, REST APIs, RMI, Event-Driven Architecture, Webhook-Driven Microservices |
| **CI/CD & DevOps** | Gradle, Maven, Git, GitLab, CI/CD Pipelines, Deployment Automation |
| **Methodology** | Agile, Scrum, JIRA, Cross-functional Team Collaboration |
| **Performance & Security** | Performance Tuning, Query Optimization, Log Monitoring, Application Analytics, SAST Security Scanning |
| **Integration** | OAuth 2.0, REST API Design, Base64/gzip Encoding, Razorpay API, Meta WhatsApp Business API |
| **Tools & Platforms** | IntelliJ IDEA, DataGrip, Apache POI, Cloudflare Pages, Vercel, Firebase, ngrok |

---

## WORK EXPERIENCE

### Member Technical Staff | Zoho Corporation - Customization Platform, Zoho Finance
**July 2023 - Present** | Chennai / Coimbatore | Agile/Scrum delivery across cross-functional teams

**Distributed Systems & Scalability:**
- Spearheaded the monolith-to-microservice migration of Zoho Books (Java 17), decoupling 15+ tightly coupled APIs into independently deployable distributed services supporting 6+ Zoho Finance product lines including Zoho Books, Zoho Inventory, Zoho Expense, Zoho Payroll, and Zoho Billing.
- Engineered a connector-based plug-and-play architecture resolving cross-repository dependencies at startup — enabling each of the 6+ Finance products to deploy and release independently without coordinated downtime windows.
- Resolved cross-service data dependency challenges via 2 strategies: static metadata injected through HTTP headers at request initiation, and RMI for dynamically generated data — ensuring low-latency query responses across distributed services.
- Migrated 8+ core entity classes to a shared upper-level module consumed by 6+ Zoho Finance applications, coordinating a phased rollout across multiple product build cycles to avoid regressions.

**Performance & Reliability:**
- Constructed a real-time bidirectional sync engine between GoFrugal On-Premise (Vikra ONDC) and Zoho Finance apps with incremental sync, blob-based data processing, and optimized throughput; cleared internal security review and DPIA audit — now in use by paying customers on the ONDC Network.
- Architected the sync framework with a generic connector pattern, enabling Zoho Commerce integration to complete in 50% less development time than the initial GoFrugal integration by reusing the same extensible design.
- Identified and remediated 10+ security vulnerabilities — including permission-level escalation on document upload workflows — through SAST scanning and manual code review before each production deployment.

**Product Development & Collaboration:**
- Designed and shipped the System Module Layout Customization feature for 2 critical modules (Vendor and Sales Receipt), allowing end-users to reorder and restructure field layouts — shipped across 6+ Zoho Finance products.
- Owned the Shortcuts framework for all Zoho Finance applications, integrating with internal configuration services (ZFS) to manage user-specific settings across products.
- Independently designed and built the Zoho Finance Developer Console in under 1 month — a JavaScript-based internal tool that unifies Gradle builds, server startup, and sub-repo management into a visual workflow builder; adopted by 15+ engineers.
- Authored unit and integration tests (JUnit 5, Mockito) following TDD practices for migrated microservice modules, improving regression coverage across the shared platform layer.

---

### Member Technical Staff (Intern to Full-Time) | Gofrugal Technologies (Zoho)
**June 2022 - July 2023** | Connect Team - Alerts | Chennai, Tamil Nadu

- Integrated Meta WhatsApp Business Open APIs into GoFrugal On-Premise and On-Cloud POS systems — the integration is now part of GoFrugal's product used by 1,000+ merchants across their network.
- Launched the Alert Gateway microservice on Undertow + Java 17 with Apache Kafka as the message broker, delivering asynchronous notifications across WhatsApp and SMS from a single consolidated high-throughput service.
- Built a Facebook template registration UI with rich text formatting, emoji support, and live text preview — enabling business users to create and manage WhatsApp notification templates at scale.
- Conducted security analysis across the codebase under Agile sprints, remediating 5+ critical vulnerabilities (SQL Injection, Path Traversal, XSS) and hardening all modules with open API endpoints.
- Managed application deployment on AWS EC2 and S3, supporting production cloud infrastructure for Connect team services.

---

## PROJECTS

### Platform Copilot - AI Multi-Agent Workflow Automation | Zoho Books Hackathon (May 2026)

- Architected a two-agent LLM pipeline (Pattern Detector + Executor) that analyzes Zoho Books activity logs, detects repetitive business patterns using NLP-based pattern recognition across 5 categories, and auto-generates production-ready workflow automations with human-in-the-loop approval — reducing estimated authoring time from ~30 minutes to ~30 seconds.
- Designed the Enriched Prefill JSON schema with a _dependency_specs topological map, enabling cross-agent coordination for 6 automation primitive types: email templates, alerts, field updates, custom functions, webhooks, and push notifications.
- Built a 3-stage cookie-authenticated Python pipeline (PDF generation, multipart upload, CSRF-signed POST) as a workaround for broken local OAuth scopes — delivering polished HTML reports with one-click deep links.
- Iterated the Executor system prompt through 3 versions based on live API behavior; discovered and documented silent error patterns — rewrote v3 with a pre-create-then-reference pattern for reliable automation.

### Church Contribution Portal - Full-Stack Payments Platform (Dec 2024)
[Live](https://light-of-jesus-ministry-contributions.pages.dev/)

- Built a live contribution management system for a 40+ member community, replacing manual tracking with an automated Razorpay payment pipeline, webhook-triggered auto-recording, and a Google App Script JSON API backend. Hosted on Cloudflare Pages.

### TradeSync POS - Multi-Platform Business Management Suite (Oct 2024)
[GitHub](https://github.com/AlbertJoshwa1802011/allwin-traders-pos-main)

- Developed a 3-platform business management suite: voice-assisted Android delivery app, Vercel-hosted web application, and a customer-facing storefront — all syncing in real time via Google Firebase (NoSQL) with a multi-tenant database architecture.

---

## EDUCATION

**Bachelor of Engineering** - Electronics and Communication Engineering
Sri Ramakrishna Engineering College, Coimbatore | 2018 - 2022 | CGPA: 8.1 / 10

---

## KEY STRENGTHS

- **Distributed Systems at Scale:** Proven track record decomposing monoliths into microservices handling production traffic for millions of users across 150+ countries
- **Performance-Oriented:** Experienced in query optimization, low-latency architectures, incremental sync, and blob-based data processing
- **AI & Innovation:** Hands-on experience building AI-driven multi-agent systems with LLMs, NLP pattern detection, and intelligent automation
- **Test-Driven Development:** Strong TDD discipline with JUnit 5 and Mockito across enterprise-scale codebases
- **Rapid Learner:** Self-taught transition from Electronics engineering to software; consistently adopts new technologies (AI/LLM, cloud-native) to deliver production systems
