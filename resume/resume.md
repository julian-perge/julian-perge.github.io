# Julian Perge

\vspace{-1.5em}

\noindent\rule{\linewidth}{0.4pt}

Columbus, OH<!--phone--> | <julianperge@gmail.com> | [github.com/julian-perge](https://github.com/julian-perge) | [linkedin.com/in/julian-perge](https://linkedin.com/in/julian-perge)

## Summary

Software engineer with 7+ years building backend services and the tools other engineers use, now focused on products and developer tools, especially for AI coding agents. In 2026 I built and maintain 4 MCP servers, merged 290+ pull requests built with Claude Code across two repos, and graded 112 benchmark runs against reference answers. Before that I led a 15+ service Java and Scala migration and built shared CI/CD components and security gates at Armaments Research Company, and turned a COBOL application into 9+ Spring Boot services at JPMorgan Chase. Game mods I've built or helped maintain have 960,000+ combined downloads.

## AI Agent Engineering and Evaluation

Independent work, 2026.

- Audited 1,592 Claude Code transcripts (696 sessions, 896 subagent runs) with an extraction script and 8 reviewer subagents, checked 945 logged incidents against their raw transcript lines, and classified them: 163 corrections, 226 manual verification steps and 16 false "done" reports.
- Turned the repeated incident classes into checks in my agent workflow plugin (101 commits, a 2,700-line Python CLI with 416 pytest cases): a review gate that refuses a pull request that changes a user-facing path with no screenshot proof, and a merge gate that refuses a review that does not cover the PR head. Mutation-checked the merge gate with 39 one-line mutants, and each one fails a test.
- Built a benchmark kit for headless Claude Code runs: repo questions with reference answers written before the first run, a control question with no answer, and a contamination check. Graded 112 runs across 8 conditions and rejected 4 code-search MCP tools: none cut context, three added 16% to 47%, and every answer was correct either way.
- Measured two agent failure modes from transcripts: agents opened a doc that their instructions pointed at before acting in 7 of 58 cases (12%), and headless Claude Code called an MCP tool in 0 of 14 runs until the prompt named it.
- Built and maintain 4 MCP servers that I use from Claude Code: a Minecraft bot server (TypeScript, Bun, 26 tools, 189 test cases), a Godot server (22 tools), Minecraft Structure Lab (Python and a NeoForge mod, 13 tools) and a delegate to a self-hosted agent on free models.
- Added tools that check an agent's work against the running program instead of its own report: `check-blocks`, `verify-structure` and `can-reach` for Minecraft, confirmed in game on 2 Minecraft versions, and a skill that drives the real Godot game and saves screenshots as proof of each fix.
- Rewrote the Godot server's 20 tools on `McpServer` with Zod schemas, reviewed and integrated 14 community commits from 12 contributors, and closed a flaw that let `add_node` load arbitrary scripts.
- Merged a fix to Docker's Hub MCP server (docker/hub-mcp #87), whose `search` tool failed schema validation on common queries such as `curl` and `nginx`, and fixed 8 defects in an Old School RuneScape Wiki MCP server.
- Run Claude Code with 4 hooks (a 645-line command gate shared with Codex, and a Stop hook that caught 8 hand-back turn endings in 2 days), 150+ permission rules and a self-hosted LLM gateway, kept in dotfiles across macOS, WSL2 and Windows.

## Experience

### Senior DevSecOps/Software Engineer | Armaments Research Company | May 2022 - October 2026

- Built an AI merge-request review CI component on AWS Bedrock (gpt-oss-120b by default) at ~$0.008 per review, with a fixed evaluation set for comparing models.
- Built a shared release-promotion CI component for 6 deployment repos, replacing ~1,000 lines of copy-pasted Python, with an enforced changelog convention and a Trivy vulnerability gate on every prod promotion.
- Built a custom sbt AutoPlugin and a single inherited GitLab CI template adopted by 15+ Java/Scala services, then leveraged both to drive the org-wide Java 11 to Java 21 + Play 2 to Play 3 + Akka to Apache Pekko migration in ~3 weeks. Later moved those services to committed Dockerfiles and a GitLab Maven virtual registry, ending build failures from Maven Central rate limits.
- Hardened the platform security posture: deployed DefectDojo for centralized CVE and vulnerability management, cutting one service's open CVEs from ~90 to ~15 alongside Renovate dependency automation, and stood up Keycloak as a GitLab-backed SSO / OIDC identity provider.
- Replaced internet-exposed SSH bastions in 4 AWS environments, including GovCloud, with Cloudflare Tunnel connectors on ECS Fargate, after triaging 237 Security Hub findings and tracing a live GuardDuty SSH brute-force alert.
- Designed and rolled out autoscaling GitLab CI runners across the organization, cutting runner EC2 spend by over 50% and guaranteeing job start under ~90 seconds.
- Built and maintained a shared multi-arch CI base-image library with the common toolbelt baked in and ECR Credential Helper preinstalled, eliminating per-job package manager install steps across every service CI pipeline, and removed Docker Hub pull-rate-limit failures by hosting in GitLab Container Registry.
- Consolidated observability for four EKS environments onto a single hub cluster: replaced the Prometheus metrics stack with Grafana Mimir + Tempo + Loki fed by OpenTelemetry Collectors, cutting per-cluster pod count from ~32 to ~14 and node groups from 4 to 1. Later cut cross-AZ data transfer spend by ~$2.5k/month by compressing Mimir and Loki ingester traffic.
- Moved all Kubernetes resource provisioning out of OpenTofu and into ArgoCD GitOps across four clusters, cutting the OpenTofu CI pipeline runtime from 120-150s to 60-75s (~50% reduction).
- Drove every Kubernetes minor-version upgrade on four EKS clusters spanning commercial and GovCloud, 12 hops from 1.23 to 1.35 over 2+ years.
- Drove the EKS-to-ECS Fargate migration for IL6 compliance: deployed TAK Server on ECS Fargate with Aurora Serverless v2, NLB, EFS and Keycloak SSO, and built shared ECS and Lambda deploy CI templates.

### Software Engineer Consultant | Integral.io (Ford Motor Company) | September 2021 - April 2022

- Migrated CI off Jenkins onto a combined Drone CI + Harness pipeline as part of an enterprise AWS to GCP cloud migration.
- Designed and shipped a WebSocket notification channel on GCP, satisfying the security team's auth and audit requirements as a precondition for the platform's GCP cutover.
- Authored the migration runbooks that downstream Ford engineering teams used to flip their own services from AWS to GCP, capturing the Jenkins to Drone / Harness rules and the GCP-equivalent service configurations.

### Java Developer | JPMorgan Chase | January 2020 - September 2021

- Decreased defect rate by 15% by adopting TDD with JUnit / Mockito across the new microservices.
- Converted a legacy COBOL mainframe application (Abandoned Assets Escheatment) into a Java 11 + Spring Boot microservice suite of 9+ services and authored the technical documentation governing the cross-team migration.
- Reduced reconciliation time by 50% by building Unix + Bash tooling that automatically diffed compliance reports.

### Developer / Production Support | Huntington National Bank | December 2018 - September 2019

- Production support for the ACH and wire-transfer Payment Center: rewrote SQL scripts that decreased Oracle navigation time by 35%, and authored XSL-transform-based bash scripts that emailed daily security-issue reports.

## Skills & Abilities

- **AI agents and evaluation:** Claude Code (hooks, skills, subagents, plugins, headless runs), MCP SDKs (TypeScript, Python), Claude Agent SDK, Codex, OpenCode, AWS Bedrock, transcript analysis, benchmark design, mutation checks
- **Languages:** Python, TypeScript, Java 17/21 + Spring Boot, Bash, Scala / sbt. Familiar: Go, SQL, C#
- **Testing and CI:** pytest, bun test, JUnit / Mockito, GUT, GitLab CI, GitHub Actions
- **AWS:** EKS, ECS / Fargate, Lambda, EC2, S3, IAM, ECR, Aurora / RDS, KMS, Bedrock, IRSA, MSK, VPC, SSM / Parameter Store
- **Kubernetes ecosystem:** Helm, ArgoCD, OpenTofu / Terraform, Renovate
- **Platform tooling:** Keycloak (SSO / OIDC), Cloudflare Tunnel, External Secrets Operator, DefectDojo, Trivy, Kubernetes RBAC
- **Data and messaging:** Apache Spark / PySpark, Apache Airflow, Apache Kafka, PostgreSQL, Redshift, Protobuf
- **Observability:** OpenTelemetry, Grafana Mimir / Tempo / Loki, Prometheus

## Open Source

- **Upstream fixes:** 9 merged pull requests in 8 projects, including docker/hub-mcp, grafana/k6-operator, terraform-aws-modules/terraform-aws-eks and cattle-ops/terraform-aws-gitlab-runner.

C# / Unity video-game mods on Thunderstore. Combined downloads across active mods exceed **960,000**.

- **GrimoraMod** (150,000+ downloads, [github.com/julian-perge/GrimoraMod](https://github.com/julian-perge/GrimoraMod)): Rebuilt a major _Inscryption_ total-conversion mod (January - April 2022, 2,348 commits and 61 pull requests in ~4 months of full-time solo work), then grew it into a small Discord-coordinated team that continues the project today.
- **InscryptionAPI** (450,000+ downloads, [github.com/InscryptionModding/InscryptionAPI](https://github.com/InscryptionModding/InscryptionAPI)): Core mod-loader framework for the _Inscryption_ modding ecosystem. Contributed 21 pull requests (16 merged) and ~85 commits, and reviewed 17 pull requests, as part of the maintainer team between November 2021 and March 2022.
- **OpenMonitors** (250,000+ downloads, [github.com/julian-perge/LC_OpenMonitors](https://github.com/julian-perge/LC_OpenMonitors)): Extended the Unity ship monitors of _Lethal Company_ to show live teammate cameras, planet weather and per-crewmate alive/dead state, reusing the game's existing monitor infrastructure instead of a new UI layer.

## Education

**We Can Code IT** (in-person software bootcamp) | Columbus, OH | May 2018 - August 2018

- Certificate: Software Development. Full-stack application development, OOP, logic design.

**Central Ohio Technical College** | Newark, OH | January 2016 - 2018
