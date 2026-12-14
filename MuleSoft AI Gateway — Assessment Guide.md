# MuleSoft AI Gateway — Assessment Guide

Dec 14, 2026 · @Stas Kosovskiy

## Overview

MuleSoft AI Gateway is not a separate product. It is a set of AI capabilities on top of the MuleSoft API gateway, giving LLM, MCP and A2A traffic one layer of policies, identity and monitoring. It is managed from Anypoint Platform (API Manager) and sits under the Agent Fabric umbrella.

**2026 renames — expect both names in the client's UI and docs:** Flex Gateway is now **Omni Gateway**, and LLM Proxy is now **Model Proxy**.

*Diagram: All AI traffic flows through one gateway with shared policies (AI Gateway architecture · data plane and control plane)*

Apps and agents call only the gateway. The gateway enforces policies and proxies to LLMs, MCP servers and agents. Configuration and policies come from Anypoint.

| Component | What it does | Where to look |
| --- | --- | --- |
| Omni Gateway (formerly Flex Gateway) | Envoy-based gateway that runs everything | Runtime Manager → Gateways |
| Model Proxy (formerly LLM Proxy) | Single endpoint for multiple LLM providers, routing, token tracking | API Manager → LLM Proxies / Model Proxies |
| MCP instances | Gateway in front of MCP servers, including APIs exposed as MCP | API Manager, Portfolio → MCP Servers |
| A2A instances / A2A Bridge | Gateway in front of agents; the bridge makes non-A2A agents (e.g. Agentforce) A2A-compliant | API Manager, Agent Fabric |
| Agent Registry (Portfolio) | Inventory of agents, MCP servers, model proxies, APIs and gateways | Agent Fabric → Registry |
| Agent Broker | Orchestrates multi-agent workflows over A2A/MCP | Agent Fabric |

**Model Proxy — key facts:**

- Providers: OpenAI, Azure OpenAI, Google Gemini, Anthropic, Bedrock Anthropic, NVIDIA Nemotron.
- Endpoint format is chosen at creation and can't be changed. OpenAI format supports multi-routing and fallback; native Gemini/Anthropic formats do not.
- Routing: model-based (static, by model name) or semantic (by prompt topic, via an embedding service).
- Semantic caching supports only Azure AI Search as the vector store.
- Deployment: Managed Omni Gateway or Self-Managed in Connected Mode. Up to 50 Model Proxies per Large gateway.
- Token tracking by proxy, application, business group and day — the basis for FinOps.
- Licensing: included at no extra cost on Platinum, Titanium, Unlimited and Integration Advanced tiers.

## Policies available out of the box

Every Model Proxy gets three default policies: Client ID Enforcement, Model Proxy Core, and Model Based or Semantic Routing. Everything else — content safety, PII, limits — the client adds under the AI Policies tab. Outbound policies and SLA-based Rate Limiting are not supported.

| Traffic | Policy | Purpose |
| --- | --- | --- |
| LLM | LLM Token Based Rate Limit | Token limits (OpenAI format) — cost control, DoS |
| LLM | Regex Prompt Guard | Blocks prompts matching deny-list regex |
| LLM | LLM PII Detection | Detects PII in LLM traffic |
| LLM | Bedrock Guardrails, Azure Content Safety, Google Model Armor, CrowdStrike AIDR, F5 Guardrails | External guardrails: prompt injection, toxicity, data leakage |
| LLM | Model Proxy Request Compression | Compresses requests |
| MCP | MCP Attribute-Based Access Control | Access to tools/resources/prompts by claims, headers, IP |
| MCP | MCP Global Access | Allow/block lists for tools |
| MCP | MCP PII Detector | Blocks PII in elicitation responses to MCP servers |
| MCP | MCP Schema Validation | Validates requests against the MCP spec |
| MCP | MCP Tool Mapping | Renames tools and rewrites descriptions |
| MCP | MCP Payload Optimization | HTML → Markdown, trims responses to save tokens |
| A2A | A2A PII Detector, Schema Validation, Token Based Rate Limit, Agent Card | PII, validation, limits, correct Agent Card URL |
| A2A + MCP | Agent Connection Telemetry | Counts requests to agents and MCP servers |

Standard gateway policies also apply: JWT Validation, OAuth 2.0 Token Introspection, IP allowlist, CORS, Spike Control, Header Injection and others. These usually provide end-user authentication, not just app authentication.

## Configuration review checklist

Ask for read-only access to Anypoint (API Manager, Runtime Manager, Agent Fabric) and work through this list.

**Inventory and coverage**

- [ ] All Model Proxy, MCP and A2A instances listed and reconciled with Agent Registry
- [ ] Any LLM calls bypassing the gateway (direct OpenAI/Azure keys in apps, open egress)
- [ ] Which providers and models are connected, and who approved them

**Gateway and deployment**

- [ ] Managed or Self-Managed (Connected Mode); Omni/Flex Gateway version and upgrade plan
- [ ] Self-managed hosting: K8s/VM, network isolation, TLS on inbound and outbound
- [ ] HA: replica count, gateway size, 50-proxy limit on Large

**Identity and secrets**

- [ ] Beyond default Client ID Enforcement — JWT/OAuth with end-user identity
- [ ] How provider API keys are stored, who can access them, rotation
- [ ] Anypoint permissions: who can create/change proxies and policies (API Creator, Org Admin)

**Policies (AI Policies tab)**

- [ ] Token Based Rate Limit enabled, limits per application
- [ ] PII Detection mode (block vs detect-only), which PII types
- [ ] Provider guardrails (Bedrock, Azure Content Safety, Model Armor, etc.) or Regex Prompt Guard only
- [ ] Policy order: authentication and limits before guardrails
- [ ] MCP: ABAC and Global Access restrict tools; Schema Validation enabled
- [ ] Model responses are not inspected by outbound policies — what covers that risk

**Routing and data**

- [ ] Model-based or semantic routing; fallback route and destination (no data leaking to another provider)
- [ ] Semantic cache: what is cached, isolation between users/tenants, TTL
- [ ] Provider regions and data residency

**Observability**

- [ ] Token tracking by app and business group, budgets and alerts
- [ ] Request logs: are prompts (and PII) logged, where do logs go (SIEM), retention
- [ ] Alerts on guardrail blocks, token spikes, 4xx/5xx errors

## Interview questions for a client already running AI Gateway

The goal is to learn how the gateway works in practice, not how it was designed. For every answer, ask for evidence: a policy screenshot, a dashboard, a log export or a ticket.

**1. Current usage**

1. How many Model Proxy, MCP and A2A instances are in production? How many apps and agents are connected?
2. Which use cases go through the gateway: chatbots, RAG, agents that take actions, internal assistants?
3. What is the volume: requests and tokens per day or month, trend, peak load?
4. Which models and providers are actually used, and which are connected but unused?
5. Which teams use the gateway, and how do they onboard (self-service, request, manual provisioning)?

**2. Coverage and bypass paths**

1. What share of the company's total LLM traffic goes through the gateway? How do you measure it?
2. Are there direct calls to OpenAI/Azure/Anthropic that bypass the gateway? Is egress to provider APIs blocked?
3. Where else do provider keys live (code, CI/CD, notebooks, SaaS integrations)?
4. Do you use Agentforce, Copilot or other SaaS assistants that reach LLMs outside the gateway?

**3. Identity and access**

1. How are gateway clients authenticated: client ID/secret only, or JWT/OAuth from your IdP?
2. Does the gateway see the end user or only the application? Can you trace who sent a specific prompt?
3. How are client credentials issued and revoked? Do they expire and rotate?
4. How do agents get permissions on MCP tools: their own service account or on behalf of the user?
5. Who in Anypoint can create proxies and remove policies in production? When were these permissions last reviewed?

**4. Policies and their effectiveness**

1. Which policies run on each proxy beyond the defaults? Are they the same everywhere or tiered by criticality?
2. PII Detection: does it block or only log? Which data types does it catch? How many hits per month?
3. Which guardrails do you use (Regex, Bedrock, Azure Content Safety, Model Armor, etc.)? How are thresholds set?
4. What is the false-positive rate? Have teams asked to disable a policy because of it?
5. How are model responses protected, given that outbound policies aren't supported?
6. Have you tested the policies with attacks: prompt injection, jailbreak, PII extraction? Is there a report?
7. What token limits are in place, and at what level (app, team, proxy)?

**5. MCP and agents**

1. Which MCP servers are registered? Are any public or third-party?
2. Which tools can change data (write, delete, payments, sending email)?
3. Are tools restricted via ABAC/Global Access? Does each agent see only the tools it needs?
4. Is there human approval for critical actions?
5. How is a new MCP server reviewed before it's added to the Registry?

**6. Data, routing and providers**

1. Which data classes are sent to LLMs? Is there a policy on what can and can't be sent?
2. What are the provider terms: zero data retention, no training on your data, region, BAA/DPA?
3. Where does fallback route to? Do its provider and region meet your requirements?
4. Do you use semantic routing and semantic cache? How is the cache isolated between users?

**7. Monitoring, cost and incidents**

1. Where do gateway logs go? Are there SIEM detections for AI events?
2. Are full prompts and responses logged? Who can access them, how long are they kept, is PII masked?
3. Who reviews token reports? Are there budgets and alerts?
4. Have there been AI incidents or near misses? How were they handled?
5. Is there a runbook and a kill switch: how fast can you disable a model, proxy or tool?

**8. Operations and change management**

1. How are policies changed: through IaC/CI/CD or manually in the UI? Are changes reviewed and audited?
2. Which Omni/Flex Gateway versions are running, and how often are they upgraded?
3. How is HA set up, and what happens to apps if the gateway goes down (fail-open or fail-closed)?
4. Who owns the gateway, and who owns AI policies — platform, integration or security?

## Key findings to establish

By the end of the assessment you should be able to answer these eight questions. They become the findings in your report.

| What to establish | Why it matters | How to verify |
| --- | --- | --- |
| Real coverage: share of AI traffic through the gateway | Gateway controls don't protect traffic that bypasses it | Egress logs, provider invoices vs gateway tokens, key scan in code |
| Policy maturity: defaults or real protection | Defaults = Client ID and routing only | Policy export across all proxies |
| Whether policies actually work | Enabled ≠ effective | Test requests with PII and injection, hit statistics |
| Attribution: is the end user visible | Without it, no investigation and no least privilege | Sample log entry for one request |
| Agent risk: what actions agents can take | Main risk is write tools without control | MCP tool list with permissions, ABAC settings |
| Data flows: what data goes where | Compliance (HIPAA, GDPR, PCI), data residency | Data flow diagram, provider contracts |
| Observability and response | Incidents must be seen and stopped | SIEM detections, runbook, kill switch demo |
| Operating model: ownership and change | Without an owner, policies drift | RACI, change process, Anypoint audit log |

**Considerations when scoring:**

- Product limitations aren't the client's fault: no outbound policies on Model Proxy, fixed endpoint format, fallback only in OpenAI format. Assess what compensating controls cover them.
- The gateway is one layer. RAG source protection, output validation in the app and permissions in target systems are outside its scope.
- Industry and regulation shift priorities: in healthcare — PHI and BAA; in finance — audit and attribution.
- Licensing tier matters: some features are only on Platinum, Titanium, Unlimited, Integration Advanced — reflect this in recommendations.
- Developer experience drives coverage: if onboarding to the gateway is slow or hard, teams go direct.

## Red flags mapped to OWASP LLM Top 10

The most common finding: the gateway is deployed but runs only default policies — Client ID and routing, with no guardrails, PII detection or limits.

| Red flag | Risk | OWASP LLM 2025 |
| --- | --- | --- |
| Regex Prompt Guard only, no ML guardrails | Filter bypass, prompt injection | LLM01 Prompt Injection |
| PII Detection off or detect-only | PII/PHI leaks to the provider | LLM02 Sensitive Information Disclosure |
| Model responses not inspected at all | Data leakage and harmful content in output | LLM05 Improper Output Handling |
| Agents with broad MCP tools, no ABAC/Global Access | Agent does more than it should | LLM06 Excessive Agency |
| Public MCP servers in Registry without review | Supply chain, malicious instructions in tool descriptions | LLM03 Supply Chain |
| No Token Based Rate Limit, no budgets | Denial of wallet, overspend | LLM10 Unbounded Consumption |
| Client ID only, no end-user identity | No attribution, no least privilege | LLM06 / IAM |
| Fallback to a provider without DPA or in another region | Data residency violation | LLM02 / compliance |
| Shared semantic cache without isolation | One user sees another user's response | LLM02 |
| Prompts with PII logged without masking | Secondary leak via logs | LLM02 |
| Direct LLM calls bypassing the gateway | All governance bypassed | Shadow AI |
| Policies changed manually in UI, no IaC or review | Drift, silent removal of controls | Change management |

## Best-practice recommendations

First force all AI traffic through the gateway and tie it to a user. Then add content protection. Then automate governance.

**P1 — do now**

1. **Gateway as the only path to LLMs.** Block egress to provider APIs for everything except the gateway. Give provider keys only to the gateway; revoke all others.
2. **End-user identity.** Add JWT Validation against the corporate IdP on top of Client ID. Log user ID and app ID on every request.
3. **Token Based Rate Limit on every proxy.** Per-app limits, budgets and overspend alerts.
4. **PII Detection in blocking mode** for data that must not reach the provider. Start in detect mode, tune, then switch to block.
5. **Least privilege for MCP.** Use MCP Global Access and ABAC so each agent sees only its own tools. Require human approval for write actions.
6. **Logs to SIEM.** Send request metadata and policy hits to the SIEM. Keep full prompts only with PII masking, restricted access and short retention.

**P2 — next 1–3 months**

1. **ML guardrails, not just regex.** Add Bedrock Guardrails, Azure Content Safety or Model Armor, in the same cloud as the main provider. Keep Regex Prompt Guard as a fast extra layer.
2. **Response protection.** The gateway doesn't inspect model output, so validate and filter it in the app or via provider guardrails. Document this as a compensating control.
3. **Data and providers.** Classify data for AI use; require ZDR and no-training terms in contracts; allow fallback only to approved providers and regions.
4. **Tiered policy profiles.** Separate proxies for internal, customer-facing and sensitive use cases, each with its own policy set.
5. **MCP server onboarding process.** Security review before adding to the Registry, especially public servers; enable MCP Schema Validation; monitor changes to tool descriptions.
6. **Runbook and kill switch.** Cover prompt-based data leak, compromised key, and an agent taking unwanted actions. Rehearse disabling a proxy and a tool.

**P3 — maturity and scale**

1. **Policy as code.** Keep policies and proxies in Git, deploy via CI/CD (Anypoint CLI, Terraform), review changes, alert on manual UI edits.
2. **Regular red teaming through the gateway.** Automated tests (Garak, PyRIT, promptfoo) against OWASP LLM Top 10 after every policy or model change.
3. **FinOps.** Chargeback by business group, route simple tasks to cheaper models, semantic cache isolated per user or tenant.
4. **Single inventory.** Every agent, MCP server and model in Agent Registry with an owner, data class and review date. Reconcile against cloud invoices quarterly.
5. **Governance.** RACI across platform, integration and security; map controls to NIST AI RMF and ISO 42001; review Anypoint permissions quarterly.
6. **Operational resilience.** Gateway HA, an explicit fail-open or fail-closed decision per use case, and an Omni Gateway upgrade plan.

## Sources

- [MuleSoft Docs — Model Proxy overview](https://docs.mulesoft.com/gateway/latest/flex-gateway-llm-proxy)
- [MuleSoft Docs — Apply Model Proxy Policies](https://docs.mulesoft.com/gateway/latest/llm-proxy-policies)
- [MuleSoft Docs — Inbound Policies Directory (LLM, MCP, A2A)](https://docs.mulesoft.com/gateway/1.12/policies-included-directory)
- [MuleSoft Docs — Creating an LLM Proxy](https://docs.mulesoft.com/gateway/latest/flex-gateway-llm-proxy-create-llm-proxy)
- [MuleSoft Docs — Agent Fabric](https://docs.mulesoft.com/agent-fabric/)
- [MuleSoft Blog — AI Gateway tutorial](https://blogs.mulesoft.com/dev-guides/ai-gateway-tutorial/)
- [MuleSoft Blog — Introducing AI Gateway](https://blogs.mulesoft.com/news/ai-gateway/)
- [MuleSoft — AI Gateway announcement](https://www.mulesoft.com/platform/ai-gateway-announcement)
