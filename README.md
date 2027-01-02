<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0A66C2,100:7B2FF7&height=210&section=header&text=Bimal%20Gayali&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full-Stack%20Developer%20%7C%20AI%2FML%20%7C%20DevOps&descAlignY=60&descSize=20" width="100%" alt="Bimal Gayali — Full-Stack Developer, AI/ML and DevOps" />

<img src="https://readme-typing-svg.demolab.com/?lines=Full-Stack+Developer+%7C+SaaS+Platforms;Booking%2C+POS%2C+Payments+%26+CRM+Systems;AI+Integrations+%7C+RAG+%7C+Agents;Backend+%7C+DevOps+%7C+Cloud;IIT+Kharagpur+%7C+L%26T+Finance&font=Fira+Code&center=true&width=720&height=50&color=0A66C2&vCenter=true&pause=1000&size=22" width="82%" alt="Full-stack development, AI and cloud engineering" />

### PGET – IT @ L&T Finance · BS-MS Mathematics & Computing, IIT Kharagpur

I'm a full-stack developer who builds SaaS platforms — booking, point-of-sale, payments, CRM, and AI integrations — alongside interests in backend engineering, DevOps, and applied machine learning. My recent work spans **Movira360**, a multi-tenant platform for venue operations and AI features built on retrieval-augmented generation, plus speech-intelligence and event-driven agent systems for financial workflows.

<p>
  <a href="mailto:bimalgayali@gmail.com"><img height="28" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/bimal-gayali-76085521a/"><img height="28" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/Bimal2002"><img height="28" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.kaggle.com/bimalgayali"><img height="28" src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://leetcode.com/u/coderBimal/"><img height="28" src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://www.instagram.com/bimal.os/"><img height="28" src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=Bimal2002&style=flat-square&color=0A66C2&label=Profile+Views" alt="Profile Views" />

</div>

---

[Movira360](#movira360) · [GoalStack](#goalstack) · [Featured projects](#featured-projects) · [Technical skills](#technical-skills) · [Education](#education)

## About

- BS-MS in Mathematics and Computing, Department of Mathematics, IIT Kharagpur.
- Full-stack developer focused on SaaS platforms, booking & payment systems, and AI integrations.
- Comfortable translating operational requirements into working software — from availability and checkout to staff scheduling, customer communications, and reporting.
- Open to SDE roles across full-stack engineering, backend development, DevOps, and AI/ML.

## Currently

- Working on financial-services technology and full-stack, data-driven systems as a PGET – IT at L&T Finance.
- Deepening backend work in Java, Spring Boot, and Quarkus, with DevOps practices (CI/CD, containers, observability).
- Open to collaborating on full-stack, backend, AI/ML, and DevOps projects.
- Ask me about SaaS architecture, payments, backend engineering, AI agents & RAG, and deep learning.

## Experience

| Role | Organization | Duration | Focus |
| --- | --- | --- | --- |
| Post Graduate Engineer Trainee – IT | L&T Finance | Jul 2026 – Present | Financial-services technology, IT systems, full-stack and data-driven engineering |
| Full-Stack Developer – AI Engineer | Movira360 | May 2025 – Jun 2026 · Remote | React & Node.js SaaS — booking, POS, payments, CRM, and AI (RAG) integrations |
| Associate Manager | Resurgent Business Pvt Ltd | Mar 2025 – Jun 2026 · Remote | Full-stack development, product development, business-facing execution |
| Frontend Developer Intern | Ideation People Solutions | Jun 2024 – Aug 2024 · Remote | Next.js, Redux.js, responsive UI development, client-side flows |
| Full-stack Developer Intern | Lending Buddha | Jun 2024 – Jul 2024 | Next.js, JavaScript, frontend implementation, web application logic |

## Movira360

**Full-Stack Developer & AI Engineer · May 2025 – Jun 2026 · Remote**

**Goal** — Give entertainment venues one platform for online bookings, counter sales, payments, customer relationships, employee self-service and guest support.

One of the most interesting problems I worked on was keeping an answer accurate as the customer moved between products, locations and follow-up questions.

> **Guest** — “How much for 12 kids?”  
> **Follow-up** — “Does that include food?”

The second question depends on which package the guest chose. I worked on connecting Guest AI to the location’s published catalog so it could check the right package, explain what was included and link directly to booking. When several options matched, the assistant could ask which one the guest meant.

### Platform contributions

Movira360 is proprietary. Here are the parts I contributed to.

| Module | What it does |
| --- | --- |
| Platform Backend | APIs and business logic for bookings, capacity, customers, payments, tickets, waivers, and workforce operations. |
| Customer Booking Portal | Availability, checkout, waivers, tickets, and party-booking experiences. |
| Admin Dashboard | Venue configuration, operational workflows, and customer management. |
| Cashier / POS | Counter-staff interface for sales, guest lookup, ticket scanning, and check-in. |
| Payment Integration Layer | Provider adapters, location-based routing, terminal integrations, and refund handling. |
| CRM | Transactional & marketing email, segmentation, background processing, and delivery tracking. |
| Guest AI | Retrieval-augmented guest assistance over verified venue facts, live availability, and AI-to-human handoff. |
| Staff Portal | Schedules, attendance, timesheets, leave, shift requests, onboarding, and documents. |
| Help Center | Next.js documentation site with static generation, search, and AWS deployment. |

**Stack:** React · Redux Toolkit · RTK Query · Node.js · Express · PostgreSQL · Sequelize · AWS (S3, SES, SNS, SQS, CloudFront) · Stripe / Stripe Terminal / Nuvei · OpenAI / RAG / embeddings · Playwright · Vitest · GitHub Actions

### Applied AI at Movira360

I also worked on a shared FastAPI service for seven AI capabilities. Each one needed a different way to check its results.

| Capability | Engineering focus |
| --- | --- |
| Sam · Staff assistant | Turn questions into software help or reports. Keep the date range through follow-ups and distinguish booked sales from money received. |
| Guest AI | Retrieve location-specific facts, verify prices and booking links, and transfer the conversation to a person when needed. |
| Scheduling AI | Check proposed shifts against availability, leave, role qualifications and coverage requirements. |
| Calendar AI | Turn holiday sources and multi-sheet spreadsheets into editable marketing plans. |
| CRM Marketing AI | Draft campaigns from approved facts while keeping review and sending under human control. |
| Image Generation AI | Use product descriptions and reference images to preview artwork before saving. |
| Content Formatting AI | Format descriptions and invitation instructions while preserving the original terms and links. |

**AI stack** · Python · FastAPI · PostgreSQL · pgvector · Retrieval-augmented generation · OR-Tools · GitHub Actions

## GoalStack

<p align="center"><a href="https://github.com/Bimal2002/goalstack"><img src="https://raw.githubusercontent.com/Bimal2002/goalstack/master/docs/logo.svg" width="64" height="64" alt="GoalStack" /></a></p>

**[Project repository](https://github.com/Bimal2002/goalstack) · [Windows app](https://github.com/Bimal2002/goalstack/tree/master/desktop) · [Android app](https://github.com/Bimal2002/goalstack/tree/master/android)**

**Goal** — Keep the plan I make at my desk available on my phone without requiring a GoalStack account or a central server.

The Windows app connects yearly, monthly and weekly goals to a daily plan, with a focus timer, alarms, desktop widgets and animated wallpaper. On Android, the Today planner sits alongside a wake-up challenge and short-video limits.

**How it works** — Pair the devices with a QR code and sync over home Wi-Fi. The desktop app can also back up to the user’s own Google Drive.

**Stack** · Tauri 2 · React · TypeScript · Java · Android WebView

## Featured Projects

| Project and repository | Goal and approach | Stack |
| --- | --- | --- |
| [GoalStack](https://github.com/Bimal2002/goalstack) | Sync a daily planner and focus tools between Windows and Android over local Wi-Fi. | Tauri 2, React, Java |
| [VoiceFlow AI](https://github.com/Bimal2002/VoiceFlow-AI) | Offline speech intelligence for financial conversations — English transcription, Hindi translation and word error rate evaluation. Call summarization is planned. | Python, Whisper, NLP |
| [LoanFlow AI](https://github.com/Bimal2002/LoanFlowAi) | Event-driven loan-processing prototype with role-scoped AI agents, a policy wiki, audit history and authenticated human review. | Python, FastAPI, PostgreSQL, Redis Streams, MCP |
| [MindfulBot – Mental Health Chatbot](https://www.linkedin.com/in/bimal-gayali-76085521a/) · [Frontend](https://github.com/Bimal2002/MindFull_chatbot_Frontend) · [Backend](https://github.com/Bimal2002/MindFull_chatbot_Backend) | Full-stack AI chatbot with sentiment analysis, PHQ-9/GAD-7 assessments, and automated scoring. | React, Node.js, NLP |
| [BTP-I: Bengali Handwritten Character Recognition](https://github.com/Bimal2002/BTP-I) | Comparative study of CNN variants and lightweight pretrained models for Bengali handwriting. | Python, CNN, Transfer Learning |
| [BTP-II: Forest Fire Management & Reforestation](https://github.com/Bimal2002/BTP-II) | MDP and multi-objective reinforcement learning for forest fire management and reforestation. | Python, RL, Optimization |
| [MTP-I: Vision Transformer & Swin Experiments](https://github.com/Bimal2002/mtpwork) | Deep learning experiments using ViT/Swin-style models with SVD and CLAHE preprocessing. | Python, PyTorch, ViT/Swin |
| [MTP-II: Garbage Classification with ViTs](https://github.com/Bimal2002/MTP-II) | Waste image classification with Vision Transformers, adaptive loss optimization, and train-val tuning. | Python, PyTorch, Vision Transformers |

## Technical Skills

<table>
<tr><td width="150" valign="middle"><strong>Languages</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=js,ts,py,java,cpp,c,html,css&theme=dark" height="36" alt="Languages" /></a></td></tr>
<tr><td width="150" valign="middle"><strong>Frontend</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=react,nextjs,redux,vite,tailwind&theme=dark" height="36" alt="Frontend" /></a> <img src="https://img.shields.io/badge/RTK%20Query-764ABC?style=flat-square&logo=redux&logoColor=white" height="22" alt="RTK Query" /> <img src="https://img.shields.io/badge/React%20Hook%20Form-EC5990?style=flat-square&logo=reacthookform&logoColor=white" height="22" alt="React Hook Form" /> <img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" height="22" alt="Zod" /></td></tr>
<tr><td width="150" valign="middle"><strong>Backend</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=nodejs,express,spring,fastapi&theme=dark" height="36" alt="Backend" /></a> <img src="https://img.shields.io/badge/REST%20APIs-0A66C2?style=flat-square" height="22" alt="REST APIs" /> <img src="https://img.shields.io/badge/Webhooks-FF6C37?style=flat-square" height="22" alt="Webhooks" /> <img src="https://img.shields.io/badge/Background%20Jobs-DC382D?style=flat-square&logo=redis&logoColor=white" height="22" alt="Background Jobs" /> <img src="https://img.shields.io/badge/Microservices-009688?style=flat-square" height="22" alt="Microservices" /></td></tr>
<tr><td width="150" valign="middle"><strong>Databases & ORM</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,mysql&theme=dark" height="36" alt="Databases" /></a> <img src="https://img.shields.io/badge/Sequelize-52B0E7?style=flat-square&logo=sequelize&logoColor=white" height="22" alt="Sequelize" /> <img src="https://img.shields.io/badge/Migrations%20%26%20Data%20Modeling-316192?style=flat-square&logo=postgresql&logoColor=white" height="22" alt="Migrations" /></td></tr>
<tr><td width="150" valign="middle"><strong>Cloud & DevOps</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=aws,gcp,docker,kubernetes,githubactions,terraform,linux,nginx&theme=dark" height="36" alt="DevOps" /></a> <img src="https://img.shields.io/badge/AWS%20S3%20%C2%B7%20SES%20%C2%B7%20SNS%20%C2%B7%20SQS-232F3E?style=flat-square&logo=amazonaws&logoColor=white" height="22" alt="AWS S3/SES/SNS/SQS" /> <img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white" height="22" alt="CI/CD" /></td></tr>
<tr><td width="150" valign="middle"><strong>Payments & Integrations</strong></td><td valign="middle"><img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" height="22" alt="Stripe" /> <img src="https://img.shields.io/badge/Stripe%20Terminal-635BFF?style=flat-square&logo=stripe&logoColor=white" height="22" alt="Stripe Terminal" /> <img src="https://img.shields.io/badge/Nuvei-FF6A00?style=flat-square" height="22" alt="Nuvei" /> <img src="https://img.shields.io/badge/Payment%20Routing%20%26%20Refunds-0A66C2?style=flat-square" height="22" alt="Refunds & Routing" /> <img src="https://img.shields.io/badge/Recurring%20Billing-009688?style=flat-square" height="22" alt="Recurring Billing" /></td></tr>
<tr><td width="150" valign="middle"><strong>AI/ML & Data</strong></td><td valign="middle"><img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" height="22" alt="OpenAI" /> <img src="https://img.shields.io/badge/RAG%20%26%20Embeddings-009688?style=flat-square" height="22" alt="RAG" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" height="22" alt="LangChain" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" height="22" alt="Hugging Face" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" height="22" alt="PyTorch" /> <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white" height="22" alt="TensorFlow" /> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" height="22" alt="scikit-learn" /> <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" height="22" alt="Pandas" /> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" height="22" alt="OpenCV" /></td></tr>
<tr><td width="150" valign="middle"><strong>Testing</strong></td><td valign="middle"><img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" height="22" alt="Playwright" /> <img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white" height="22" alt="Vitest" /> <img src="https://img.shields.io/badge/React%20Testing%20Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white" height="22" alt="React Testing Library" /> <img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white" height="22" alt="Jest" /></td></tr>
<tr><td width="150" valign="middle"><strong>Deep Learning Architectures</strong></td><td valign="middle"><img src="https://img.shields.io/badge/CNN%20(ResNet)-3776AB?style=flat-square" height="22" alt="CNN" /> <img src="https://img.shields.io/badge/RNN-4285F4?style=flat-square" height="22" alt="RNN" /> <img src="https://img.shields.io/badge/Transformers%20(ViT%2C%20Swin)-5C3EE8?style=flat-square" height="22" alt="Transformers" /> <img src="https://img.shields.io/badge/Reinforcement%20Learning-FF6F00?style=flat-square" height="22" alt="Reinforcement Learning" /></td></tr>
<tr><td width="150" valign="middle"><strong>Tools</strong></td><td valign="middle"><a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=git,github,postman,vscode&theme=dark" height="36" alt="Tools" /></a> <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" height="22" alt="Jupyter" /></td></tr>
</table>

## GitHub Stats

<div align="center">
<img src="https://streak-stats.demolab.com/?user=Bimal2002&theme=tokyonight&hide_border=true" width="62%" alt="GitHub Streak" />
</div>

## Coding Profiles

<div align="center">
<a href="https://leetcode.com/u/coderBimal/"><img src="https://leetcard.jacoblin.cool/coderBimal?theme=dark&font=syne&ext=activity" alt="LeetCode Stats" width="46%" /></a>
<a href="https://www.geeksforgeeks.org/profile/bimalgayali"><img src="https://gfgstatscard.vercel.app/bimalgayali?theme=dark" alt="GeeksforGeeks Stats" width="46%" /></a>
</div>

## Education

**Indian Institute of Technology, Kharagpur**
BS-MS, Mathematics and Computing · 2021 – 2026

*Relevant coursework:* Data Structures & Algorithms, AI & ML, Big Data Analysis, Database Systems, Statistical Inference, Computational Statistics, Nonparametric Inference, Probability & Statistics.

## Certifications & Learning

- Fullstack Web Development
- Python and SQL for Data Science
- Supervised Machine Learning: Regression and Classification
- Linear Algebra for Machine Learning and Data Science
- Exploratory Data Analysis with Python

## Let's Connect

I'm open to SDE opportunities, full-stack and SaaS projects, AI/ML applications, DevOps work, and research collaborations.

- Email: [bimalgayali@gmail.com](mailto:bimalgayali@gmail.com)
- LinkedIn: [bimal-gayali](https://www.linkedin.com/in/bimal-gayali-76085521a/)
- Instagram: [@bimal.os](https://www.instagram.com/bimal.os/)

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7B2FF7,100:0A66C2&height=120&section=footer" width="100%" alt="" />
</div>
