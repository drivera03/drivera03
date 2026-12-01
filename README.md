# Hi, I'm Daniel 👋

Software Engineering student at the **University of Arizona** (B.S., graduating May 2027), based in Tucson, AZ. I build software that uses large language models, and I care about testing it properly.

**Looking for:** entry-level roles in AI / LLM applications or QA / test automation, in Tucson or remote, starting after May 2027.

## What I'm working on

- **OralBoards** (senior design, team lead of 5): a platform where AI examiners run mock oral board exams for surgical trainees. I lead the team and contribute to the exam engine and the AI integration. The repository is in a private organization, so the details are below instead of a pinned repo.
- **LLM research** with Prof. Steven Bethard at the University of Arizona

## Featured projects

### OralBoards: AI mock oral exam platform
*TypeScript, Python, Fastify, PostgreSQL, Redis, Docker*

A microservices platform where an AI examiner runs a timed oral exam against a clinician-authored case.

- The exam runs as a deterministic state machine in code. AI models only return judgments, and they never decide what happens next.
- Each AI step receives only the facts it needs, and a verification step blocks replies that would leak examiner-only information.
- Services talk through versioned OpenAPI contracts and signed short-lived service tokens, with CI checks on the generated types.
- Tested with fake databases and model clients, so the test suite runs without Docker.

### Saguaro Link: rural health check-in portal
*JavaScript, React, Node.js, Express, PostgreSQL, Auth0, Google Gemini, ElevenLabs*

🏆 **1st place, Best Understanding for Community HealthCare Needs, Hack Arizona 2026** (team of 3, 24 hours)

A bilingual (English/Spanish) portal that helps rural patients managing chronic conditions stay connected to their care team through voice, text, and picture-based check-ins. I built most of the React frontend, including the language switching, and helped with the ElevenLabs voice and Gemini insight features.

- [Repository](https://github.com/MasonNjos/HackAZ2026)
- [Devpost](https://devpost.com/software/YOUR-PROJECT-LINK)

### More projects
- [PROJECT NAME](https://github.com/YOUR-USERNAME/YOUR-REPO): one line on what it does and the tools used
- [Personal portfolio site](https://YOUR-PORTFOLIO-LINK): Next.js, Tailwind, shadcn/ui

## Tools I use

**Languages:** Python, TypeScript, JavaScript, Java, C++, C, C#
**Web and services:** React, Node.js, Express, Fastify, Spring Boot, REST APIs, OpenAPI
**Data and infrastructure:** PostgreSQL, Redis, Docker, Git, CI/CD
**Testing and quality:** Vitest, SonarQube, Postman, contract and schema testing
**AI:** LLM pipelines with vLLM, Google Gemini, prompt and judgment design

## Get in touch

- [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN)
- [Portfolio](https://YOUR-PORTFOLIO-LINK)
- Email: YOUR-EMAIL
