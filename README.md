# Hi, I'm Dhruv 👋

**Full-Stack & AI/ML Engineer** · MS Computer Science, UT Dallas

I build production web applications and LLM-powered systems. Most recently: an evaluation-first RAG pipeline, and a serverless finance app with Claude integrated for insights.

🔗 [Portfolio](https://dhruvshelke-portfolio.netlify.app/) · [LinkedIn](https://linkedin.com/in/dhruv-j-shelke) · dhruvshelke588@gmail.com

---

## 🚀 What I've shipped

**[Veritas](https://github.com/Dhruvshelke15/veritas)** — Evaluation-first RAG document Q&A
`Python` `FastAPI` `LangChain` `ChromaDB` `TensorFlow` `React` `TypeScript`
Chunk-level citations validated server-side against retrieved context, so hallucinated references get dropped and the system refuses to answer when grounding is insufficient. A TensorFlow query-intent classifier rejects out-of-scope questions before retrieval to cut wasted LLM calls, and a golden-set evaluation harness runs in CI and fails the build when retrieval hit rate drops.

**[Pecunia](https://d2oty01tevvr27.cloudfront.net/)** — Serverless finance tracker with AI insights
`React` `TypeScript` `AWS Lambda` `DynamoDB` `Cognito` `Claude API`
Real-time AI chat powered by Claude Haiku, with prompt engineering that grounds insights in the user's actual transaction data instead of generic advice. Cursor-based pagination, optimistic React Query updates, GSI-backed filtering, and a GitHub Actions pipeline using OIDC so there are no long-lived AWS credentials.

---

## 💼 Experience highlights

- Scaled an edtech platform **from zero to 2,500 concurrent sessions** as the sole full-stack engineer
- Cut **p95 database read latency from 250 ms to 30 ms** with Redis caching over normalized PostgreSQL
- Improved **LCP by 57% (4.2s → 1.8s)** across client PWAs
- Containerized backends across **12+ client platforms** with Docker and Kubernetes
- Built NLP evaluation pipelines scoring **1,200+ model outputs**, lifting answer relevance 27%

---

## 🛠️ Stack

**Languages** · C++ · TypeScript · Python · Java · SQL

**Frontend** · React · Next.js · Tailwind · Vite · Webpack · PWAs

**Backend** · Node.js · FastAPI · Spring Boot · Flask · REST · GraphQL

**AI/ML** · PyTorch · TensorFlow · LangChain · Hugging Face · scikit-learn · RAG · Prompt Engineering

**Data** · PostgreSQL · MongoDB · DynamoDB · Redis

**Cloud** · AWS (Lambda, DynamoDB, Cognito, S3, CloudFront) · Docker · Kubernetes · GitHub Actions

---

## 📊 Stats

![Dhruv's GitHub stats](https://github-readme-stats.vercel.app/api?username=Dhruvshelke15&show_icons=true&theme=tokyonight&hide_border=true)

![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Dhruvshelke15&layout=compact&theme=tokyonight&hide_border=true)

---

💬 Currently interested in full-stack and AI engineering roles. Happy to talk about anything I've built.
