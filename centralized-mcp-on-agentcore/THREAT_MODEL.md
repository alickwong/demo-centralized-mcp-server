# Threat Model — Centralized MCP Server Gateway with Amazon Bedrock AgentCore

> **Scope.** This threat model covers the public sample code that accompanies the AWS blog post
> *"Build a centralized MCP server gateway with Amazon Bedrock AgentCore"*. It follows the
> [Simplified AWS SA Threat Model Template](https://quip-amazon.com/wLF2AT2wkVRd/Simplified-AWS-SA-Threat-Model-Template).
>
> **What this is not.** A production threat model. The code is a demonstration. Readers who
> deploy this pattern in production are responsible for performing their own threat modelling
> against their specific data, identity provider, and operating environment.
>
> **Last reviewed:** 2026-05-27

---

## 1. Use case

The solution shows how to put a managed MCP (Model Context Protocol) gateway in front of two
AWS Lambda "tool backends" so that authentication, authorization, and tool routing are
centralized instead of duplicated inside every backend.

The demo scenario is an insurance company exposing two tools to AI agents:

- **PolicyLookup** — returns insurance policy details by policy number (low sensitivity).
- **ClaimsData** — returns insurance claims, supports caller-aware filtering (high sensitivity).

A Bedrock AgentCore Gateway sits in front of both Lambdas. It validates JWTs issued by Okta,
evaluates Cedar policies on every request, and forwards permitted requests to the appropriate
Lambda. The reader's AI agent client (Claude Code) authenticates to Okta over OAuth 2.0
Authorization Code + PKCE.

**Audience.** Developers and architects evaluating AgentCore Gateway as a centralization
point for MCP tools. The blog and code are public.

**Data classified as sensitive in the demo.** Synthetic insurance policy and claim records
embedded in the Lambda source. No real customer data is processed.

---

## 2. Architecture and data flow

```
   ┌───────────────────────────┐
   │ AI agent client           │   (1) Authorization Code + PKCE
   │ (Claude Code)             │ ─────────────────────────────────►  Okta
   │                           │ ◄─────────────────────────────────  (JWT)
   └────────────┬──────────────┘
                │ (2) MCP request + JWT bearer token
                ▼
   ┌───────────────────────────┐
   │ Bedrock AgentCore Gateway │
   │  ─ JWT validation (JWKS)  │
   │  ─ Cedar policy engine    │   (3) Lambda invoke (sigv4 via gateway role)
   │  ─ Tool discovery filter  │ ──────────┐
   │  ─ Request routing        │           │
   └───────────────────────────┘           ▼
                                  ┌─────────────────┐ ┌─────────────────┐
                                  │ Lambda          │ │ Lambda          │
                                  │ PolicyLookup    │ │ ClaimsData      │
                                  └─────────────────┘ └─────────────────┘
```

**Trust boundaries.**

- **TB-1** Reader's workstation ↔ Okta (browser, public network, TLS)
- **TB-2** AI agent client ↔ AgentCore Gateway (TLS, JWT bearer)
- **TB-3** AgentCore Gateway ↔ Lambda backends (AWS internal, sigv4 via gateway IAM role)
- **TB-4** Reader's workstation ↔ Okta admin API (`OKTA_API_TOKEN`, only during setup)

**Trust assumptions.**

- Okta authorization server is correctly configured and operated by the reader.
- The reader's AWS account is treated as a non-production demo account (IAM, billing, blast
  radius understood by the reader).
- The reader does not modify the demo Lambdas to handle real customer data.

---

## 3. Threats and mitigations (STRIDE)

| # | Threat | STRIDE | Likelihood | Impact | Mitigation in code | Reader responsibility |
|---|--------|--------|------------|--------|--------------------|------------------------|
| T1 | Reader copies demo code into production with no changes; insurance data, IDs, and Cedar policies are exposed publicly. | I | Medium | Medium | README, this document, and `00_okta_setup.ipynb` cell 0 all warn "demo only / non-production". | Adapt principals, scopes, and Cedar policies to real users before any production use. |
| T2 | Hard-coded demo password (`DemoPass123!`) is reused by a reader against a non-trial Okta org. | S, EoP | Low | Medium | `00_okta_setup.ipynb` Cell 12 generates a random 20-char password if `ALEX_PASSWORD` / `JORDAN_PASSWORD` are not set. The password is persisted to `.env` (gitignored) on first run. `.env.example` uses `<your-password>` placeholders. | Do not point the notebook at a non-trial Okta org. Rotate generated passwords if you suspect leakage. |
| T3 | `OKTA_API_TOKEN` (full Okta admin) leaks via accidental commit, screenshot, or notebook output. | I, EoP | Medium | High | `.env` is gitignored. `pre-commit` runs `detect-private-key`, `detect-aws-credentials`, and `git-secrets`. README + notebook cells warn the token is admin-equivalent. | Treat the API token like a root password. Never commit `.env`. Never paste the token into notebook cells.  Revoke the token after the demo. |
| T4 | Notebook cell outputs leak gateway URLs, client IDs, or domain names that allow attackers to enumerate the reader's setup. | I | Medium | Low | Notebooks ship with cell outputs cleared. `.gitignore` blocks `*_executed.ipynb` and `output_*.ipynb` artifacts. | Run `jupyter nbconvert --clear-output` before committing. Treat any URL of the form `<id>.gateway.bedrock-agentcore.<region>.amazonaws.com/mcp` as identifying. |
| T5 | JWT replay against the gateway from a stolen token. | S | Medium | Medium | Tokens are short-lived (Okta default), bound to `allowedClients` and `allowedAudience` on the gateway, validated against JWKS on every request. PKCE on the SPA client prevents auth-code interception. | Tune token lifetime in Okta. Monitor gateway access logs for anomalous `sub` / IP combinations. |
| T6 | Cedar policy bypass — request reaches a Lambda backend without an explicit permit. | EoP | Low | High | Cedar engine is attached in **ENFORCE** mode. Requests with no matching permit are denied. Tool discovery is filtered server-side. | Treat Cedar as the authoritative policy boundary. Do not re-implement auth logic in the Lambda. |
| T7 | Confused-deputy: gateway IAM role has broader Lambda permissions than required, allowing a misconfigured target to invoke an unrelated Lambda. | EoP | Low | Medium | Gateway role's inline policy lists the two demo Lambda ARNs explicitly, not a wildcard. | Apply the same explicit-resource pattern when adding more targets. |
| T8 | Lambda function ingests caller-controlled input (`policy_number`, `query`, `max_amount`) and performs an unsafe operation. | T, I | Low | Medium | Lambdas only read from in-memory dictionaries. No file system, network, or downstream-service calls. Cedar `when { context.input.max_amount <= 100000 }` constrains caller input *before* it reaches the Lambda. | If you replace the demo data with a real backend, validate and bound every field again inside the Lambda. Cedar input checks are a defense-in-depth layer, not a substitute. |
| T9 | Reader runs the demo against a production Okta org, creating demo users / scopes / policies that pollute the production directory. | T, EoP | Medium | Medium | README and Notebook 00 explicitly warn "trial / developer org only". | Use a trial Okta org. If you must run against a shared org, use a dedicated authorization server. |
| T10 | Terraform state file (`*.tfstate`) leaks Lambda ARNs, IAM role names, and account ID. | I | Low | Low | `.gitignore` excludes `terraform/*.tfstate*`, `terraform.tfvars`, and `.terraform/`. | Use a remote backend (S3 + DynamoDB lock) for any non-throwaway deployment. |
| T11 | DoS against the gateway via authenticated-but-malicious traffic. | D | Low | Low | AgentCore Gateway runs as a managed service with AWS-side throttling. Lambdas have small memory / 30 s timeout. | If exposed to untrusted users, place AWS WAF in front and add account-level concurrency limits. |
| T12 | Tampering with notebooks or terraform between fork and run inserts a malicious Lambda or Cedar policy. | T | Low | High | Code is signed by repo commits; pre-commit hooks include `detect-private-key`, `detect-aws-credentials`. | Review any fork / PR diff before applying terraform. Pin terraform module versions. |

**STRIDE legend.** S = Spoofing, T = Tampering, R = Repudiation, I = Information disclosure,
D = Denial of service, EoP = Elevation of privilege. Repudiation is not a major concern for
this demo because the gateway records JWT `sub`, action, and resource on every call.

---

## 4. Out of scope

- Production identity provider hardening (SSO, SCIM provisioning, MFA enforcement).
- Network segmentation (VPC endpoints, PrivateLink) — the demo uses public AWS service
  endpoints.
- Customer data classification, encryption-at-rest with CMKs, audit logging beyond gateway
  defaults.
- Long-term operational concerns (key rotation cadence, incident response, secret scanning in
  CI).
- Threats specific to a particular reader's downstream backends — readers must threat-model
  their own integrations.

---

## 5. Change log

| Date | Author | Change |
|------|--------|--------|
| 2026-05-27 | alickw | Initial threat model created in response to PCSR `V2202797998`. |
