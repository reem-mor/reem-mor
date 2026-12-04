<div align="center">

# Hi, I'm Re'em Mor 👋

### Generative AI Engineer @ Amdocs | Building Agentic AI Systems & Enterprise AI Solutions | Software Engineer

<a href="https://github.com/reem-mor/peter-pan">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&duration=3500&pause=1000&color=20C997&center=true&vCenter=true&repeat=true&width=660&height=64&lines=Engineering+AI+that+holds+up+in+production;Building+multi-agent+systems+for+enterprise+workflows;Evidence+first.+Guardrails+always.+Humans+in+control." alt="Animated headline: Engineering AI that holds up in production" width="100%" />
</a>

<br />

<a href="https://reemmor.dev">
  <img alt="Portfolio website" src="https://img.shields.io/badge/Portfolio-reemmor.dev-111111?style=for-the-badge&logo=framer&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/reemmor/">
  <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="mailto:hello@reemmor.dev">
  <img alt="Email hello@reemmor.dev" src="https://img.shields.io/badge/Email-hello%40reemmor.dev-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://github.com/reem-mor/peter-pan">
  <img alt="Flagship project: PETER PAN" src="https://img.shields.io/badge/Flagship-PETER_PAN-6E40C9?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

---

## 👨‍💻 From production incidents to enterprise AI

I'm a **Generative AI Engineer at Amdocs (amaiz / Cognitive Core)**, working on a **multi-agent AI platform for enterprise telecom billing and customer care**. My work connects **LLM orchestration and MCP integrations** with backend APIs, Python validation, business rules, and automated test scenarios across critical customer and billing entities.

Before AI engineering, I worked in **SRE, DevOps, and production operations at Evoke (888 Holdings)**. Being close to real incidents shaped how I build software: reliability cannot be added after the demo.

> **My engineering bias:** A model can propose. The system must verify. The operator stays in control.

**B.Sc. Computer Science**, The Open University of Israel (GPA 91).

## 🚀 Featured: [PETER PAN](https://github.com/reem-mor/peter-pan)

**Predictive · Agentic · Navigator**  
*An incident-intelligence platform for SRE, DevOps, and production operations.*

Monitoring data is fragmented across alerts, logs, deployments, service context, and runbooks. **PETER PAN** is designed to bring that evidence together into a structured, explainable incident story with suggested investigative steps and explicit human review.

<div align="center">

<a href="https://github.com/reem-mor/peter-pan">
  <img alt="View PETER PAN source" src="https://img.shields.io/badge/VIEW_SOURCE-PETER_PAN-159A86?style=for-the-badge&logo=github&logoColor=white" />
</a>
<a href="https://github.com/reem-mor/peter-pan/blob/main/docs/ARCHITECTURE.md">
  <img alt="Explore PETER PAN architecture" src="https://img.shields.io/badge/EXPLORE-ARCHITECTURE-2563EB?style=for-the-badge" />
</a>
<a href="https://github.com/reem-mor/peter-pan/blob/main/docs/TESTING.md">
  <img alt="Explore testing and evaluations" src="https://img.shields.io/badge/READ-TESTING_%26_EVALS-6441A5?style=for-the-badge" />
</a>

</div>

**What I focused on building**

- **Agent systems:** Python, FastAPI, n8n orchestration, bounded LangGraph execution, and retrieval over operational knowledge.
- **Evidence over hallucination:** source-backed analysis, deterministic input/output guardrails, evaluation, and safe fallback behavior.
- **Production-minded controls:** read-only defaults, human approval for potentially mutating actions, observability, and usage visibility.

<details>
<summary><b>🧭 See the incident flow and architecture decisions</b></summary>

```mermaid
flowchart TD
    A[Incident alert] --> B[Collect operational evidence]
    B --> C[Retrieve knowledge and correlate context]
    C --> D[Agent reasoning and structured analysis]
    D --> E{Valid evidence and guardrails?}
    E -->|Yes| F[Cited incident assessment]
    E -->|No| G[Safe fallback or request more evidence]
    F --> H[Human-reviewed action preview]
```

**Design decisions:** deterministic safety policies override LLM-generated claims; incident conclusions require traceable evidence; risky actions are never automatically executed by the model. The repository explicitly separates existing functionality from roadmap targets.

</details>

### The work behind PETER PAN

[PITER AiOps](https://github.com/reem-mor/piter-aiops) was its earlier incident-triage foundation, integrating an AWS Bedrock Agent, runbook RAG, four Lambda action groups, and escalation previews. PETER PAN expands the product direction into a broader incident-intelligence architecture.

## 🧩 Other selected engineering projects

**🔎 [HINDSIGHT - Document Intelligence](https://github.com/reem-mor/hindsight)**  
Processes cybersecurity documents with **Gemini, n8n, and FastAPI**. Deterministic backend rules handle severity, data sensitivity, and routing rather than trusting free-form model output.

**🤖 [Course Assistant Bot - Agentic Workflow Automation](https://github.com/reem-mor/course-assistant-bot)**  
Bilingual Telegram assistant with **async Python, LangGraph routing, SQLAlchemy/Alembic, Docker, and automated tests**, integrating scheduling, learning content, and administrative workflows.

<details>
<summary><b>📚 More code: early RAG projects, AI experiments and DevOps practice</b></summary>

- [AI Engineering Portfolio](https://github.com/reem-mor/ai-engineering-portfolio) - experiments and coursework that grew into standalone projects.
- [PITER AiOps](https://github.com/reem-mor/piter-aiops) - the earlier incident-triage product.

</details>

## 🛠️ Tools I use to build and operate systems

<div align="center">

<img src="https://skillicons.dev/icons?i=python,java,ts,fastapi,nodejs,react,nextjs,postgres&perline=8" alt="Software and backend: Python, Java, TypeScript, FastAPI, Node.js, React, Next.js, PostgreSQL" width="470" />

<br />

<img src="https://skillicons.dev/icons?i=aws,docker,kubernetes,terraform,linux,git,github,grafana&perline=8" alt="Cloud and operations: AWS, Docker, Kubernetes, Terraform, Linux, Git, GitHub, Grafana" width="470" />

</div>

**AI engineering:** Agentic AI · MCP · RAG · LangGraph · LangChain · AWS Bedrock · n8n · LLM evaluations · guardrails  
**Software engineering:** Python · Java · TypeScript · FastAPI · REST APIs · SQL · pytest · backend integrations  
**Cloud & reliability:** AWS · Docker · Kubernetes · Terraform · CI/CD · Grafana · incident response

<details>
<summary><b>🎓 Education and additional training</b></summary>

- **B.Sc. Computer Science**, The Open University of Israel (GPA 91).
- **AI-Augmented Software Engineering**, Amdocs / Lab17 (2026) - 180-hour project-based program.
- **AI Agents & LLM Integration**, Lab17 (2025).

</details>

---

<div align="center">

### ☕ Still building

<img src="./reem_mor_agentic_ai_workspace.gif" alt="Re'em Mor - Agentic AI Engineering Workspace" width="560" />

<br />

*Evidence first. Safe by design. Built for real-world systems.*

<a href="https://www.linkedin.com/in/reemmor/">
  <img alt="Connect on LinkedIn" src="https://img.shields.io/badge/Let's_connect-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>

</div>
