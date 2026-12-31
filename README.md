<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/banner-still.jpg">
  <img src="./assets/banner.webp" width="100%" alt="3D scene of a developer's desk at dusk. The name Devam Dixit glows in giant letters over the Mumbai skyline and the Sea Link bridge. Screens on the desk show code, an agent graph, the InfoTech shop website and tree detection results.">
</picture>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/type-intro-small.svg">
  <img src="./assets/type-intro.svg" width="100%" alt="I build multi-agent systems, retrieval over real documents, guardrails for AI, and tests that try to break it.">
</picture>

# Software engineer, AI systems

I'm Devam, a software engineer in Mumbai. I build AI agents, and the parts around them that decide whether people can rely on them: retrieval, guardrails, testing, monitoring and deployment.

I work at Mphasis, run a live AI product for my family's computer shop, and published a first-author paper on counting trees from satellite images.

**[LinkedIn](https://linkedin.com/in/devamdixit)** &nbsp;&nbsp; **[Email](mailto:devamdixit16@gmail.com)** &nbsp;&nbsp; **[Published paper](https://doi.org/10.3844/jcssp.2026.1100.1112)**

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-infotech-small.svg">
  <img src="./assets/head-infotech.svg" width="100%" alt="InfoTech-Next">
</picture>
</h3>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/infotech-next-still.jpg">
  <img src="./assets/infotech-next.webp" width="100%" alt="The live InfoTech shop website on a laptop, moving from the shop front to the laptop counter and the repair bench.">
</picture>

**The website, AI assistant and admin for a real computer shop. Live at [infotechsys.in](https://infotechsys.in).**

Customers ask in English, Hindi or Marathi, typed or spoken. The assistant answers from the shop's real stock and guides, and turns buying and repair requests into leads and tickets for the owner. I designed and built all of it.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/chat-infotech-small.svg">
  <img src="./assets/chat-infotech.svg" width="100%" alt="Example: a customer asks about a cracked laptop screen in English, Hindi and Marathi. Each message is screened, matched to stock and guides, checked, and becomes a repair ticket.">
</picture>

- **It keeps answering when a model fails.** Groq hands over to Gemini, then Mistral, even if the quota runs out mid-reply.
- **Both sides are checked.** Messages are screened before they reach the model, and answers are checked before they reach the customer.
- **Changes have to earn their way in.** A prompt or model change must pass the critical test cases on real models before it merges. The full set of 34 runs every week, and 15 of those try to break the assistant.
- **Vendors are replaceable.** The core only knows interfaces, so swapping a provider means writing one adapter.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/relay-infotech-small.svg">
  <img src="./assets/relay-infotech.svg" width="100%" alt="If Groq fails mid-reply, Gemini continues, then Mistral. 34 test cases run every week: 15 customer scenarios, 15 attacks and 4 past bugs.">
</picture>

`Next.js` `TypeScript` `Supabase pgvector` `Vercel AI SDK` `Redis` `Langfuse`

**[Code](https://github.com/Devam45/infotech-next)** &nbsp;&nbsp; **[Live site](https://infotechsys.in)**

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-nomadfinance-small.svg">
  <img src="./assets/head-nomadfinance.svg" width="100%" alt="NomadFinance">
</picture>
</h3>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/nomadfinance-still.jpg">
  <img src="./assets/nomadfinance.webp" width="100%" alt="The live NomadFinance app on a monitor and a phone. Light travels along the money transfer routes on its globe.">
</picture>

**A financial safety net for migrant workers, built by a team of three for the Google Cloud AI Builder Cup 2026.**

It checks job contracts against local labour law, shows what sending money home really costs, and explains scam messages, in six languages. It covers six money transfer routes across Asia-Pacific.

- **My part:** I set up the FastAPI backend, the Gemini client and sign-in, then built the contract analysis pipeline, much of Scam Check, and the Financial Coach's chat and guardrails.
- **How it held up:** on the team's own test sets, Scam Check sorted all 120 labelled messages correctly and resisted all 15 prompt-injection attacks.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/scam-nomadfinance-small.svg">
  <img src="./assets/scam-nomadfinance.svg" width="100%" alt="Example: Scam Check reads a message that asks for money to release a work visa and marks it as a likely scam. On the team test sets it sorted all 120 messages correctly and resisted all 15 prompt attacks.">
</picture>

`FastAPI` `Gemini` `React` `Firestore vector search` `Cloud Run` `GitHub Actions`

**[Code](https://github.com/google-ai-builder-cup/NomadFinance)** &nbsp;&nbsp; **[Live app](https://nomadfinance-prod.web.app)**

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-trees-small.svg">
  <img src="./assets/head-trees.svg" width="100%" alt="Counting trees from satellite images">
</picture>
</h3>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/tree-research-still.jpg">
  <img src="./assets/tree-research.webp" width="100%" alt="A 3D point-cloud forest. A band of light sweeps through and detection frames lock onto the trees.">
</picture>

**First-author paper: [Deep Learning and Image Analytics for Forest Land Management](https://doi.org/10.3844/jcssp.2026.1100.1112), Journal of Computer Science 22(3), 2026.**

Counting trees by hand is slow. We trained YOLOv8 to find and count them in satellite images, and a custom CNN to identify ten species from their leaves.

| Task | Our model | Result | Compared with |
|---|---|---|---|
| Finding trees | YOLOv8 | 0.91 precision, 0.87 mAP@50 | YOLOv5: 0.90 precision, 0.83 mAP@50 |
| Naming the species | Custom CNN | 87% test accuracy | ResNet-50: 82%, MobileNetV2: 81% |

I'm also an appointed reviewer for the same journal, with four peer reviews completed.

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-work-small.svg">
  <img src="./assets/head-work.svg" width="100%" alt="At work">
</picture>
</h3>

**Mphasis, Associate Software Engineer.** Full time since September 2025, after an internship from March to June 2025. Client names stay private.

- **HR and IT assistant for enterprises.** A multi-agent system that routes each question to the right agent. I built the guardrails before and after the model, the limits on what an agent may do alone (risky actions wait for a person), and the tracing and dashboards. I also moved it from development to production on Azure.
- **Claims assessment pipeline.** Five agents read photos and documents and work out a decision. I built it with two colleagues: my parts were the API base and the conversation, decision and notification agents, then storage, secrets and containers for the move to AWS.
- **Client presentations.** I build early versions of new ideas, then present them to client CTOs and senior leaders.

<picture>
  <source media="(max-width: 600px)" srcset="./assets/work-approval-small.svg">
  <img src="./assets/work-approval.svg" width="100%" alt="Example: a request to reset an account password is screened, routed to the right agent, held until a person approves it, then the answer is checked and sent.">
</picture>

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-tools-small.svg">
  <img src="./assets/head-tools.svg" width="100%" alt="Tools I use">
</picture>
</h3>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/tools-scroll-small.svg">
  <img src="./assets/tools-scroll.svg" width="100%" alt="Tools: AI: LangGraph, RAG, Azure OpenAI, Gemini, YOLOv8, OCR, Langfuse; Backend: Python, FastAPI, Java, Spring Boot, PostgreSQL, Redis, ChromaDB, pgvector; Frontend: TypeScript, React, Next.js, Angular; Cloud: Azure, AWS, Google Cloud, Docker, GitHub Actions, Grafana">
</picture>

<details>
<summary>The same list as text</summary>

| | |
|---|---|
| **AI** | LangGraph, RAG, Azure OpenAI, Gemini, YOLOv8, OCR, Langfuse |
| **Backend** | Python, FastAPI, Java, Spring Boot, PostgreSQL, Redis, ChromaDB, pgvector |
| **Frontend** | TypeScript, React, Next.js, Angular |
| **Cloud** | Azure, AWS, Google Cloud, Docker, GitHub Actions, Grafana |

</details>

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-year-small.svg">
  <img src="./assets/head-year.svg" width="100%" alt="2026 on GitHub">
</picture>
</h3>

<picture>
  <source media="(max-width: 600px)" srcset="./assets/year-2026-small.svg">
  <img src="./assets/year-2026.svg" width="100%" alt="2026 on GitHub: 448 contributions on 65 days, 175 public pull requests, 24 contributions on the best day, 7 October. Drawn as a skyline with one lit window for each contribution.">
</picture>

<br>

<h3>
<picture>
  <source media="(max-width: 600px)" srcset="./assets/head-education-small.svg">
  <img src="./assets/head-education.svg" width="100%" alt="Education">
</picture>
</h3>

**B.Tech in Computer Engineering, Honours in Data Science.** K. J. Somaiya Institute of Technology, University of Mumbai, 2025. CGPA 9.46/10.

**Certificates:** Google Cloud AI Builder Cup 2026 (participation), AWS Academy Cloud Foundations, Supervised Machine Learning and Neural Networks (DeepLearning.AI), Google AI Essentials.
