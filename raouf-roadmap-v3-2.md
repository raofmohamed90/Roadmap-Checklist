# Raouf's 12-Month Roadmap — v3.2 (Cairo Sat–Thu schedule · Week 1 starts Sat 2026-06-20)
### Backend Depth → Distributed Systems & Azure → Architecture → AI Engineering

**Profile:** .NET backend dev, 3 yrs, B2B flight aggregation / payments / supplier integrations. Calibrated mid-level (April 2026 50-question assessment).
**Confirmed gaps (April, in priority order):** cloud/containers/CI (1s across the board) · testing culture · DB performance (plan-reading) · influence under disagreement · empty GitHub.
**Confirmed strengths:** system-design instincts, domain depth, mentoring already happening, self-awareness (4/5), production profiling done solo.
**Direction (default, revisit Week 52):** Senior → Staff/Tech-Lead runway. EM deprioritized for now; Architect deferred until you've seen more than one system.
**Constraint:** 1–2 focused hrs/day. **Cloud:** Azure.

## Three Standing Rules (from the April evidence)
1. **Public from day one.** TicketHold's repo is public from Week 1, with CI badge by Week 2. Commit history IS the portfolio.
2. **The 20-minute AI rule.** Stuck? Try alone for 20 minutes. Then ask AI for a *hint*, not the answer. Then write the explanation in your own words. If you can't write it without looking, you don't know it. (Applies doubly to execution plans.)
3. **Disagree once, in writing, then commit.** When you and management collide, write one page: options, trade-offs, your recommendation. Deliver it once. Then support the decision made. Log every rep.

## Monthly Influence Reps (one per month, logged in weekly review)
📖 Companion book: *Crucial Conversations* (Patterson et al.) — one chapter per month, in order.
M1 Turn one real disagreement into a one-page written trade-off doc · M2 In one debate, ask three genuine questions before defending your position · M3 Lead one design discussion end-to-end · M4 Write an ADR for a real work decision and circulate it · M5 Give a 10-minute tech talk to your team · M6 Formalize one mentoring relationship (recurring session) · M7 Propose one process improvement as a memo, not a complaint · M8 Run a blameless retro on a real incident · M9 Negotiate scope with a PM by presenting options + costs · M10 Make one cross-team request and get a yes · M11 Do one real salary/mock negotiation · M12 Re-read your 12 rep logs; write what changed.

## Daily Rhythm
**Week = Saturday → Thursday; Friday = rest. Week 1 begins Sat 2026-06-20.**
D1 Sat Learn → D2 Sun Lab → D3 Mon Lab → D4 Tue Apply → D5 Wed Apply + 10-line teach-back → D6 Thu AI side-thread (Weeks 1–36, section below) or catch-up — catch-up wins in a tight week → Fri rest.
Tasks are planned and delivered every Friday 09:00 (Cairo) by the weekly Claude Code routine, which scores the finished week, applies the pace rules (FULL / REDUCED / RECOVERY — see the automation file), and loads Sat–Thu into Todoist + Asana. The routine throttles pace; it never reorders the roadmap.
📖 = the assigned resource and which part. "Ref:" = keep it open while building; don't study it.

**Weekly review (send to me):** Built / Learned / Struggled / Question / Energy 1–5.

---

# AI SIDE-THREAD (Weeks 1–36) — lives in the D6 slot
**Rules:** hard cap 45 min/week · the FIRST thing dropped in a tight week — the Week 24 gate is protected · everything goes in a second PUBLIC repo: `ai-playground` · target: ≥6 committed micro-labs by the Week 24 gate — that repo is your AI story in interviews.

### Weeks 1–8 — durable basics, one micro-lab each
- [ ] **W1** Create public `ai-playground`; raw LLM call from .NET with HttpClient, no SDK — 📖 Anthropic docs: "Messages API" reference (or OpenAI chat completions reference)
- [ ] **W2** Tokens & temperature: same prompt at temp 0 vs 1, three runs each; inspect token counts — 📖 promptingguide.ai: "LLM Settings" + your provider's tokenizer tool
- [ ] **W3** System prompts & few-shot: persona + strict output format via examples — 📖 Anthropic docs: prompt-engineering pages on system prompts and using examples
- [ ] **W4** Structured output: force JSON into a typed C# record; reject + retry malformed — 📖 OpenAI "Structured Outputs" guide (or Anthropic "Increase output consistency")
- [ ] **W5** Tool calling: one fake tool (GetSeatAvailability) — schema, dispatch loop, result back to model — 📖 Anthropic docs: "Tool use"
- [ ] **W6** Streaming: stream a response token-by-token to the console — 📖 Anthropic docs: "Streaming Messages"
- [ ] **W7** First embeddings: embed 5 sentences, compute cosine similarity by hand, eyeball the ranking — 📖 OpenAI "Embeddings" guide
- [ ] **W8** Mini-RAG in ~50 lines over 10 of your own study notes — 📖 Anthropic Cookbook (GitHub): read one RAG recipe, build the smaller version

### Weeks 9–36 — alternate weeks, 30–45 min
- **Odd weeks — stay current:** read one source, add 3 lines to `ai-playground/notes.md` — 📖 Simon Willison's weblog (simonwillison.net) or your model provider's changelog/release notes
- **Even weeks — one micro-rep from the menu:** re-run a Weeks 1–8 lab on the newest model and diff the behavior · add 2 questions to a tiny golden-answer set and score them · try prompt caching on your mini-RAG · attempt one prompt injection on your own mini-RAG and note what happened · prototype the most interesting thing you read in an odd week
- **Why this shape:** the durable layer (tokens, retrieval, evals, injection) is learned once in Weeks 1–8; the volatile layer (models, frameworks, features) is tracked in 30-minute sips instead of studied and forgotten. You arrive at Phase 4 fluent — Weeks 37–38 run at review speed and the saved time goes into deeper evals and agent work.

---

# PHASE 1 — Backend Depth & .NET Mastery (Weeks 1–12)
**Capstone: TicketHold** — public event-ticketing API: browse events, hold seats with expiry, confirm booking, fake payment, notifications.

### Week 1 — Async internals + the repo goes public
- [ ] **D1** Study how async/await actually works — 📖 Stephen Toub, .NET Blog: "How Async/Await Really Works in C#" (up to the SynchronizationContext section) + Stephen Cleary: "There Is No Thread" (5 min)
- [ ] **D2** Create PUBLIC GitHub repo, scaffold solution, docker-compose with SQL Server, first push — 📖 MS Learn tutorial: "Containerize a .NET app" + Docker docs: "Try Docker Compose"
- [ ] **D3** Lab: producer/consumer with Channels; cancel cleanly mid-flow — 📖 .NET docs: "System.Threading.Channels library" (intro + bounded channels)
- [ ] **D4** Lab ×2: (a) cause+fix a deadlock and threadpool starvation; (b) DI-lifetime proofs — show Transient = per-*resolution* (not per request) and build a captive-dependency bug, then fix it — 📖 Cleary: "Don't Block on Async Code" + .NET docs: "Dependency injection guidelines"
- [ ] **D5** Wire all I/O async end-to-end with CancellationTokens; teach-back: "what happens between `await` and the next line" + "the lifetime rule is statefulness, not 'as high as possible'" — 📖 finish the Toub article

### Week 2 — Memory, performance, and your CI badge
- [ ] **D1** Study GC generations, allocations, Span — 📖 .NET docs: "Fundamentals of garbage collection" (Generations + Workstation vs Server) + skim "Memory<T> and Span<T> usage guidelines"
- [ ] **D2** Lab: benchmark 3 implementations of one hot path — 📖 BenchmarkDotNet docs: "Getting Started"
- [ ] **D3** CI day: GitHub Actions builds + tests on every push; badge in README — 📖 GitHub Actions guide: "Building and testing .NET"
- [ ] **D4** Lab: find the leak in a deliberately leaky app — 📖 .NET docs tutorial: "Debug a memory leak in .NET" (follow with dotnet-counters)
- [ ] **D5** Benchmark TicketHold's seat-search path; commit results; teach-back — Ref: your D2 benchmark project

### Week 3 — SQL & EF Core (no-AI week for execution plans)
- [ ] **D1** Study indexes + isolation levels — 📖 Use The Index, Luke: Ch 1 "Anatomy of an Index" + first half of Ch 2; SQL Server docs: "Transaction locking and row versioning guide" (isolation-levels section only)
- [ ] **D2** Lab: reproduce a lost update and a phantom read; fix each with the right isolation level — 📖 Martin Kleppmann talk (YouTube): "Transactions: Myths, Surprises and Opportunities"
- [ ] **D3** Lab: create + kill N+1s; read TWO execution plans yourself — 20-minute rule, no AI — 📖 EF Core docs: "Efficient Querying" + "Tracking vs. No-Tracking Queries"
- [ ] **D4** Apply: TicketHold schema (events, seats, holds, bookings) with deliberate indexes — Ref: Use The Index, Luke Ch 1 (open for index choices)
- [ ] **D5** Apply: seat-hold logic where two users cannot hold one seat — 📖 EF Core docs: "Handling Concurrency Conflicts" (concurrency tokens)

### Week 4 — API design that survives clients
- [ ] **D1** Study resource modeling, pagination, versioning, errors — 📖 Azure Architecture Center: "Web API design best practices" + skim Zalando "RESTful API Guidelines" (pagination + errors)
- [ ] **D2** Lab: consistent error contracts — 📖 ASP.NET Core docs: "Handle errors in ASP.NET Core web APIs" (ProblemDetails)
- [ ] **D3** Learn+Lab: retry-safe POSTs — 📖 Stripe Engineering Blog: "Designing robust and predictable APIs with idempotency" (full, it's short)
- [ ] **D4** Apply: build TicketHold's public API surface — Ref: your D1 notes as the style guide
- [ ] **D5** Apply: idempotency-key middleware on booking creation — Ref: the Stripe post (open)

### Week 5 — Architecture inside one service
- [ ] **D1** Study tactical DDD — 📖 Khononov, *Learning DDD*: Ch 5 "Implementing Simple Business Logic" + Ch 6 "Tackling Complex Business Logic" (Ch 6 is the one)
- [ ] **D2** Study the layering debate — 📖 Jimmy Bogard: "Vertical Slice Architecture" post + one Milan Jovanović clean-architecture walkthrough (YouTube)
- [ ] **D3** Apply: restructure — Seat/Hold/Booking as a real domain model, rules out of controllers — Ref: Khononov Ch 6 (open)
- [ ] **D4** Apply: finish restructure — Ref: same
- [ ] **D5** Teach-back as your first repo ADR: what you'd pick for a 3-person team and why — 📖 adr.github.io (skim the template)

### Week 6 — Testing that gives confidence
- [ ] **D1** Study what makes a test valuable — 📖 Khorikov, *Unit Testing: Principles, Practices, and Patterns*: Ch 4 "The four pillars of a good unit test"
- [ ] **D2** Lab: API integration tests in-memory — 📖 ASP.NET Core docs: "Integration tests in ASP.NET Core" (WebApplicationFactory walkthrough)
- [ ] **D3** Lab: real SQL in Docker for tests; wire into CI — 📖 testcontainers.com: "Testcontainers for .NET" quickstart (Ref: your Week 2 workflow file)
- [ ] **D4** Apply: unit-test the domain — holds, expiry, double-booking — Ref: Khorikov Ch 4 checklist
- [ ] **D5** Apply: THE test — two concurrent requests, one seat, exactly one winner — Ref: EF Core "Handling Concurrency Conflicts"

### Week 7 — Caching
- [ ] **D1** Study caching patterns + failure modes — 📖 Azure Architecture Center: "Cache-Aside pattern" + AWS whitepaper "Database Caching Strategies Using Redis" (Cache-Aside + Write-Through sections)
- [ ] **D2** Lab: Redis via compose; cache event listings; measure latency before/after — 📖 ASP.NET Core docs: "Distributed caching in ASP.NET Core" + StackExchange.Redis "Basic Usage"
- [ ] **D3** Learn+Lab: stampedes; implement single-flight locking on one endpoint — 📖 Wikipedia: "Cache stampede" (genuinely the cleanest summary)
- [ ] **D4** Apply: caching layer per your policy — Ref: Cache-Aside pattern page
- [ ] **D5** Teach-back: what TicketHold must NEVER cache and why; commit as docs/caching-policy.md — Ref: your D1 notes

### Week 8 — Background work & messaging (intro)
- [ ] **D1** Study hosted services + at-least-once reality — 📖 ASP.NET Core docs: "Background tasks with hosted services" + microservices.io: "Idempotent Consumer"
- [ ] **D2** Lab: worker that expires stale seat holds — Ref: hosted-services doc (open)
- [ ] **D3** Lab: first real queue — 📖 RabbitMQ tutorials #1 "Hello World" + #2 "Work Queues" (C#)
- [ ] **D4** Apply: emit BookingConfirmed; consumer sends fake email — Ref: RabbitMQ tutorial #2
- [ ] **D5** Apply: make the consumer idempotent; prove it with duplicate sends — Ref: microservices.io "Idempotent Consumer"

### Week 9 — Security fundamentals
- [ ] **D1** Study the OAuth2/OIDC mental model — 📖 Nate Barbettini (YouTube): "OAuth 2.0 and OpenID Connect (in plain English)" (~1 hr)
- [ ] **D2** Study how APIs get owned — 📖 OWASP: "API Security Top 10" (all ten one-pagers)
- [ ] **D3** Apply: add auth — 📖 Keycloak docs: "Get started with Keycloak on Docker" + ASP.NET Core JWT bearer authentication docs
- [ ] **D4** Lab: attack yourself — IDOR, mass assignment, brute force; block each — 📖 OWASP Cheat Sheet Series: IDOR + Mass Assignment sheets
- [ ] **D5** Apply: secrets out of source — 📖 ASP.NET Core docs: "Safe storage of app secrets in development"

### Week 10 — Observability
- [ ] **D1** Study logs vs traces vs metrics — 📖 .NET docs: ".NET observability with OpenTelemetry" (overview + tracing)
- [ ] **D2** Lab: structured logging, no string interpolation — 📖 Serilog docs: "Getting Started"
- [ ] **D3** Lab: see your traces — 📖 .NET Aspire docs: "Standalone Aspire dashboard" (or Jaeger "Getting Started")
- [ ] **D4** Apply: trace one booking end-to-end: API → DB → Redis → worker — Ref: OTel doc (open)
- [ ] **D5** Apply: health checks + teach-back on what you'd alert on — 📖 ASP.NET Core docs: "Health checks in ASP.NET Core"

### Week 11 — Resilience & load
- [ ] **D1** Study timeouts, retries with jitter, breakers — 📖 Polly GitHub README (strategies) + Azure Architecture Center: "Retry pattern" + "Circuit Breaker pattern"
- [ ] **D2** Lab: script the booking flow — 📖 Grafana k6 docs: "Running k6" + "HTTP requests"
- [ ] **D3** Lab: find the breaking point; write down where and why — Ref: your k6 script
- [ ] **D4** Apply: fix top bottleneck; timeouts on every external call — 📖 .NET docs: "Build resilient HTTP apps: key development patterns"
- [ ] **D5** Apply: re-run k6; commit before/after numbers to README — Ref: your D3 notes

### Week 12 — Hardening & Phase 1 gate
- [ ] **D1** README pass: architecture diagram + honest trade-offs — 📖 makeareadme.com (10-min skim)
- [ ] **D2** Close loose ends; tag v1.0 — Ref: your issue list
- [ ] **D3** Re-run concurrency suite + load test; record finals — Ref: Week 6/11 artifacts
- [ ] **D4** Re-explain aloud, no notes: async internals, isolation levels, caching policy — Ref: your teach-back log (check after)
- [ ] **D5** 1-page Phase 1 retro → send to me — Ref: your weekly reviews

**Phase 1 exit:** oversell-impossible proven by test · idempotent booking · containerized stack with green CI badge on a public repo · one end-to-end trace · k6 before/after · 3 influence reps logged.

---

# PHASE 2 — Distributed Systems & Azure (Weeks 13–24)
**Goal:** one process → small event-driven system on Azure; feel the failure modes yourself. Ends with the **interview-readiness gate**.

### Week 13 — Production-grade containers
- [ ] **D1** Study image craft — 📖 Docker docs: "Multi-stage builds" + "Dockerfile best practices"
- [ ] **D2** Lab: multi-stage build for TicketHold; halve the image size; non-root user — Ref: those two pages
- [ ] **D3** Lab: container healthchecks + compose profiles for dev vs test — 📖 Docker docs: Compose file reference (healthcheck section)
- [ ] **D4** Apply: CI builds + pushes the image on every commit — 📖 GitHub Actions docs: "Publishing Docker images"
- [ ] **D5** Teach-back: explain Docker vs VM and each Dockerfile line, from memory — Ref: your Dockerfile (check after)

### Week 14 — Azure core: first deploy
- [ ] **D1** Study the landing zone — 📖 MS Learn: Azure Container Apps overview + quickstart "Deploy your first container app"
- [ ] **D2** Lab: deploy TicketHold's API to Container Apps; Azure SQL via quickstart — 📖 MS Learn: "Create a single database — Azure SQL"
- [ ] **D3** Lab: no passwords anywhere — 📖 MS Learn: "What are managed identities for Azure resources" + Key Vault .NET quickstart
- [ ] **D4** Apply: CI deploys on merge to main — 📖 GitHub Actions docs: "Deploying to Azure" (Container Apps section)
- [ ] **D5** Apply: smoke test in pipeline + teach-back: request path from internet to your container — Ref: Container Apps overview diagram

### Week 15 — Azure messaging
- [ ] **D1** Study the menu — 📖 MS Learn: "Choose between Azure messaging services" (full read)
- [ ] **D2** Lab: queues — 📖 MS Learn quickstart: "Send and receive messages from Azure Service Bus queues (.NET)"
- [ ] **D3** Lab: topics/subscriptions; dead-letter a poison message on purpose — 📖 MS Learn quickstart: Service Bus topics and subscriptions (.NET)
- [ ] **D4** Apply: replace RabbitMQ with Service Bus behind your abstraction — Ref: D2/D3 quickstart code
- [ ] **D5** Apply: retry + dead-letter handling on the consumer; teach-back: at-least-once vs exactly-once — Ref: "Idempotent Consumer" page again

### Week 16 — Split the monolith
- [ ] **D1** Study where to cut — 📖 microservices.io: "Decompose by subdomain"; optional: Sam Newman, *Monolith to Microservices* (the splitting-the-monolith and decomposing-the-database chapters)
- [ ] **D2** Lab: write the cut plan as an ADR: Notifications first, Payments second; what stays — Ref: adr.github.io template
- [ ] **D3** Apply: extract Notifications service (own repo folder, own container, bus-only contact) — Ref: your ADR
- [ ] **D4** Apply: extract Payments stub the same way — Ref: same
- [ ] **D5** Teach-back: write down every pain you felt — that list IS the microservices trade-off — Ref: your D3–D4 commits

### Week 17 — Outbox pattern
- [ ] **D1** Study why messages get lost — 📖 microservices.io: "Transactional Outbox" + Khononov Ch 9 "Communication Patterns"
- [ ] **D2** Lab: reproduce the lost-message bug (commit DB, crash before publish) — Ref: the outbox page
- [ ] **D3** Apply: outbox table + relay in TicketHold — 📖 one Milan Jovanović outbox-pattern video/article as implementation companion
- [ ] **D4** Apply: finish + idempotent consumption end-to-end — Ref: your Week 8 idempotency work
- [ ] **D5** Lab: kill the relay mid-batch; verify zero loss on restart; teach-back — Ref: your outbox code

### Week 18 — Sagas
- [ ] **D1** Study long-running flows — 📖 microservices.io: "Saga" + Azure Architecture Center: "Saga distributed transactions pattern"
- [ ] **D2** Lab: map booking+payment as a saga on paper: steps, compensations, timeouts — Ref: those pages
- [ ] **D3** Apply: implement the happy path as an orchestrated saga — Ref: your D2 map
- [ ] **D4** Apply: implement compensation (payment fails → release seats) — Ref: same
- [ ] **D5** Lab: kill the orchestrator mid-saga; recover correctly; teach-back: orchestration vs choreography — Ref: AAC saga page

### Week 19 — Gateway & service-to-service auth
- [ ] **D1** Study the front door — 📖 YARP docs: "Getting Started" + config basics
- [ ] **D2** Lab: YARP in front of API + Notifications; one hostname outside — Ref: YARP docs
- [ ] **D3** Study machine-to-machine auth — 📖 MS identity platform docs: "OAuth 2.0 client credentials flow"
- [ ] **D4** Apply: services authenticate to each other (client credentials via Keycloak or Entra) — Ref: that doc
- [ ] **D5** Apply: rate limiting at the gateway; teach-back: what belongs in a gateway vs a service — 📖 ASP.NET Core docs: "Rate limiting middleware"

### Week 20 — Tracing across services
- [ ] **D1** Study how context travels — 📖 OpenTelemetry docs: "Context propagation" concept page
- [ ] **D2** Lab: confirm trace context flows through Service Bus messages — 📖 Service Bus docs: distributed tracing & correlation page
- [ ] **D3** Apply: one trace = API → bus → Notifications → email stub — Ref: your Week 10 OTel setup
- [ ] **D4** Apply: correlation IDs in every log line across services — Ref: Serilog enrichment docs
- [ ] **D5** Lab: given only a booking ID, reconstruct the full story from telemetry in <5 min — Ref: your dashboard

### Week 21 — Infrastructure as Code (Bicep)
- [ ] **D1** Study declarative infra — 📖 MS Learn path: "Fundamentals of Bicep" (first modules)
- [ ] **D2** Lab: write Bicep for resource group + Container Apps env — 📖 MS Learn: Bicep quickstart with VS Code
- [ ] **D3** Lab: add SQL, Service Bus, Key Vault to the template — Ref: Bicep resource reference pages
- [ ] **D4** Apply: `azd`/pipeline deploys the whole environment from scratch — Ref: your Week 14 workflow
- [ ] **D5** Lab: tear it all down, redeploy from zero, prove it comes back identical; teach-back — Ref: your Bicep files

### Week 22 — Chaos week
- [ ] **D1** Study the discipline — 📖 principlesofchaos.org (one page) + skim Azure Chaos Studio overview
- [ ] **D2** Lab: kill the Notifications consumer mid-flow → prove zero lost bookings — Ref: your outbox + DLQ setup
- [ ] **D3** Lab: send duplicates and poison messages → prove zero doubles, clean dead-lettering — Ref: Week 15 D3 work
- [ ] **D4** Lab: kill the saga orchestrator + add artificial latency → prove correct recovery — Ref: Week 18 work
- [ ] **D5** Write docs/chaos-report.md with every drill + result; teach-back — Ref: D2–D4 notes

### Week 23 — Kubernetes literacy
- [ ] **D1–D3** Work through all modules — 📖 kubernetes.io interactive tutorial: "Learn Kubernetes Basics" (split the six modules across three days)
- [ ] **D4** Lab: run TicketHold's API on a local cluster (kind or minikube) with a Deployment + Service — Ref: the tutorial manifests
- [ ] **D5** Teach-back: K8s vs Container Apps — what the abstraction buys and costs; you converse, you don't operate — Ref: your notes

### Week 24 — Hardening + THE GATE
- [ ] **D1** Cost review: price your whole environment — 📖 Azure pricing calculator + skim Well-Architected "Cost Optimization" pillar
- [ ] **D2** Architecture diagram v2 + README updates across repos — Ref: c4model.com (container diagram level)
- [ ] **D3** Optional: AZ-204 readiness — 📖 MS Learn: AZ-204 exam page sample questions; schedule only if ≥80%
- [ ] **D4** GATE CHECK with me: cloud gap closed? public proof exists? Then per April's verdict: **start interviewing** — for market data even if you stay — 📖 patio11: "Salary Negotiation: Make More Money, Be More Valued" (read now, before the first call)
- [ ] **D5** Phase 2 retro to me + update CV with Phase 1–2 artifacts and the `ai-playground` repo — Ref: your chaos report and repos

**Phase 2 exit:** event-driven TicketHold on Azure, deployed by code from zero · chaos drills passed with zero lost/doubled bookings · IaC for the whole environment · interviewing started (minimum: 2 applications sent) · 6 influence reps logged.

---

# PHASE 3 — System Design & Architecture (Weeks 25–36)
**Backbone:** Kleppmann, *Designing Data-Intensive Applications* (DDIA) + Alex Xu, *System Design Interview Vol 1*. Reading on D1–D2, thinking and drills D3–D5. This also fixes the "never finished a programming book" finding — DDIA gets finished, chapter by chapter.

### Week 25 — Foundations & how to write design docs
- [ ] **D1** Read — 📖 DDIA Ch 1 "Reliable, Scalable, and Maintainable Applications"
- [ ] **D2** Study the craft of the doc — 📖 "Design Docs at Google" (industrialempathy.com)
- [ ] **D3** Lab: write a 1-page design doc template for yourself (context, goals, options, trade-offs, decision) — Ref: that post
- [ ] **D4** Drill: retro-document TicketHold as if proposing it fresh, using your template — Ref: your repos
- [ ] **D5** Teach-back: reliability vs scalability vs maintainability, with one TicketHold example each — Ref: DDIA Ch 1 summary

### Week 26 — Data models & storage engines
- [ ] **D1** Read — 📖 DDIA Ch 2 "Data Models and Query Languages"
- [ ] **D2** Read — 📖 DDIA Ch 3 "Storage and Retrieval" (first half: B-trees vs LSM)
- [ ] **D3** Finish Ch 3; notes: where SQL Server, Redis, and a search index each fit — 📖 DDIA Ch 3 (second half)
- [ ] **D4** Drill: which TicketHold data would you move out of relational at 100x scale, and into what? Write 1 page — Ref: Ch 2–3 notes
- [ ] **D5** Teach-back: explain a B-tree vs LSM-tree to a junior in 10 lines — Ref: Ch 3 figures (check after)

### Week 27 — Replication
- [ ] **D1** Read — 📖 DDIA Ch 5 "Replication" (leaders & followers, lag)
- [ ] **D2** Finish — 📖 DDIA Ch 5 (multi-leader, leaderless sections — skim leaderless)
- [ ] **D3** Lab: read-your-writes — sketch how TicketHold breaks with one read replica, and two fixes — Ref: Ch 5 "Problems with Replication Lag"
- [ ] **D4** Drill: 1-page doc — add a read replica to TicketHold for event browsing; consistency rules per endpoint — Ref: same
- [ ] **D5** Teach-back: sync vs async replication trade-off in one paragraph — Ref: Ch 5 summary

### Week 28 — Partitioning
- [ ] **D1** Read — 📖 DDIA Ch 6 "Partitioning"
- [ ] **D2** Notes: partitioning by key vs hash; secondary indexes; rebalancing — Ref: Ch 6
- [ ] **D3** Drill: shard seat inventory for a superstar concert — the hot-partition problem. 1 page + diagram — Ref: Ch 6 "Skewed Workloads and Relieving Hot Spots"
- [ ] **D4** Drill: continue — how do holds and bookings stay correct within/across shards? — Ref: your Week 3 concurrency design
- [ ] **D5** Teach-back: why "just shard it" is never the whole answer — Ref: your drill doc

### Week 29 — Transactions, revisited at scale
- [ ] **D1** Read — 📖 DDIA Ch 7 "Transactions" (weak isolation levels)
- [ ] **D2** Finish — 📖 DDIA Ch 7 (serializability: 2PL, SSI)
- [ ] **D3** Compare: map Ch 7's anomaly names to the ones you reproduced in Week 3 — Ref: your Week 3 lab notes
- [ ] **D4** Drill: distributed seat inventory across two services — where do you put the invariant? 1 page — Ref: Ch 7 + Week 17 outbox
- [ ] **D5** Teach-back: what serializable actually costs and when you'd pay it — Ref: Ch 7 summary

### Week 30 — Distributed trouble & consensus
- [ ] **D1** Read — 📖 DDIA Ch 8 "The Trouble with Distributed Systems"
- [ ] **D2** Read — 📖 DDIA Ch 9 "Consistency and Consensus" (linearizability; skim Raft/ZAB details)
- [ ] **D3** Lab: read one real failure analysis — 📖 jepsen.io — pick any one analysis and note what surprised you
- [ ] **D4** Drill: which TicketHold guarantees survive a network partition? Write the honest answer — Ref: Ch 8–9 notes
- [ ] **D5** Teach-back: when you do NOT need consensus (most of the time) — Ref: Ch 9 summary

### Week 31 — Build: distributed rate limiter
- [ ] **D1** Read — 📖 Alex Xu Vol 1, Ch 4 "Design a Rate Limiter" (all algorithms)
- [ ] **D2** Doc: choose token bucket vs sliding window for TicketHold; justify — Ref: Ch 4
- [ ] **D3** Apply: implement it distributed with Redis (atomic Lua or sorted sets) — Ref: StackExchange.Redis docs (open)
- [ ] **D4** Apply: wire into YARP gateway from Week 19; per-client limits — Ref: your gateway config
- [ ] **D5** Lab: k6 proof — limits enforced correctly across 2 API instances; commit results — Ref: Week 11 k6 scripts

### Week 32 — Drill: notification fan-out
- [ ] **D1** Read — 📖 Alex Xu Vol 1, Ch 10 "Design a Notification System"
- [ ] **D2** Drill: capacity math — 1M users, event-cancelled blast; queues, rates, retries — Ref: Ch 10 + Alex Xu Ch 2 estimation tables
- [ ] **D3** Drill: write the full 2-page doc with diagram — Ref: your template
- [ ] **D4** Critique day: find three weaknesses in your own doc, fix them — Ref: DDIA Ch 8 failure lens
- [ ] **D5** Teach-back: at-least-once delivery + dedup keys, in plain words — Ref: your doc

### Week 33 — Drill: search & browse at 10M events
- [ ] **D1** Read — 📖 Alex Xu Vol 1, Ch 13 "Design a Search Autocomplete System"
- [ ] **D2** Revisit — 📖 DDIA Ch 3 (search indexes section) + skim Azure AI Search or Elasticsearch overview docs
- [ ] **D3** Drill: design TicketHold browse/search at 10M events — denormalized read model + index. 2 pages — Ref: both readings
- [ ] **D4** Drill: how does the read model stay fresh? (outbox → indexer) — Ref: Week 17 outbox
- [ ] **D5** Teach-back: why you don't search your write database — Ref: your doc

### Week 34 — Build: reservations that survive node death
- [ ] **D1** Re-read with intent — 📖 DDIA Ch 8 (process pauses, unreliable clocks sections)
- [ ] **D2** Doc: hold-expiry correctness when a node dies mid-hold; choose lease/fencing approach — Ref: Ch 8
- [ ] **D3** Apply: implement (Redis lease with fencing token or DB-backed expiry sweep) — Ref: your doc
- [ ] **D4** Lab: kill-test — terminate the holder mid-operation repeatedly; zero oversells — Ref: Week 22 chaos scripts
- [ ] **D5** Commit proof + teach-back: what a fencing token protects against — Ref: your test output

### Week 35 — Capstone doc: TicketHold at 10M users
- [ ] **D1** Read the framework — 📖 Alex Xu Vol 1, Ch 1 "Scale From Zero to Millions of Users"
- [ ] **D2** Read — 📖 Alex Xu Ch 2 "Back-of-the-Envelope Estimation" + Ch 3 "A Framework for System Design Interviews"
- [ ] **D3** Write part 1: requirements, estimates, high-level design — Ref: Ch 2–3
- [ ] **D4** Write part 2: deep dives — inventory, search, notifications, failure modes — Ref: Weeks 28–34 drill docs
- [ ] **D5** Write part 3: evolution story + what you'd build first; commit to repo — Ref: your template

### Week 36 — Architecture review week
- [ ] **D1** Self-review the capstone doc against DDIA Ch 1 lenses — Ref: doc + Ch 1 summary
- [ ] **D2** Mock with me #1: I attack the design as a skeptical principal; you defend — Ref: your doc (I bring questions)
- [ ] **D3** Revise the doc from the session — Ref: session notes
- [ ] **D4** Mock with me #2: fresh problem, 45 minutes, Alex Xu Ch 3 format — 📖 re-skim Ch 3 beforehand
- [ ] **D5** Phase 3 retro to me + check exit criteria — Ref: weekly reviews

**Phase 3 exit:** DDIA genuinely finished · 5–6 polished design docs in the repo · rate limiter + fencing implementation with kill-test proof · two mock reviews done · 9 influence reps logged.

---

# PHASE 4 — AI Engineering for Backend Devs (Weeks 37–48)
**Capstone feature:** AI concierge in TicketHold — RAG for policy questions + tool calling for booking actions, with a real eval suite. Treat it as backend engineering: contracts, latency, cost, reliability, evaluation. You arrive with the 36-week side-thread behind you: Weeks 37–38 should feel like review — move fast through them and bank the time for evals (W41) and agents (W44).

### Week 37 — LLM mental model
- [ ] **D1** Study fundamentals — 📖 Anthropic docs: "Prompt engineering overview" + promptingguide.ai (Basics section)
- [ ] **D2** Lab: call an LLM API raw from .NET (HttpClient, no SDK) — Ref: your provider's Messages/Chat API reference
- [ ] **D3** Lab: same task at temperature 0 vs 1; long vs short context; note behavior — Ref: D1 pages
- [ ] **D4** Apply: /api/concierge endpoint that answers one hardcoded-context question — Ref: your D2 client
- [ ] **D5** Teach-back: tokens, context window, temperature — to a junior, 10 lines — Ref: promptingguide.ai (check after)

### Week 38 — Structured outputs & tool calling
- [ ] **D1** Study — 📖 Anthropic docs: "Tool use" guide (or OpenAI "Function calling" guide — same concepts)
- [ ] **D2** Lab: LLM fills a typed C# contract; reject malformed JSON, retry once — Ref: that guide's schema section
- [ ] **D3** Apply: "check my booking" — model calls your real GetBooking endpoint via tool definition — Ref: same
- [ ] **D4** Apply: add guard — tools never mutate without a confirmation step — Ref: your tool definitions
- [ ] **D5** Teach-back: why tool calling is just RPC with a probabilistic dispatcher — Ref: your code

### Week 39 — Embeddings & vector search
- [ ] **D1** Study — 📖 OpenAI "Embeddings" guide (concepts apply to any provider) + pgvector GitHub README (or Azure AI Search vector overview)
- [ ] **D2** Lab: embed 20 policy snippets; cosine-similarity search; eyeball quality — Ref: pgvector README examples
- [ ] **D3** Lab: chunking experiment — same docs at 200/500/1000-token chunks; compare retrieval — Ref: embeddings guide
- [ ] **D4** Apply: index all TicketHold policies/FAQs with chosen chunking — Ref: D3 findings
- [ ] **D5** Teach-back: what an embedding is, without the word "vector" — Ref: D1 pages (check after)

### Week 40 — RAG v1
- [ ] **D1** Study working examples — 📖 Anthropic Cookbook (GitHub): RAG recipes — read one end-to-end
- [ ] **D2** Apply: retrieve top-k → stuff context → answer with citations to source chunks — Ref: that recipe
- [ ] **D3** Apply: wire into /api/concierge; "I don't know" when retrieval is weak — Ref: same
- [ ] **D4** Lab: 10 manual test questions incl. 2 unanswerables; note failures honestly — Ref: your policy docs
- [ ] **D5** Teach-back: RAG failure modes you already observed — Ref: D4 notes

### Week 41 — Evals (the week that separates pros from demo-builders)
- [ ] **D1** Read — 📖 Hamel Husain: "Your AI Product Needs Evals" (full, carefully)
- [ ] **D2** Lab: build a 40-question golden set from real policy questions, with expected answers — Ref: your policy docs
- [ ] **D3** Lab: scoring harness — exact-match where possible, LLM-as-judge where not — Ref: the post's judge section
- [ ] **D4** Apply: baseline run; commit scores to evals/results.md — Ref: your harness
- [ ] **D5** Teach-back: why "it looked good in 5 manual tests" is not evidence — Ref: your baseline numbers

### Week 42 — RAG v2: fix what evals exposed
- [ ] **D1** Study upgrades — 📖 your vector store's hybrid-search docs (pgvector + full-text, or Azure AI Search hybrid/semantic ranking page)
- [ ] **D2** Apply: add hybrid retrieval (keyword + vector) — Ref: that page
- [ ] **D3** Apply: add reranking or better chunk metadata; re-run evals — Ref: same
- [ ] **D4** Apply: iterate on the worst 5 questions; re-run; commit deltas — Ref: evals/results.md
- [ ] **D5** Teach-back: which change moved the score most, and your hypothesis why — Ref: your results history

### Week 43 — Guardrails & prompt injection
- [ ] **D1** Study the threat — 📖 Simon Willison: prompt-injection series (simonwillison.net/tags/prompt-injection — the foundational posts)
- [ ] **D2** Study the checklist — 📖 OWASP: "Top 10 for LLM Applications"
- [ ] **D3** Lab: attack your own concierge — injected instructions inside a policy doc, jailbreak via user message; log results — Ref: D1 examples
- [ ] **D4** Apply: defenses — input/output validation, tool allow-lists, no secrets in context, confirmation gates audited — Ref: OWASP list
- [ ] **D5** Write docs/threat-model.md for the concierge; teach-back — Ref: D3 attack log

### Week 44 — Agentic patterns
- [ ] **D1** Read — 📖 Anthropic: "Building Effective Agents" (full essay)
- [ ] **D2** Doc: design "rebook me to Saturday" as a workflow — steps, tools, confirmation gate, failure handling — Ref: the essay's workflow patterns
- [ ] **D3** Apply: implement the multi-step flow — Ref: your Week 38 tool layer
- [ ] **D4** Lab: break it — ambiguous requests, mid-flow tool failure; make behavior safe — Ref: your D2 doc
- [ ] **D5** Teach-back: workflow vs agent, and why you chose the simpler one — Ref: the essay (check after)

### Week 45 — Cost & latency engineering
- [ ] **D1** Study levers — 📖 Anthropic docs: "Prompt caching" + "Streaming Messages" (or your provider's equivalents)
- [ ] **D2** Lab: measure today — tokens, cost, p50/p95 per request type, into your OTel metrics — Ref: Week 10 observability setup
- [ ] **D3** Apply: set budgets (e.g., p95 < 3s, cost < $X/1k requests); add caching + streaming — Ref: D1 docs
- [ ] **D4** Apply: model tiering — cheap model for routing/simple, strong for hard; re-run evals to confirm no quality drop — Ref: evals harness
- [ ] **D5** Commit before/after dashboard screenshot + numbers; teach-back — Ref: your metrics

### Week 46 — Orchestration frameworks
- [ ] **D1** Study — 📖 MS Learn: Semantic Kernel "Getting started" + plugins concept page
- [ ] **D2** Lab: rebuild ONE concierge flow in Semantic Kernel — Ref: that doc
- [ ] **D3** Lab: run your eval suite against both implementations — Ref: evals harness
- [ ] **D4** Doc: honest comparison — what the framework bought, what it cost, your verdict — Ref: both codebases
- [ ] **D5** Teach-back: when you'd adopt a framework and when raw SDK wins — Ref: your doc

### Week 47 — Ship it
- [ ] **D1** Apply: deploy the concierge into the Azure TicketHold environment — Ref: your Week 21 Bicep + Week 14 pipeline
- [ ] **D2** Apply: production telemetry — tokens/cost/latency per request, eval score in CI — Ref: Week 45 metrics
- [ ] **D3** Lab: run the Week 43 attacks against the deployed version — Ref: threat-model.md
- [ ] **D4** Polish: README for the AI feature — architecture, eval scores, budgets, threat model — Ref: makeareadme.com
- [ ] **D5** Demo it to one real human; collect their three most confusing moments — Ref: their feedback notes

### Week 48 — Phase 4 retro
- [ ] **D1–D2** Fix the top issues from the human demo — Ref: Week 47 D5 notes
- [ ] **D3** Final eval run; tag v1.0 of the concierge — Ref: evals history
- [ ] **D4** Re-explain aloud: RAG pipeline, eval method, threat model, cost budget — Ref: your docs (check after)
- [ ] **D5** Phase 4 retro to me + exit check — Ref: weekly reviews

**Phase 4 exit:** deployed AI feature · eval scores tracked across ≥4 iterations · p95 + cost budgets met with proof · written threat model · 12 influence reps logged.

---

# WEEKS 49–52 — Consolidation & The Decision

### Week 49 — Portfolio
- [ ] **D1** README pass on all repos — 📖 makeareadme.com + your best README as the bar
- [ ] **D2** Diagrams pass — 📖 c4model.com (context + container levels)
- [ ] **D3** GitHub profile: pinned repos + profile README — 📖 GitHub docs: "Managing your profile README"
- [ ] **D4** Record a 5-minute TicketHold demo video (script first) — Ref: your Week 47 demo flow
- [ ] **D5** Cold-eyes test: a friend opens your GitHub for 3 minutes; note what they understood — Ref: their answers

### Week 50 — Write in public
- [ ] **D1** Outline 3 posts: seat concurrency · the outbox pattern · what evals taught me — 📖 Julia Evans: "Some blogging myths" (jvns.ca)
- [ ] **D2** Write post 1 — Ref: your Week 3/6 notes and code
- [ ] **D3** Write post 2 — Ref: Week 17 outbox work
- [ ] **D4** Write post 3 — Ref: evals/results.md history
- [ ] **D5** Publish all three (dev.to / Hashnode / own blog) + link from GitHub profile — Ref: Week 49 profile

### Week 51 — Market round
- [ ] **D1** CV rewrite around artifacts and the domain line April flagged ("B2B flight aggregation across supplier APIs") — 📖 Gergely Orosz: The Tech Resume Inside Out (free chapters at thetechresume.com)
- [ ] **D2** LinkedIn aligned to CV; open-to-work settings as you prefer — Ref: your new CV
- [ ] **D3** Mock with me: 45-min system design, Alex Xu format — 📖 re-skim Alex Xu Ch 3
- [ ] **D4** Mock with me: behavioral — your influence reps are the answers; STAR format — Ref: your 12 rep logs
- [ ] **D5** Re-read — 📖 patio11's salary negotiation essay (second read lands differently once offers are plausible)

### Week 52 — The Decision
- [ ] **D1** Compile: 48 weekly energy scores by phase; fastest-progress areas — Ref: your weekly reviews
- [ ] **D2** Market scan: 10 relevant openings; note titles, stacks, comp signals — 📖 levels.fyi + your local boards
- [ ] **D3** Write the decision memo: Staff-IC vs Tech-Lead tilt, using your own template — Ref: Week 25 template + April's three-paths criteria (energy / aptitude / market / compounding)
- [ ] **D4** Decision session with me: defend the memo — Ref: the memo
- [ ] **D5** Draft Year-2 quarter themes from the decision; celebrate properly — Ref: everything above

---

# Resource Rules
1. Assigned resource not clicking within 30 minutes → message me, I swap it. You never hunt.
2. Books to buy (only these): **DDIA** · **Learning DDD** (Khononov) · **System Design Interview Vol 1** (Alex Xu) · **Crucial Conversations**. Khorikov Ch 4 and Newman are optional.
3. Everything else is free official docs and famous posts, findable by the exact titles given.
4. "Ref:" on build days means keep it open as reference — reading new material on build days is procrastination.

# How We Work Together
1. Weekly review every week — especially the bad ones.
2. Stuck >2 days → bring it to me. The 20-minute AI rule covers minutes; I cover days.
3. End of each phase: retro + I recalibrate the next phase against reality.
4. Behind schedule: reduce, never quit. Two sustained hours a week beats twelve for a month and zero after.
