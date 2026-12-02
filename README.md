# Roman Petrov

**Senior QA Engineer / SDET | AI Agent Engineering | Software Quality & Evaluation**

I have 7+ years of professional experience in software quality engineering. As a QA Lead and SDET at Personify Health,
I tested web applications manually, built regression tests in Python, and used API responses, SQL, and logs to investigate failures across services.

My independent work spans applied AI, backend and full-stack development, and AI evaluation. I built a read-only
support agent and designed experiments to check whether an LLM's answers agree with the evidence it cites.

Massachusetts, USA · U.S. citizen

[LinkedIn](https://www.linkedin.com/in/rmpetrov/) · [rpetrovqa@gmail.com](mailto:rpetrovqa@gmail.com) · [Resume (PDF)](./Roman_Petrov_Resume.pdf)

## Featured Projects

### [OpsPilot — AI Operations Agent](https://github.com/rmpetrov/ai-operations-agent)

OpsPilot triages support queues, ranks them by risk, and links each recommendation to evidence a human can review.
For example, a reviewer can trace a recommendation to inspect an overdue ticket back to the queue count that triggered it.

- The Python runtime orchestrates a multi-stage workflow. It checks each structured tool call against the caller's queue
  and tool permissions before dispatching a read-only tool. An optional adapter supports the OpenAI Responses API.
- Deterministic rules rank queues from a single snapshot. The runtime validates recommendations against that evidence
  and fails closed if a required step fails, withholding the ranking and its supporting evidence.
- The backend uses FastAPI, PostgreSQL, and SQLAlchemy. The interactive React and TypeScript workspace includes an
  Evidence Explorer, execution traces, and an independent Evaluation Lab for comparing expected and observed outcomes.

The portfolio demo uses synthetic data and scripted offline executions. Its **11 recordings cover six operational scenarios**,
including one where the agent must deny access.

| What was checked | Recorded result |
| --- | --- |
| Two synthetic offline evaluation cohorts | **58/58 scenario gates passed** (32 triage, 26 legacy), including expected denials |
| Same backend regression suite on SQLite and migrated PostgreSQL | **1,576 passed on each database**, with four dialect-specific skips on each |
| Frontend regression in successful CI | **50 Vitest tests** and **14 Playwright tests** passed |

[v1.0.0 release](https://github.com/rmpetrov/ai-operations-agent/releases/tag/v1.0.0) · [Demo video (MP4)](https://github.com/rmpetrov/ai-operations-agent/releases/download/v1.0.0/opspilot-demo.mp4) · [Technical presentation (PowerPoint)](https://github.com/rmpetrov/ai-operations-agent/releases/download/v1.0.0/opspilot-technical.pptx)

### [Playwright TypeScript Quality Framework](https://github.com/rmpetrov/playwright-ts-quality-framework)

A TypeScript and Playwright suite tests the UI and API of a local order management console.

- GitHub Actions runs 23 API scenarios once and 23 UI scenarios in each of Chromium, Firefox, and WebKit, for **92 executions**.
- Tests check API contracts and all 16 order-status combinations against independent expectations. Separate API reads
  verify stored state after accepted and rejected changes. Each parallel test owns its data and verifies cleanup.
- Browser tests inject network failures, exercise recovery, and check for unintended writes. Accessibility checks cover
  selected axe rules, keyboard navigation, and focus restoration.
- In a separate agentic QA pilot, a human reviewed an AI-generated browser test that detected a controlled search regression.

### [AI Quality Evaluation Framework](https://github.com/rmpetrov/ai-quality-evals)

This Python framework evaluates retrieval and answers across **24 versioned RAG scenarios**. It uses BM25 retrieval
and deterministic offline replay, with local inference through Ollama or optional generation through the OpenAI Responses API.
Auditable JSON reports record per-case results. Six deterministic consistency checks complement human review of meaning and factual support.

In a prompt A/B experiment on four questions repeated twice, v2 more often chose correctly whether to answer or abstain.
In the second run, human review found lower factual correctness for v2. V1 remains the default.
[Findings and limitations](https://github.com/rmpetrov/ai-quality-evals/blob/main/docs/prompt-ab-findings.md)

## Additional Projects

- [playwright-tests](https://github.com/rmpetrov/playwright-tests) uses Python, Playwright, and pytest for UI and API automation,
  with page objects and CI failure diagnostics. [Published HTML reports](https://rmpetrov.github.io/playwright-tests/)
- [sdet-toolbox](https://github.com/rmpetrov/sdet-toolbox) contains five runnable examples covering API behavior, contracts,
  data quality, browser UI checks, and performance smoke testing.

## Technical Skills

My professional QA work includes Python automation, API and SQL validation, and CI/CD. I developed my AI agent,
LLM evaluation, and full-stack TypeScript skills through independent projects.

- **AI & Agentic Systems** — AI agents, OpenAI Responses API, tool calling, workflow orchestration, evidence grounding,
  RAG, LLM evaluation, prompt engineering, Ollama.
- **Software Development** — Python, TypeScript, JavaScript, Java, FastAPI, React, REST APIs, SQL.
- **Databases** — PostgreSQL, SQLite, SQLAlchemy, Alembic migrations.
- **Quality Engineering** — Playwright, pytest, Vitest, Selenium, TestNG, BDD/Cucumber, API testing, integration testing,
  regression testing, contract validation.
- **Engineering Tools** — Git, GitHub Actions, GitLab CI, Jenkins, CI/CD, Docker, Postman, Allure, Jira, New Relic, Sentry, Kibana.
- **Quality Practices** — Test strategy, defect investigation, troubleshooting, test data management, accessibility testing, release readiness.

## Let's Connect

I welcome conversations about agent evaluation, test automation, and investigating software failures.
Reach me on [LinkedIn](https://www.linkedin.com/in/rmpetrov/) or by [email](mailto:rpetrovqa@gmail.com).
