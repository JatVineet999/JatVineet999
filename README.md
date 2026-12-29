<h2>Hi, I'm Vineet Kumar Pilania 👋</h2>

I'm a full stack software engineer in Delhi, India. For the past 2+ years I've been building SaaS products on AWS with .NET, Node.js and Vue.js, and lately a lot of LLM features that run in production.

I work remotely for **Innotrail (MentoMind)**, a US-based EdTech platform for SAT, ACT and PSAT prep with 500+ customers. A feature I pick up usually goes through my hands from the Vue.js screen down to the serverless backend on AWS, and out through the CI/CD pipeline.

### What I've built at MentoMind

**AI and LLM features**
- **LLM question-extraction pipeline** (Node.js, OpenAI API), built end to end. It turns uploaded test PDFs into structured questions. I replaced the sequential flow with bounded parallel chunk processing, retries, idempotent writes and DynamoDB progress tracking, which cut extraction time by over 70%.
- **Scoring engine redesign** for SAT, ACT and PSAT tests, including a cleanup of its legacy code, plus **AI answer-checking, question-generation and chatbot** features.

**Backend and cloud**
- **Serverless analytics platform** (.NET, AWS Lambda, DynamoDB, S3) for cohort, engagement, failure and AI-cost insights. Compressed S3 snapshots, freshness-based caching and distributed refresh locks took dashboards from about 90 seconds to near-instant.
- **30+ REST API endpoints** in .NET for a course-design platform: courses, topic hierarchies, question banks, problem sets and a full-length test builder that creates sections automatically.
- **Config-driven test-accommodation engine** across .NET, Python and Vue.js, with a shared resolver for per-course extended time. I traced 502 timeouts through CloudWatch logs and fixed them by batching DynamoDB reads.
- **Production reporting Lambdas** for account health, score improvement and license usage. I turned their results into tiered sales target lists for win-back and first-purchase outreach.

**SaaS platform and DevOps**
- **White-label capabilities** for a platform serving 500+ customers, across Vue.js, .NET, Stripe webhooks and AWS Lambda: custom branding, domains, subscriptions, tenant-level permissions and event-driven onboarding through DynamoDB Streams.
- **CI/CD**: containerized the Node.js service with multi-stage Docker builds, with releases through GitHub Actions to Amazon ECR and ECS/Fargate using OIDC-based AWS authentication.

**Reports and analytics**
- **Automated post-test PDF score reports** on AWS Lambda, with ECharts charts of performance by difficulty, content domain and time, rendered in each customer's brand theme.
- **GA4 and Google Tag Manager product analytics** for an AI video-generation app (Nuxt, TypeScript): the full funnel from acquisition to playback and signup, per-tenant tracking for white-label customers, and filtering of sensitive data.

The code for all of this is in private company repositories, so you won't find it here. My commit activity is on my work account, [@pilaniaVineet](https://github.com/pilaniaVineet). This account is for my personal projects.

### Before MentoMind

I was a full stack developer at Tezo (formerly Technovert) in Hyderabad, where I worked across the whole stack. On the frontend I built responsive interfaces in Angular and React with TypeScript, JavaScript, HTML and CSS. On the backend I wrote ASP.NET Web API services in C#, backed by SQL Server and Entity Framework, and wrote SQL queries for the data layer.

### Education

B.Tech in Computer Science and Engineering, KIIT (2020 to 2024)

### Tech I work with

**Languages and frameworks**

<p>
  <img src="https://skillicons.dev/icons?i=js,ts,cs,dotnet,py,c,cpp,nodejs,vue,angular,react,html,css&perline=13" alt="JavaScript, TypeScript, C#, .NET, Python, C, C++, Node.js, Vue.js, Angular, React, HTML, CSS" />
</p>

**Cloud and DevOps**

<p>
  <img src="https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white" alt="AWS Lambda" />
  <img src="https://img.shields.io/badge/API_Gateway-FF4F8B?style=for-the-badge&logo=amazonapigateway&logoColor=white" alt="API Gateway" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white" alt="Amazon S3" />
  <img src="https://img.shields.io/badge/ECS_Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="ECS Fargate" />
  <img src="https://img.shields.io/badge/CloudWatch-FF4F8B?style=for-the-badge&logo=amazoncloudwatch&logoColor=white" alt="CloudWatch" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

**AI and LLMs**

<p>
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/LLM_Integration-000000?style=for-the-badge&logo=openai&logoColor=white" alt="LLM Integration" />
  <img src="https://img.shields.io/badge/Prompt_Engineering-10A37F?style=for-the-badge&logo=openai&logoColor=white" alt="Prompt Engineering" />
</p>

**Data and tools**

<p>
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Google_Analytics_4-E37400?style=for-the-badge&logo=googleanalytics&logoColor=white" alt="GA4" />
  <img src="https://img.shields.io/badge/Tag_Manager-246FDB?style=for-the-badge&logo=googletagmanager&logoColor=white" alt="Google Tag Manager" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
</p>

### Reach me

<a href="https://www.linkedin.com/in/jatvineet999/">LinkedIn</a> · <a href="mailto:pilaniavineet@gmail.com">pilaniavineet@gmail.com</a>
