<h1 align="center">Hi, I'm Dhruv Shelke 👋</h1>

<p align="center">
  <b>Full-Stack Software Engineer &amp; AI Systems Builder</b><br>
  Production-grade platforms at the intersection of modern web and machine intelligence.
</p>

<p align="center">
  <a href="https://dhruvshelke-portfolio.netlify.app/">Portfolio</a> •
  <a href="https://www.linkedin.com/in/dhruv-j-shelke/">LinkedIn</a> •
  <a href="https://github.com/Dhruvshelke15">GitHub</a> •
  <a href="mailto:dhruvshelke588@gmail.com">Email</a>
</p>

---

## About Me

I'm a software engineer finishing my **MS in Computer Science at UT Dallas** (May 2026), with 3 years of experience building full-stack and AI-integrated systems across three production roles. I work fluently across React/TypeScript frontends, Node and Python backends, and PyTorch-based ML systems.

A few things I've shipped along the way:

- Scaled an edtech platform to **2,500 concurrent sessions** on launch day
- Containerized multi-stack services across **12+ client deployments**
- Built an LLM evaluation pipeline scoring **1,200+ NLP model outputs**
- Cut average API response time by **38%** through targeted load testing

I'm actively looking for software engineering, full-stack, and AI/ML roles where I can ship products that matter.

---

## Tech Stack

**Languages**
TypeScript, JavaScript ES6+, Python, Java, C++, SQL, PHP

**Frontend**
React, Next.js, Tailwind CSS, shadcn/Radix UI, Three.js, Framer Motion, PWAs, Webpack

**Backend &amp; APIs**
Node.js, Hono, FastAPI, Spring Boot, Django, Flask, tRPC, GraphQL, REST, WebSocket, Microservices

**AI / ML**
PyTorch, Hugging Face Transformers, LangChain, scikit-learn, NLTK, pandas, NumPy, Prompt Engineering, LLM Evaluation

**Databases &amp; Caching**
PostgreSQL, MongoDB, Redis, MySQL, DynamoDB, Neon, SQL Server, Drizzle ORM

**Cloud &amp; DevOps**
AWS (Lambda, DynamoDB, Cognito, S3, CloudFront), Cloudflare Workers, Docker, Kubernetes, GitHub Actions CI/CD, GCP, Vercel

**Security &amp; Auth**
JWT, OAuth 2.0, Better Auth, Auth0, Clerk, Firebase Auth, HTTPS/TLS, API Gateway

---

## Currently Building

### Viator — A Full-Stack Trip Planning Platform

A modern itinerary planner where you build trips day by day, from sunrise temples to midnight street food. Features a live 3D globe with animated trip markers, a polished glassmorphic UI with light and dark themes, and a clean multi-day itinerary builder.

Built as a pnpm monorepo with an end-to-end type-safe stack: a tRPC API over Hono, Drizzle ORM against Neon Postgres, and Better Auth for email and password sessions. Deployable to Cloudflare Workers, with a React 19 frontend on Vercel.

`React 19` · `tRPC` · `Hono` · `Drizzle ORM` · `Neon Postgres` · `Better Auth` · `Three.js` · `Cloudflare Workers`

> Status: in active development. Authentication and itinerary CRUD are live; map integrations and richer scheduling are next.

---

## Featured Projects

### Veritas— Evaluation-first RAG document Q&A

Chunk-level citations validated server-side against retrieved context, so hallucinated references get dropped and the system refuses to answer when grounding is insufficient. A TensorFlow query-intent classifier rejects out-of-scope questions before retrieval to cut wasted LLM calls, and a golden-set evaluation harness runs in CI and fails the build when retrieval hit rate drops.

`Python` `FastAPI` `LangChain` `ChromaDB` `TensorFlow` `React` `TypeScript`

[Live demo](https://veritas-coral-eight.vercel.app/)

### Pecunia — Serverless Finance Tracker with AI Insights

A full-stack personal finance app on AWS with real-time AI chat and three AI-powered insight cards: a Financial Health Score, a Cash Flow Forecast, and a Spending Personality profile, all powered by Claude Haiku through Secrets Manager-secured calls. The backend runs on Lambda with DynamoDB and Cognito, fronted by CloudFront. Includes cursor-based pagination, optimistic React Query updates, GSI-backed category filtering, and a GitHub Actions CI/CD pipeline using OIDC to eliminate long-lived AWS credentials.

`React` · `TypeScript` · `AWS CDK` · `Lambda` · `DynamoDB` · `Cognito` · `Claude Haiku` · `Recharts`
[Live demo](https://d2oty01tevvr27.cloudfront.net)

### ZeroWall — Serverless Zero-Trust API Gateway

A zero-trust gateway on AWS built around a single principle: never trust, always verify. Every request is authenticated, authorized via RBAC, rate-limited, and audit-logged before it reaches any business logic. A Lambda authorizer verifies Cognito JWTs against rotating JWKS keys, a per-user DynamoDB rate limiter enforces request ceilings, and a scheduled anomaly checker scans the audit log for brute-force and multi-IP patterns, publishing findings to SNS. Includes a full CloudWatch monitoring dashboard and a 10-scenario attack simulation suite.

`Python 3.12` · `AWS Lambda` · `API Gateway` · `DynamoDB` · `Cognito` · `CloudWatch` · `EventBridge` · `SNS`

### NL2SQL — Text-to-SQL Model Benchmarking

A comparative study of T5-Small, T5-Base, and Code Llama 7B on the text-to-SQL task, evaluating zero-shot and instruction-tuned prompting to quantify accuracy and latency trade-offs. Automated BLEU and exact-match scoring across query complexity tiers identified Code Llama 7B as the strongest model for multi-join SQL.

`PyTorch` · `Hugging Face` · `T5` · `Code Llama` · `BLEU`

### docereAI — PyTorch Course Assistant

A virtual teaching assistant that answers student questions using an intent-classification neural network built from scratch in PyTorch. A FastAPI backend serves the model, runs sentiment analysis on incoming queries, and persists everything to SQL Server, with a confidence threshold that gracefully falls back when the model is unsure.

`PyTorch` · `FastAPI` · `NLTK` · `SQLAlchemy` · `SQL Server`

### 3D Reconstruction from Structure from Motion

A complete incremental SfM pipeline built from scratch in Python that turns a set of 2D photographs into a sparse 3D point cloud with estimated camera poses. On the Middlebury DinoRing dataset it registers all 48 cameras, triangulates over 3,000 points, and reaches a **0.17px** mean reprojection error after bundle adjustment. Includes a SIFT versus ORB ablation study.

`Python` · `OpenCV` · `NumPy` · `SciPy` · `PyVista`

### 3D Developer Portfolio

An interactive portfolio with a custom Three.js star field, animated floating metric cards, and smooth Framer Motion transitions, deployed through a GitHub Actions CI/CD pipeline to Netlify.

`React` · `Three.js` · `Framer Motion` · `Tailwind CSS` · `Vite`
[Live site](https://dhruvshelke-portfolio.netlify.app/)

---

## Experience

**Graduate Assistant** — UT Dallas ECS · Aug 2025 – May 2026
Built a load-testing framework for a PyTorch REST API and an evaluation pipeline scoring 1,200+ NLP outputs, surfacing 90% of recurring failure patterns.

**Full Stack Engineer** — Mr Siva Science Tutors · Aug 2023 – Aug 2024
Architected an edtech platform from zero to 2,500 concurrent sessions on a React, TypeScript, Node.js, and MongoDB stack, with Redis caching and a Jest plus Cypress QA layer.

**Software Engineer** — Madaari Communications · Jul 2022 – Aug 2023
Containerized Java, Spring Boot, Django, and Node.js services with Docker and Kubernetes across 12+ client platforms, migrated legacy SOAP to REST, and improved LCP by 57%.

---

## Education

**MS, Computer Science** — University of Texas at Dallas (Aug 2024 – May 2026)
Intelligent Systems track, focused on AI, machine learning, and data science; NLP, Algorithm Analysis

**BE, Electronics Engineering** — University of Mumbai (Graduated June 2023)
**Computer Science Track, Advanced Database Systems, Operating Systems, Computer Networks, Data Structures and Algortihms
**---

<p align="center">
  <i>Open to roles starting May 2026. Let's build something.</i>
</p>
