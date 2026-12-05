# AWS re:Invent 2026: IAM, Security/Governance and Developer Launches — the Problem Each One Solves

As of 2026-12-05. Companion to `reinvent_2026_keynote_key_points.md`, which covers the CEO keynote at summary level. This doc goes one level deeper on IAM, security/governance and developer launches, and adds launches announced outside the keynote.

> **Source note.** Built from the re:Invent roundups you supplied (Channy Yun's AWS Builder Center posts plus community write-ups). Six launches were checked against AWS docs and blogs on Dec 5: STS cross-partition federation, trusted identity propagation, IAM for agents, `credsd`, AWS Emulator and REST API JWT authorizers. Everything else is as the roundups state it.
>
> **GovCloud.** Only two launches here are confirmed in `aws-us-gov`. Treat everything else as commercial-only until the AWS Regional Services list says otherwise.

**Filter applied:** kept launches that change how you do identity, security, governance or development, plus small GA launches you can use this week. Minor and out-of-area launches are listed in §7.

## TL;DR

| # | Launch | Area | Status | GovCloud | Why it matters |
| --- | --- | --- | --- | --- | --- |
| 1 | STS cross-partition federation | IAM | GA | **Yes** | Replaces the long-lived IAM user keys used to bridge GovCloud and commercial |
| 2 | Trusted identity propagation (TIP) for IAM federation and Roles Anywhere | IAM | Available (no preview label) | **Yes** | CloudTrail and IAM policy see the actual person or workload behind a shared role |
| 3 | AWS Credential Daemon (`credsd`) | IAM / Dev | Open-source preview, installable | Client-side | Takes plaintext keys out of `~/.aws` now that agents and MCP servers run as you |
| 4 | AWS Emulator | Dev | GA, free | Local | Agents and CI test AWS code with zero cloud credentials |
| 5 | API Gateway REST APIs: native JWT authorizers | Dev / IAM | GA | Not stated | Delete custom Lambda authorizers for non-Cognito OIDC IdPs |
| 6 | CloudWatch Logs account-level retention | Governance | GA, no cost | Not stated | One policy ends "Never expire" retention drift |
| 7 | Ops Agent code change risk analysis | Dev / Security | GA | Not stated | Pre-deploy impact analysis that knows your IAM policies and topology |
| 8 | AWS Continuum for penetration testing | Security | GA | No | Pentesting at deployment cadence instead of once a year |
| 9 | AWS Assurance | Governance | GA, 60-day trial | No | Continuous compliance evidence instead of screenshot sprints |
| 10 | IAM for agents (+ EKS Pod Identity) | IAM | Preview | No | Each agent gets its own SPIFFE identity; CloudTrail shows which agent acted |

Rows 1–9 can be used or piloted now (8 and 9 only in a commercial sandbox). Row 10 is the strategic one to track.

## How the pieces fit

```mermaid
flowchart LR
    subgraph C["1 · Credential source"]
        C1["credsd<br/>hardware-sealed, short-lived"]
        C2["AWS Emulator<br/>no cloud credentials at all"]
    end
    subgraph I["2 · Identity"]
        I1["TIP<br/>person or workload behind the role"]
        I2["IAM for agents<br/>SPIFFE identity per agent"]
    end
    subgraph G["3 · Guardrails"]
        G1["Greenlight · Strands Box"]
        G2["Bedrock Gateway · stateful guardrails"]
    end
    subgraph R["4 · Reach"]
        R1["STS cross-partition<br/>GovCloud to commercial"]
        R2["Credential Broker<br/>SaaS, Azure, GCP via your IdP"]
        R3["Your APIs<br/>REST JWT authorizer · WAF AI Security"]
    end
    subgraph E["5 · Evidence"]
        E1["CloudTrail onBehalfOf<br/>and agent identity"]
        E2["Assurance · Continuum<br/>API Portal inventory"]
    end
    C --> I --> G --> R
    I --> E
    R --> E
```

---

## 1. Identity and access

### 1.1 STS cross-partition federation — GA · GovCloud confirmed

**Problem.** Partitions are hard walls: separate IAM, separate STS, no role trust across them. A GovCloud workload that needs commercial S3 (or the reverse) has usually meant an IAM user in the destination partition, its access keys stored in Secrets Manager on the other side, and a rotation job. Each one is a standing credential and a repeat audit finding.

**What changed.** The workload calls `sts:GetWebIdentityToken` in its home partition and gets a short-lived AWS-signed JWT. It presents that to STS in the other partition with `sts:AssumeRoleWithWebIdentity`, against a role that trusts an IAM OIDC provider for the source partition. The second call needs no AWS credentials. Supported between `aws`, `aws-cn`, `aws-us-gov` and `aws-eusc`. Announced Nov 9, 2026, at no extra charge.

```mermaid
sequenceDiagram
    autonumber
    participant W as Workload in GovCloud
    participant S1 as STS aws-us-gov
    participant S2 as STS commercial
    participant R as Commercial role and S3
    W->>S1: GetWebIdentityToken, one audience
    S1-->>W: Short-lived AWS-signed JWT
    W->>S2: AssumeRoleWithWebIdentity with JWT and role ARN
    Note right of S2: No AWS credentials needed for this call
    S2-->>W: Temporary credentials
    W->>R: S3 GetObject
    Note over S1,S2: CloudTrail events on both sides share webIdentityTokenId
```

**Why it's a big deal.**
- Removes the most common remaining reason to keep IAM users in a GovCloud org.
- Both sides log the exchange. Correlate the source `GetWebIdentityToken` and destination `AssumeRoleWithWebIdentity` events on `webIdentityTokenId`; the destination event also names the source principal and Region.
- Issued sessions can be revoked, scoped by origin or with a deny on the destination role.

**Gotchas.**
- Request exactly one audience per token. Tokens with several audiences can't be exchanged.
- Tokens work only across partitions. Inside a partition, keep using `AssumeRole`.
- The credential changes, the data-handling rules don't. The cross-partition flow still belongs in your SSP and interconnection documentation; AWS's own docs say to check it with your compliance team.

**First action.** Inventory the cross-partition IAM users (usually traceable from the secrets that hold their keys) and migrate one, for example a GovCloud-to-commercial S3 read. Then add an SCP that denies `iam:CreateAccessKey` in the migrated accounts.

### 1.2 Trusted identity propagation for IAM federation and Roles Anywhere — GovCloud confirmed · *not in your source doc*

**Problem.** In a federated org, many people land in the same role through SAML or OIDC. IAM policy and CloudTrail mostly see the role. The session name helps, but it's a free-form string you must keep trustworthy yourself, not a first-class identity attribute. So the choice has been role-per-person sprawl or weak attribution. Roles Anywhere workloads using certificates have the same gap.

**What changed.** TIP now carries the originating identity through IAM federation (SAML and OIDC) and IAM Roles Anywhere (X.509), and is simpler to set up in IAM Identity Center. Launched Nov 23–25, 2026, in commercial Regions, GovCloud (US) and the European Sovereign Cloud.
- **Policy keys:** `aws:OriginIdentity/Subject`, `/SubjectType`, `/Issuer`, `/FederatedProviderArn`. Optional IdP claims under `aws:TransactionContext/IdentityProvider/*` (IAM federation only), such as a risk score or a CI/CD workflow name.
- **CloudTrail:** `userIdentity.onBehalfOf` and `userIdentity.transactionContext`.
- **Coverage:** more than 250 services. Outbound federation JWTs can carry the TIP identity to external services.

**Why it's a big deal.**
- Per-person and per-workload authorization and audit behind shared roles, with no role sprawl.
- With Roles Anywhere, the subject of a certificate from your PKI becomes a policy and audit attribute.
- It answers "who actually did this?" findings directly. This is AWS's answer to the SEC399 federation-accountability session topic.

**Gotchas.**
- Identity context is fixed for the life of a session; a risk score won't update mid-session.
- Context propagates to a chained role only inside the IdP's account or the same Organization.
- Avoid `...IfExists` operators in Allow statements; Deny statements may need them. Not every service supports TIP, so check before adding conditions.
- Services that reuse cached KMS data keys (SQS is AWS's example) may skip a later session's TIP check. Enforce TIP conditions in the resource policy, not only the key policy.
- The launch blog doesn't label it GA or preview; the What's New post presents it as available.

**First action.** In a sandbox account, confirm `onBehalfOf` populates for your IdP's SAML sessions. Then add one Deny guardrail on a sensitive bucket keyed to `aws:OriginIdentity/Issuer`.

### 1.3 IAM for agents (agent and workload identity) + EKS Pod Identity — Preview

**Problem.** Agents run on a borrowed human session or a shared service role. CloudTrail can't separate agent A from agent B, or either from the person. You can't scope or revoke one agent, and short-lived sub-agents can't be registered ahead of time.

**What changed.** Each workload, including short-lived agents and sub-agents, gets its own SPIFFE-compliant identity on top of an existing IAM role. The role says what it can do; the identity says which agent did it. Identities come from templates with no pre-provisioning, can be referenced in IAM policy, and show in CloudTrail. Works with EKS Pod Identity (the identity stays with the workload whatever role it uses), AgentCore Runtime and AgentCore Gateway.

**Why it's a big deal.** Non-person entity (NPE) identity becomes native to IAM instead of a bolt-on SPIRE deployment. That's the NPE half of the DoD Zero Trust User pillar, delivered at the authorization layer. SPIFFE also makes the identity portable to service meshes and other clouds.

**How it differs from TIP.** TIP tells you who is behind a role, from your IdP, a certificate or Identity Center. IAM for agents has AWS issue each agent its own identity. Expect to use both.

**Gotchas.** Preview, with no GA date and nothing announced for GovCloud. It's usually owned by the central IAM team, so involve them early.

### 1.4 AWS Credential Daemon (`credsd`) — open-source preview, installable now

**Problem.** `~/.aws/credentials` is plaintext and readable by every process running as you. That used to mean your own scripts. Now it includes coding agents, MCP servers and one-off `npx` packages, any of which can lift a long-lived key or refresh token.

**What changed.** A local daemon stores credentials under a hardware-backed key: a data-protection keychain item on Apple silicon Macs, or the TPM on Linux (x86_64 and arm64). Tools get short-lived session credentials through `credential_process`, and the long-term secret never leaves the daemon. Any CLI or SDK that supports `credential_process` works, which covers Terraform and the CDK.

```ini
# ~/.aws/config — use the absolute path that `command -v creds` prints
[profile gov]
region = us-gov-west-1
credential_process = /absolute/path/to/creds get --credential gov --format credential-process
```

**Why it's a big deal.** It closes the most common workstation credential-theft path without changing any tools, and you can install it today.

**Gotchas.**
- Remove static keys for that profile from `~/.aws/credentials`, and `AWS_*` key variables from the environment. The CLI and SDKs use those before `credential_process`.
- No Windows yet, and no Intel Macs. A Linux host without a TPM falls back to a file backend that isn't hardware-protected.
- Preview: commands, configuration and on-disk formats can change between releases with no migration path.
- The per-request audit log of the calling process tree is best-effort. If CloudTrail must separate an agent's actions from yours, give the agent its own credential and IAM role.
- It's new software on government endpoints, so it still needs your approval process. It runs client-side; test `creds bootstrap` against your GovCloud Identity Center instance before rollout.

### 1.5 AWS IAM Credential Broker — Preview

**Problem.** Agents and apps that call Snowflake, Databricks, Salesforce, Azure or GCP each carry their own OAuth flow and stored client secret. That means secret sprawl, rotation work, and no single identity across clouds.

**What changed.** The broker obtains external credentials through the IdP you already run (Okta, Entra ID, Auth0) and works alongside IAM. One workload identity reaches AWS and external systems, acting for itself or on behalf of a user.

**Why it's a big deal.** It removes per-app OAuth plumbing and stored third-party secrets. It's the outbound counterpart to agent identity.

**Gotchas.** Preview, not announced for GovCloud. Any external SaaS connection is still a boundary and interconnection decision.

---

## 2. Security and governance

### 2.1 AWS Continuum — pentest GA; the rest preview or gated

| Capability | Status | Problem it solves |
| --- | --- | --- |
| Penetration testing and threat modeling (formerly AWS Security Agent) | GA | Annual, point-in-time pentests can't keep up with daily deployments |
| Code vulnerabilities + OpenAI Daybreak | Integration | Scanner findings arrive without context. This checks Daybreak findings against your real AWS environment and ranks what matters, inside Codex |
| Software supply chain | Preview | Developers and agents install packages with no one checking them: malicious and typosquatted dependencies |
| Agents | Gated preview | Shadow agents across AWS, Azure and Google Cloud with no inventory |
| Threats | Gated preview | Live attacks outrun human triage; this detects, investigates and responds on its own |
| Web app | Gated preview | Findings and Continuum actions spread across consoles |

**Why it's a big deal.** Penetration testing moves from an annual event to something tied to each change, which is the evidence continuous ATO needs.

**Gotchas.** GA in six commercial Regions; GovCloud isn't listed. DoD pentesting still needs rules of engagement and authorization, whoever runs the tool.

### 2.2 AWS Assurance — GA, 60-day free trial

**Problem.** RMF/ATO evidence collection runs on screenshots, config exports and spreadsheets that are stale by the time the assessor reads them. Agents now change environments faster than that cycle.

**What changed.** An AI-powered compliance service that collects evidence automatically and keeps GRC teams audit-ready.

**Why it's a big deal.** Continuous evidence is the precondition for continuous monitoring and cATO. This makes it a managed service instead of a custom pipeline.

**Gotchas.** The sources don't say which frameworks it maps (NIST 800-53 Rev 5, FedRAMP, DoD CC SRG) or how it relates to Audit Manager and Security Hub, so ask. Not in GovCloud. The trial is a cheap way to evaluate it in a commercial sandbox org.

### 2.3 API Gateway API Portal + AWS WAF AI Security — GA

**Problem.** Teams stand up MCP servers, A2A endpoints and LLM proxies faster than anyone registers them. Classic WAF rules look for SQL injection and XSS; they don't parse MCP or A2A messages or recognize prompt injection.

**What changed.**
- **API Portal** keeps a running API inventory built from AWS-side traffic logs and configuration records, for one account or the whole Organization. There's nothing to install, no logs to forward and no traffic to reroute. It labels each API public or private and flags MCP, A2A and LLM endpoints behind API Gateway, ALB and CloudFront, so an undocumented public MCP server shows up as a shadow API.
- **WAF AI Security**, a managed rule group, blocks malformed MCP and A2A messages. With content inspection turned on, it calls Bedrock Guardrails to catch prompt injection, jailbreaks, harmful content and sensitive data in responses.

**Why it's a big deal.** It gives you a discover-then-protect loop for AI endpoints, built from controls already at your edge.

**Gotchas.** AI Security costs extra and launched in seven Regions. Content inspection depends on Bedrock Guardrails being available in that Region.

### 2.4 CloudWatch Logs account-level retention — GA, no cost

**Problem.** Retention is set per log group and defaults to never expire. New Lambda log groups appear constantly, so retention drifts. Cost creeps up, and AU-11 compliance turns into a Config rule plus a remediation Lambda.

**What changed.** One retention policy covers every log group in the account, or only those with a prefix such as `/aws/lambda`.

**Why it's a big deal.** Retention drift gets fixed once, at the account level.

**Gotchas.** The source doesn't say how the account policy interacts with retention set explicitly on a log group, so test precedence before relying on it. It governs CloudWatch only; central copies in Security Lake or Splunk keep their own retention.

### 2.5 Also worth knowing

| Launch | Status | Problem → why it matters |
| --- | --- | --- |
| **AWS Greenlight** | Preview | Approving every agent step doesn't scale, and guardrails inside the agent can be manipulated. Greenlight turns written rules into deterministic automated-reasoning checks enforced outside the agent. The keynote doc covers it. |
| **Amazon Bedrock Gateway** | Gated preview | No central control over who uses which model or how much they spend. Adds model access control, budgets and monitoring across Bedrock and supported external providers. |
| **Stateful guardrails (Bedrock Guardrails)** | Gated preview | Per-message filters miss attacks spread over several turns. Each request is evaluated with the system prompt and the relevant session history. |
| **Strands Box on AgentCore Runtime** | Open source | Agents that execute code need a boundary. Every file path, command, HTTP request and MCP tool call is checked against a policy; test locally, deploy with the AgentCore CLI. |
| **CloudWatch pipelines: conditional routing + chained parsers** | GA (commercial) | One log group means one retention and access policy for everything in it. Route errors to a long-retention, tightly controlled group and debug noise to a cheap short-lived one, with no code change. |
| **ACM Essentials and Pro plans** | GA | Certificates are scattered across accounts and Regions, and expiries cause outages. One Organization-wide view with actions; Pro adds AWS Private CA certificates and CA actions. |

### 2.6 Watch items: governance levers, not wins

- **AWS Sign-In duration up to 90 days.** Developers and agents can stay signed in for up to 90 days, configured per IAM user or role. That conflicts with DoD re-authentication and session-termination baselines (AC-12, IA-11). AWS published condition-key guidance with the launch; use it in an SCP to cap the duration before anyone sets 90 days, and verify the key name first.
- **S3 Files mounts from agents outside your VPC.** Agents on AgentCore Runtime and Lambda MicroVMs can mount S3 file systems with no VPC configuration. It's convenient, but it takes the VPC out of the data path, so review it against your boundary and inspection requirements before allowing it.

---

## 3. Developer

### 3.1 AWS Emulator — GA, free

**Problem.** Integration-testing AWS code means deploying to a real account, which is slow, costs money and needs credentials, or trusting a third-party emulator whose fidelity drifts. Giving a coding agent credentials just so it can run tests is a risk you shouldn't have to take.

**What changed.** A local HTTPS endpoint answers AWS API calls and keeps state across operations. AWS checks it against recorded responses from the real services and publishes versioned test results. Unimplemented operations return HTTP 501, so tests fail fast instead of passing falsely. It generates its own credentials (account `000000000000`) and rejects anything signed with real keys. It ships as an RPM or Debian package on Linux and runs in Docker on macOS and Windows; the source is on GitHub. Announced Nov 11, 2026.

**Why it's a big deal.**
- An agent with no AWS credentials can write and properly test code. End-to-end tests run later, in a pipeline that deploys to an account the agent can't reach.
- In one community port of a real serverless app, all 34 integration tests passed on the first full run in about seven seconds, with changes only to the test setup.
- A local AWS API surface also helps disconnected or tightly controlled development environments.

**Gotchas.**
- Dev and test only: AWS gives no durability, availability or security guarantees.
- Coverage varies by service and operation, so check the known-gaps list. One tester found that a CDK deploy, and Lambda functions that call other services, didn't work yet.
- Nothing suggests it models the GovCloud partition (`aws-us-gov` ARNs, endpoints, service gaps). Keep partition-specific tests in a real GovCloud account.
- Run it with `--telemetry off` in controlled environments. The Docker image is about 1.6 GB.

### 3.2 Ops Agent code change risk analysis — GA

**Problem.** A change can pass unit tests and still fail in production on an IAM or resource-policy conflict, a broken dependency or a configuration difference. The volume of AI-written code is rising.

**What changed.** Changes are reviewed before deployment using the dependencies and infrastructure topology the agent learns from connected repositories and environments. It flags IAM and resource-policy conflicts, data-flow failures and target-environment risks. Trigger it from chat, custom agents or webhooks, or turn it on automatically for pull requests.

**Why it's a big deal.** It's security impact analysis (CM-4) with production context, the step that usually gets skipped.

**Gotchas.** It needs connections into your repos and environments, so check what data leaves. GovCloud not stated.

### 3.3 API Gateway REST APIs: native JWT authorizers — GA

**Problem.** HTTP APIs have long validated JWTs natively, but teams often need REST APIs for WAF integration, private endpoints and resource policies. REST APIs natively accepted only Cognito tokens. Okta, Entra ID, Ping or Keycloak meant a custom Lambda authorizer: code to maintain, added latency and cost, and hand-rolled token validation.

**What changed.** REST APIs now validate JWTs from any OIDC or OAuth 2.0 provider natively: signature, issuer, audience, expiry and claims.

**Why it's a big deal.** You can delete the Lambda authorizers and standardize token validation without giving up REST-only features.

**Gotchas.** GovCloud not stated. Authorization logic beyond claim checks still needs Lambda or Verified Permissions.

### 3.4 Aurora PostgreSQL database branching — Preview

**Problem.** Realistic tests need production-like data. The options were a slow snapshot restore, a contended shared staging database, or copying production data into lower environments.

**What changed.** An isolated, writable branch of production in about a minute, through copy-on-write. Each branch is a full serverless instance that inherits the parent's security policies, scales down when idle, and supports dynamic data masking.

**Why it's a big deal.** You get a database per pull request or per agent, with masking so testers and agents don't see sensitive data. That addresses the SA-3(2) live-data-in-test problem.

**Gotchas.** Preview, PostgreSQL only. Verify masking coverage before pointing an agent at a branch of real data.

### 3.5 Amazon ECS Gateway — GA, no extra charge

**Problem.** Every ECS team rebuilds the same ALB, certificate, listener-rule, security-group and WAF setup, and each team's TLS and WAF posture ends up slightly different.

**What changed.** Platform teams define subnets, TLS settings and WAF web ACLs once, in an account-level gateway. App teams opt services in, and ECS provisions and manages the ALBs, per-service ACM certificates, listener rules and security groups. Up to 25 services share an ALB, each with its own DNS hostname.

**Why it's a big deal.** The platform enforces ingress standards, instead of code review.

**Gotchas.** 25 services on one ALB is a shared blast radius. If services need certificates from your own PKI, check whether Private CA or imported certificates are supported. GovCloud not stated.

### 3.6 Also worth knowing

| Launch | Status | Problem → why it matters |
| --- | --- | --- |
| **EventBridge webhook events** | GA | Accepting a SaaS webhook took an API Gateway and a Lambda function just to check a signature. Event buses now get a managed HTTPS URL that verifies HMAC, a static token or basic auth, billed as normal ingress. Check whether the public URL fits your boundary. |
| **ELB for Envoy** | GA, 14 Regions | Running Envoy yourself means owning upgrades, CVE patching and capacity. This runs managed, Nitro-isolated Envoy in your VPC with your existing configurations, extensions and control planes. |
| **Project C2** | Gated preview | AI code review misses logic bugs. Automated reasoning plus agents found more than 800 bugs, including race conditions, across 22 open-source projects. |
| **AWS Amplify Gen3** | GA | Agent-native web hosting with bundled PostgreSQL, a generated Data API, sub-minute deploys and flat monthly pricing. Mostly relevant to commercial web-app teams. |

---

## 4. Use this week

- [ ] Migrate one cross-partition IAM user to STS cross-partition federation, then plan the `iam:CreateAccessKey` SCP.
- [ ] Confirm TIP populates `userIdentity.onBehalfOf` for your IdP's SAML sessions; draft one `aws:OriginIdentity` Deny guardrail.
- [ ] Install `credsd` on one Apple silicon Mac or TPM-equipped Linux workstation; strip static keys and `AWS_*` variables.
- [ ] Run one project's integration tests against AWS Emulator with `--telemetry off`.
- [ ] Replace one REST API Lambda authorizer with a native JWT authorizer (commercial first, then check GovCloud).
- [ ] Set an account-level log retention policy in a sandbox and test precedence against explicit per-group retention.
- [ ] Add an SCP that caps AWS Sign-In duration before anyone opts into 90 days.
- [ ] Commercial sandbox only: start the AWS Assurance trial and ask which frameworks it maps.

## 5. Indicative NIST 800-53 Rev 5 and DoD Zero Trust mapping

A starting point for SSP conversations, not an assessment.

| Launch | 800-53 Rev 5 (indicative) | DoD ZT pillar |
| --- | --- | --- |
| STS cross-partition federation | AC-2, IA-5, CA-3, AU-3 | User |
| Trusted identity propagation | AU-3, AC-3, AC-6, IA-2 | User; Visibility & Analytics |
| IAM for agents + EKS Pod Identity | IA-9, AC-6, AU-3 | User (NPE) |
| `credsd` | IA-5(7), AC-6 | Device; User |
| Credential Broker | IA-5, IA-9, CA-3 | User; Applications & Workloads |
| Sign-In duration (watch item) | AC-12, IA-11 | User |
| Continuum | CA-8, RA-5, SR-3, CM-8, IR-4 | Automation & Orchestration; Visibility & Analytics |
| Assurance | CA-2, CA-7 | Visibility & Analytics |
| API Portal + WAF AI Security | CM-8, SC-7, SI-10 | Applications & Workloads; Network & Environment |
| CloudWatch retention + pipelines | AU-9, AU-11 | Visibility & Analytics |
| ACM plans | SC-12, SC-17 | Network & Environment |
| Greenlight | AC-3 | Automation & Orchestration |
| Bedrock Gateway | AC-3, AU-12 | Applications & Workloads |
| Stateful guardrails | SI-4, SI-10 | Applications & Workloads |
| Strands Box | AC-3, SC-39 | Applications & Workloads |
| AWS Emulator | SA-11 | Applications & Workloads |
| Code change risk analysis | CM-3, CM-4 | Applications & Workloads |
| REST JWT authorizers | IA-2, AC-3 | User; Applications & Workloads |
| Aurora branching + masking | SA-3(2), SA-11 | Data |
| ECS Gateway | SC-7, SC-8, CM-2 | Applications & Workloads; Network & Environment |

## 6. Questions for AWS (GovCloud angle)

- GovCloud roadmap for IAM for agents, Credential Broker, Assurance, Continuum and Greenlight.
- Which services honor TIP condition keys in GovCloud today.
- Assurance framework coverage (NIST 800-53 Rev 5, FedRAMP High, DoD CC SRG IL4/IL5) and how it relates to Audit Manager.
- Account-level log retention versus retention set on a log group: which one wins.
- Whether AWS Emulator can model the `aws-us-gov` partition.
- The AWS Sign-In duration condition key name, and whether an SCP can enforce a maximum.
- GovCloud availability for REST JWT authorizers, ECS Gateway and WAF AI Security.

## 7. Deliberately left out

Out of area, or minor for this list: EC2 instance launches (T9g, the Graviton5 families, P7, M9i, C9a, U8inh, Mac, edge), EBS Adaptive and multi-AZ volumes, Athena powered by DuckDB, AWS Context, Amazon Ergo, Glue 6.1, Neptune Graph Sessions, S3 Tables `PutRows`, Quick Docs/Sheets/Slides and Quick for legal teams, WorkSpaces agents, Device Farm virtual devices, SageMaker AI optimizer, CloudWatch profiles and observations, ECR Public premium content, the FDE competency, Claude Managed Agents and Bedrock Managed Agents for OpenAI, and Ops Agent's networking, FinOps, Well-Architected, constellations and mitigation-plan features (operations, not these three areas). AWS Context, Ergo, DuckDB and GPT-6 Cyber are covered in the keynote doc.

## Sources

Checked on Dec 5, 2026:

- [Federating AWS identities across AWS partitions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_cross_partition.html), IAM User Guide
- [Setting up cross-partition identity federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_outbound_cross_partition_setup.html), IAM User Guide
- [Simplify cross-partition access with AWS IAM outbound identity federation](https://aws.amazon.com/blogs/security/simplify-cross-partition-access-with-aws-iam-outbound-identity-federation/), AWS Security Blog
- [Know the identity behind the role: authorize and audit with trusted identity propagation](https://aws.amazon.com/blogs/security/know-the-identity-behind-the-role-authorize-and-audit-with-trusted-identity-propagation/), AWS Security Blog
- [What's New: AWS IAM trusted identity propagation, Nov 2026](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/)
- [IAM for agents](https://aws.amazon.com/iam/agents/), AWS product page
- [Using Amazon Credential Daemon](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_credsd.html), IAM User Guide; source at [aws/credential-daemon](https://github.com/aws/credential-daemon)
- [Test your applications against AWS locally with AWS Emulator](https://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/), AWS News Blog
- [Using AWS Emulator on a real project](https://builder.aws.com/content/3Lyonip7VoANQgoGua4OQlLdPpP/using-aws-emulator-on-a-real-project), AWS Builder Center
- [Securing REST APIs with JWT authorizers in Amazon API Gateway](https://aws.amazon.com/blogs/compute/securing-rest-apis-with-jwt-authorizers-in-amazon-api-gateway/), AWS Compute Blog

Roundups you supplied:

- Channy Yun, "Top 10 AWS re:Invent 2026 Launches I'm Excited About" and "My favorite launches of AWS re:Invent 2026", AWS Builder Center (Dec 1–4, 2026)
- Community write-ups on AWS Emulator, `credsd`, ECS Gateway, CloudWatch, STS cross-partition and AWS Ops Agent, included in the same paste
