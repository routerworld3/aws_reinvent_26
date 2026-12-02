# AWS re:Invent 2026 CEO Keynote: Key Points, Summary, and the Problem Each Launch Solves

As of 2026-12-02. The keynote was Matt Garman's, on Tuesday, December 1, 2026 (re:Invent ran November 30 to December 4 in Las Vegas).

> **Source note.** AWS hasn't published a roundup of re:Invent 2026 announcements yet. This summary relies on an unofficial keynote transcript, press coverage, and AWS blog posts about launches made before re:Invent. Statuses can change, so confirm on the AWS What's New page before planning around them.

## Summary

Garman's thesis: AI agents are now AWS's heaviest users, and the cloud was built for people. Agents break three things today's cloud assumes:

- Users work at human speed.
- You can tell which person took an action.
- A person checks each answer.

Agent traffic arrives in sharp spikes, and agents often run on borrowed human credentials. Small error rates compound over long tasks: a 0.1% error rate per step over 1,000 steps leaves only about a 37% chance of a run with no errors at all.

Almost every launch targets one of five resulting problems:

1. Agents can't be trusted with long tasks.
2. Agents have access to data but not to its meaning.
3. Inference spend has no human pacing it.
4. Load is spiky and the code agents run is untrusted.
5. Attacks happen at machine speed.

The centerpiece is "trust in depth," four layers of agent control. Sam Altman joined on stage to bring OpenAI's cyber models to Bedrock.

## Key points

- **Trust in depth has four layers.** Scope is IAM for Agents (preview). Know is CloudTrail logging by agent identity. Bound is Greenlight (preview). Observe is CloudWatch Omni plus AWS Assurance (GA).
- **Greenlight is the key design choice.** Plain-language rules become deterministic rules through automated reasoning, and they're enforced outside the agent. A buggy or manipulated agent can't see or change them.
- **AWS Context is GA.** It's a free, governed knowledge graph of business meaning that agents query through search APIs and MCP tools. BBVA's agent accuracy went from 54% on raw data to 89% with Context, and up to 97% with specialist corrections.
- **DuckDB is becoming AWS's analytics dialect.** Athena powered by DuckDB is in preview, with GA in 2027. AWS claims up to 2x speed and up to 50% lower cost at 100 GB or more, but hasn't published the benchmark. EMR and Redshift follow in 2027.
- **Amazon Ergo is an open-weight model** with weights on Hugging Face. On Bedrock it costs $1 per million input tokens and $3 per million output tokens. It doesn't top every benchmark.
- **Bedrock Gateway (gated preview)** enforces dollar budgets per user, group or role. Smart routing currently covers Anthropic and OpenAI models.
- **Compute:** Nitro v7 at 1.6 Tbps, Nitro Sandboxes, six Graviton5 instance types (C9gn, I9g, I9ge, X9g, X9gd, X9gdz), Trainium3SR for decode, and P7-VeraRubin UltraServers. Trainium4 is on the roadmap for the second half of 2027.
- **Security:** AWS Continuum expands to Agents, Software Supply Chain and Threats, mostly in preview. GPT-6 Cyber is in Bedrock for eligible customers, with up to $25M in credits. Project C2 uses automated reasoning to check your own code.
- **Sam Altman on Graviton:** He gave no number. OpenAI's workloads ran so much faster on Graviton that engineers first thought something had broken. His "about 10x faster" claim was about agent training in some cases, and wasn't tied to Graviton.
- **GovCloud:** No Region or GovCloud availability was announced for any launch. Treat them all as commercial-Region only for now.

## The problem each launch solves

```mermaid
flowchart LR
    subgraph P["What breaks"]
        P1["Agents can't be trusted<br/>with long tasks"]
        P2["Access without meaning"]
        P3["Inference cost and control"]
        P4["Spiky, untrusted load"]
        P5["Attacks at machine speed"]
    end
    subgraph S["What AWS launched"]
        S1["IAM for Agents · CloudTrail agent identity<br/>Greenlight · CloudWatch Omni · Assurance"]
        S2["AWS Context<br/>Athena powered by DuckDB"]
        S3["Amazon Ergo · Bedrock Gateway<br/>Trainium3SR"]
        S4["Nitro v7 · Nitro Sandboxes<br/>Graviton5 · P7 UltraServers"]
        S5["Continuum for Agents, Supply Chain, Threats<br/>GPT-6 Cyber · Project C2"]
    end
    P1 --> S1
    P2 --> S2
    P3 --> S3
    P4 --> S4
    P5 --> S5
```

| Problem | Why it matters | Launch | Status |
| --- | --- | --- | --- |
| Agents run on borrowed human credentials | Too much access for too long; actions can't be traced to the agent | AWS IAM for Agents | Preview |
| Nobody can tell who acted | The audit trail can't separate the person's actions from the agent's | CloudTrail with agent identity | Not stated |
| Small errors compound over long tasks | A 0.1% error rate per step over 1,000 steps gives only about a 37% clean run | AWS Greenlight | Preview |
| Agents fail silently | Latency and error rates can't show bad reasoning | Amazon CloudWatch Omni | Launched Sept 2026 |
| Compliance evidence goes stale as agents change | Auditors can't see what each agent can reach | AWS Assurance | GA |
| Access without meaning | Agents guess joins and use out-of-date tables | AWS Context | GA |
| Small, bursty agent queries | Warehouse-style engines waste startup time and money on them | Athena powered by DuckDB | Preview; GA 2027 |
| Inference cost and model control | No human pacing token spend | Amazon Ergo; Ergo Turbo | Available; limited preview |
| Runaway spend per team | Budgets aren't enforced before requests reach the model | Amazon Bedrock Gateway | Gated preview |
| Decode is memory-bound | Token generation is slow and costly on general accelerators | Trainium3SR | Limited preview |
| Network spikes | Agent instances push past 100 Gbps 3x as often as the rest of the fleet | Nitro v7 | Launched |
| Untrusted agent code | A container boundary isn't enough isolation | Nitro Sandboxes | Launched |
| Cost-effective agent compute | Most of an agent's own work runs on CPUs | Graviton5 (C9gn, I9g/I9ge, X9g/X9gd, X9gdz) | C9gn gated preview; I9g/I9ge GA |
| Heavy training and inference | Frontier-scale GPU capacity | P7-Rubin and P7-VeraRubin UltraServers | Available |
| Shadow agents across clouds | Unregistered agents with permissions that are too broad | Continuum for Agents | Gated preview |
| Malicious packages | Agents pull dependencies with no person checking | Continuum for Software Supply Chain | Preview |
| Live attacks outrun human triage | Containment comes too late | Continuum for Threats | Gated preview |
| Defenders need frontier cyber models | Attackers already use AI | GPT-6 Cyber in Bedrock | Eligible customers |
| Flaws that AI code review misses | Pattern-matching tools miss logic errors | Project C2 | Announced |

## Trust in depth (conceptual flow)

AWS hasn't published the exact order in which these checks run.

```mermaid
flowchart LR
    A["Agent starts a task"] --> B["Scope<br/>IAM for Agents issues<br/>a runtime identity"]
    B --> C{"Bound<br/>Greenlight checks the action<br/>outside the agent"}
    C -- allowed --> D["Action runs on AWS"]
    C -- blocked --> E["Action stopped"]
    D --> F["Know<br/>CloudTrail logs it<br/>against the agent"]
    F --> G["Observe<br/>CloudWatch Omni traces and scores it<br/>Assurance maps evidence to frameworks"]
```

## Sources

- [Transcript: AWS re:Invent 2026 CEO keynote with Matt Garman and Sam Altman](https://singjupost.com/transcript-aws-reinvent-2026-ceo-keynote-ft-matt-garman-sam-altman/), The Singju Post (unofficial)
- [31 announcements from Matt Garman's AWS re:Invent 2026 keynote](https://www.logicata.com/blog/31-announcements-aws-reinvent-2026-keynote/), Logicata
- [Agents at the center: AWS unveils technology structure](https://siliconangle.com/2026/12/01/agents-at-the-center-aws-unveils-technology-structure-for-supporting-its-growing-autonomous-customers/), SiliconANGLE
- [AWS re:Invent 2026 keynote announcements](https://tbreak.com/aws-reinvent-2026-keynote-announcements-matt-garman/), tbreak
- [AWS re:Invent 2026 CEO keynote: Ergo, Greenlight, and the DuckDB bet](https://dev.to/pmamidala/aws-reinvent-2026-ceo-keynote-ergo-greenlight-and-the-duckdb-bet-plus-what-readers-actually-2kam), DEV Community
- [Context intelligence for your data and AI agents at scale](https://aws.amazon.com/blogs/machine-learning/context-intelligence-for-your-data-and-ai-agents-at-scale/), AWS Machine Learning Blog
- [Introducing Amazon CloudWatch Omni](https://aws.amazon.com/blogs/mt/introducing-amazon-cloudwatch-omni-observability-for-the-ai-era/), AWS Cloud Operations Blog
