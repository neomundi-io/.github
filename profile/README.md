<div align="center">

[![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md) · [![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README.fr.md)

# NeoMundi
### Verifiable evidence of AI behavior.

**Connect your existing AI stack.**  
**Measure AI behavior continuously.**  
**Generate verifiable evidence on demand.**

NeoMundi combines runtime measurement, traceability and provenance to document AI systems without replacing your existing infrastructure.

**Evidence Packs** — EU AI Act, ISO and due diligence: one infrastructure to support audits, oversight and compliance work.

**One measurement layer.**  
**Multiple use cases.**  
**Multiple infrastructures.**

**INSTALL → TRACE → MEASURE → VERIFY → ACT**

[![EU AI Act Evidence Pack](https://img.shields.io/badge/EU_AI_Act-Evidence_Pack_demonstration-D4A545?style=flat-square)](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)
[![PyPI version](https://img.shields.io/pypi/v/neomundi?style=flat-square&label=pip%20install%20neomundi)](https://pypi.org/project/neomundi/)
[![Measurement API](https://img.shields.io/badge/API-REST%20%2B%20SSE-2563eb?style=flat-square)](https://github.com/neomundi-io/neomundi-runtime-measurement)
[![Qualified compatibilities](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/neomundi-io/neomundi-integrations/main/badges/qualified-compatibilities.json&style=flat-square)](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)
[![Integrations](https://img.shields.io/badge/Integrations-Catalogue-7c3aed?style=flat-square)](https://github.com/neomundi-io/neomundi-integrations)
[![Evidence](https://img.shields.io/badge/Evidence-independent%20verifier-D4A545?style=flat-square)](https://github.com/neomundi-io/neomundi-evidence-gateway)
[![Station](https://img.shields.io/badge/Station-campaigns-0f766e?style=flat-square)](https://github.com/neomundi-io/neomundi-station-public)
[![Use cases](https://img.shields.io/badge/Use_cases-Explore-64748b?style=flat-square)](https://github.com/neomundi-io/neomundi-use-cases)

**[→ NeoMundi Technical and Documentation Portal](https://neomundi-io.github.io/neomundi-evidence-gateway/)** — intended primarily for CIOs, CTOs, architects and technical teams who want to explore NeoMundi's infrastructure, capabilities, qualified configurations, regulatory coverage and integration options.

**[See the EU AI Act Evidence Pack](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)** · **[Download & verify it](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/#verify)** · **[Independent verifier](https://github.com/neomundi-io/neomundi-evidence-gateway/tree/main/verifier)**

**[Interactive product demo](https://neomundi.io/demo/)** · **[Quick start](#quick-start)** · **[Explore use cases](https://github.com/neomundi-io/neomundi-use-cases)** · **[Create an account](https://controltower.neomundi.io/welcome)**

[Product architecture](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md) · [All components](https://github.com/orgs/neomundi-io/repositories)

**[neomundi.io](https://neomundi.io/)**
</div>

---

## Where to start, by role

| Who | What they need | Where |
|---|---|---|
| Executives and decision-makers | Understand the value delivered | [Business outcomes](#business-outcomes) |
| DPOs and compliance officers | Understand the regulatory contribution | [EU AI Act Evidence Pack](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) |
| CIOs, CTOs and architects | Evaluate the infrastructure | [NeoMundi Technical and Documentation Portal](https://neomundi-io.github.io/neomundi-evidence-gateway/) |
| Developers and integrators | Connect their systems | [Integration library](https://github.com/neomundi-io/neomundi-integrations) |
| Auditors and researchers | Examine and reproduce the evidence | [Independent verifier](https://github.com/neomundi-io/neomundi-evidence-gateway/tree/main/verifier) |

## Evidence Packs

The first pack, **EU AI Act**, assembles runtime observations, provenance and available evidence into a structured dossier with explicit scope, mappings to a versioned reference framework and documentary limitations.

🟢 **A real example is published, and you can take it apart.**
**[Interactive demonstration →](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/)** · **[Download & verify →](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/#verify)**

Built from **248 instrumented observations** of a frozen dossier, measured under measurement version `3.5.0`. It carries an executive PDF, a detailed evidence report, the complete machine-readable pack and a SHA-256 manifest. No account, no API key, no billed call.

| What you can check | With what | State |
|---|---|---|
| the bytes you downloaded are the bytes published | the SHA-256 manifest — in your browser, or `sha256sum` | 🟢 |
| the record was emitted by this instrument and is unaltered | `GET /v1/rgc/verify/{request_id}` — **no key, no account** | 🟢 |
| the archive members are internally consistent | `sha256sum -c checksums.sha256` inside the pack | 🟢 — and it is **not** an origin proof |
| an independent CLI verifier covers this dossier format | `neomundi-evidence-verify` | 🔴 **not yet** — it reads Evidence *archives*, not the dossier schema |

⚠ **This is a demonstration pack, not a client offer.** It shows the deliverable on a documented, frozen dossier; a client engagement needs its own scope, instrumentation and qualification.

🔴 In that dossier, **0 of the 30 requirements are fully documented by measurement**, and **none of the 30 mappings has been reviewed by a lawyer**. Those are results, stated on the page, not omissions.

ISO and due diligence packs are the next extensions. An Evidence Pack supports audit and compliance work; it is neither a certification nor a declaration of conformity.

## The problem

An AI feature can pass every test and still be impossible to account for.

- **Three weeks later, a customer disputes an answer.** You have a log line, not the behaviour.
- **Your vendor reports an average.** You cannot tell a measured signal from one that never ran.
- **An auditor asks for proof.** Everything you can show comes from you, and that is exactly the problem.

NeoMundi keeps the observation, measures the behaviour with its provenance attached, and makes the
record verifiable by someone who does not trust you.

## What you get, in one journey

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/neomundi-io/.github/main/profile/assets/journey-en-dark.svg">
    <img alt="NeoMundi product journey in five steps: INSTALL, pip install neomundi; TRACE, one observation per interaction; MEASURE, 5 signals with provenance; VERIFY, hash and signature, no key needed; ACT, export, attest and hand over." src="https://raw.githubusercontent.com/neomundi-io/.github/main/profile/assets/journey-en-light.svg" width="100%">
  </picture>
</p>

| Step | What it actually does | Available |
|---|---|---|
| **INSTALL** | `pip install neomundi` — one runtime dependency, typed, no host assumed | **Yes** — [PyPI](https://pypi.org/project/neomundi/) |
| **TRACE** | You instrument your own call. The SDK times it, carries your correlation id, submits the interaction and reports whether the server **recorded** it — not just acknowledged it. | **Yes.** There is no trace-only route: a trace is a measured observation, and it is metered. |
| **MEASURE** | Five behavioural signals, each with its evaluator fingerprints. A signal that was not measured is **never** published as a number. | **Yes** — [signal semantics](https://github.com/neomundi-io/neomundi-metric-contract) · [what evaluators can and cannot establish](https://github.com/neomundi-io/neomundi-metric-contract/blob/main/EVALUATORS.md) |
| **VERIFY** | We recompute the canonical hash from the stored observation and verify an Ed25519 signature — through routes that need **no API key**. Archive integrity is checked by a **separate, independent** verifier. | **Yes** — [Evidence](https://github.com/neomundi-io/neomundi-evidence-gateway) · [`neomundi-evidence-verify`](https://pypi.org/project/neomundi-evidence-verify/) |
| **ACT** | Today: audit, export (PDF / JSON / CSV), signed attestation, hand-over to a third party. | **Yes, for those four.** Thresholds, alerting and SLA monitoring are **not** part of the product. |

**What VERIFY does not mean.** It establishes that a record was emitted by this platform and has not
been altered. It does **not** establish that an AI answer was true. We keep those two apart on
purpose, and so should any deck built from this page.

## Quick start

```sh
pip install neomundi
```

```python
import os
from neomundi import NeoMundiClient

with NeoMundiClient(
    api_key=os.environ["NEOMUNDI_API_KEY"],
    base_url="https://api.neomundi.io",
) as client:

    # You call your own model. NeoMundi measures what came back.
    with client.trace(model_name="gpt-4o") as t:
        answer, usage = my_llm(question)
        t.record(prompt=question, response=answer,
                 token_count=usage.total_tokens)

    r = t.record_
    print(r.request_id)                               # the correlation key
    print(r.result.governance.decision)               # ALLOW / FLAG
    print(r.result.format_score("g_score"))           # None stays None
    print(r.result.measured_signals)                  # what was measured
    print(r.result.unmeasured_signals)                # and why the rest was not
    print(r.result.get("log_persisted"))              # was it recorded?
```

Then verify the wire contract the API commits to — **no key, no account, right now**:

```sh
curl https://api.neomundi.io/v1/contracts/govern-rest-1.0.json
```

`token_count` and `latency_ms` are never invented for you: without them nothing is sent.
[Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) ·
[Français](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/README_FR.md) ·
[Known limitations](https://github.com/neomundi-io/neomundi-python-sdk/blob/main/KNOWN_LIMITATIONS.md)


## Already using LangChain, LiteLLM, MLflow, OpenTelemetry, Langfuse, Google ADK, n8n, the OpenAI Agents SDK or the Microsoft Agent Framework?

**Integrate with your existing AI stack.** One measurement API. Published integrations. Verifiable evidence.

You do not write a measurement call per call site. You attach the measurement where your stack
already has a hook — a callback, a callback handler, a span processor, a trace processor — and the
observation carries the latency and the token count **that host actually observed**. Nothing is
invented to fill a gap: a count the provider never published is reported as absent, not as zero.

| Your stack | Package | Evidence |
|---|---|---|
| **LangChain** | [`langchain-neomundi`](https://pypi.org/project/langchain-neomundi/) | **E2** |
| **LiteLLM** | [`litellm-neomundi`](https://pypi.org/project/litellm-neomundi/) | **E2** |
| **MLflow** | [`mlflow-neomundi`](https://pypi.org/project/mlflow-neomundi/) | **E2** |
| **Microsoft Agent Framework** | [`agent-framework-neomundi`](https://pypi.org/project/agent-framework-neomundi/) | **E2** |
| **OpenAI Agents SDK** | [`openai-agents-neomundi`](https://pypi.org/project/openai-agents-neomundi/) | **E2** |
| **OpenTelemetry** | [`otel-neomundi`](https://pypi.org/project/otel-neomundi/) | **E2** |
| **Langfuse** | [`langfuse-neomundi`](https://pypi.org/project/langfuse-neomundi/) | **E2** |
| **Google ADK** | [`adk-neomundi`](https://pypi.org/project/adk-neomundi/) | **E2** |
| **n8n** | [`n8n-nodes-neomundi`, built from source](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/n8n) | **E2** |

```sh
pip install langchain-neomundi
```

The table lists the hosts whose integration carries evidence level **E2**. The library also
publishes integrations at **E1** (CrewAI); the generated catalogue below holds the full list and
every level, and it is the only surface that keeps a count.

### Also compatible, via an existing connector — not a separate package

🔴 **Four more tools, each reusing one of the connectors above rather than shipping its own
package.** A compatibility obtained by reuse gets the same visibility as a dedicated connector, and
is never presented as an independent package when it is not one — see each entry's own row in the
[generated catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)
for its full evidence and limits. No logo: brand usage terms for these four commercial platforms
have not been verified — name only, until that is settled.

| Tool | Reuses | Evidence | Status |
|---|---|---|---|
| **Credo AI** | OpenTelemetry (`otel-neomundi`) | **E1** | qualified |
| **Fiddler** | OpenTelemetry (`otel-neomundi`) | **E1** | qualified |
| **OVHcloud AI Endpoints** | LiteLLM (`litellm-neomundi`) | **E1** | qualified |
| **ValidMind** | OpenTelemetry (`otel-neomundi`) | **E1** | qualified |

**[→ Full entry for each, with its benefit, its limits and a runnable demo](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)**

**The evidence level is computed, not claimed.** An integration that advertises **E2** carries a
proof under `evidence/` that CI opens and reads, and whose numbers must agree with what it asserts.
Otherwise the pull request does not land.

**[Integration library](https://github.com/neomundi-io/neomundi-integrations)** ·
**[Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)** ·
**[Roadmap of candidate hosts](https://github.com/neomundi-io/neomundi-integrations#future-integrations--roadmap)**

## Architecture and ecosystem

| Component | Role | Start here |
|---|---|---|
| **Python SDK** | Transports and exposes measurements. Embeds no threshold and derives no verdict — interpretation stays in your application. | [SDK](https://github.com/neomundi-io/neomundi-python-sdk) · [PyPI](https://pypi.org/project/neomundi/) |
| **Measurement API** | Measures, persists, exports and signs. REST post-call and SSE generation proxy. | [Runtime Measurement](https://github.com/neomundi-io/neomundi-runtime-measurement) · [Quickstart](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md) |
| **RGC interoperability contract** | Published JSON interface for transporting signed, versioned runtime measurements to independent consumers. The consumer verifies and applies its own policy; the contract does not grant execution authority. | [RGC contract · schema, examples and verification](https://github.com/neomundi-io/neomundi-measurement-interoperability) |
| **Integrations** | Attach the measurement where your framework already has a hook. Published packages, each with a *computed* evidence level and its own named refusals. | [Integration library](https://github.com/neomundi-io/neomundi-integrations) · [Catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) |
| **MCP** | Access measurement from AI assistants and agent tooling, with response-contract validation. | [Measurement MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| **Evidence** | Independent verification: archive integrity, artefact links, Ed25519 attestations. Reports what is demonstrated **and what is untested**. | [Evidence gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) · [Verifier guide](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md) |
| **Station** | Controlled campaigns: run, retain, capture context and provenance, export auditable records. | [Station](https://github.com/neomundi-io/neomundi-station-public) · [Pilot guide](https://github.com/neomundi-io/neomundi-station-public/blob/main/START_HERE.md) |
| **Control Tower (web)** | Operator interface: live measurement console, consumption, reports, exports, signed contracts. | [Create an account](https://controltower.neomundi.io/welcome) |

How these fit together, with each capability's state and limit:
**[Product architecture](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md)** —
and the audit it is built on, claim by claim:
**[Functional audit, 2026-11-15](https://github.com/neomundi-io/.github/blob/main/docs/V2_FUNCTIONAL_AUDIT_2026-11-15.md)**.

## Business outcomes

| Use case | State | What it rests on |
|---|---|---|
| **AUDIT** — reconstitute, examine, prove | **Available today** | A retrievable observation, per-signal provenance, PDF / JSON / CSV export, and two public verification routes that need no key |
| **SLA** — monitor, qualify deviations | **Roadmap** | The raw material exists; there is no threshold engine, no alerting and no drift measure. Not a product today. |
| **EU AI Act** — document technical evidence | **Demonstration pack available** · client offer in preparation | Observations, provenance and signed contracts; structured dossier without a compliance verdict. [See it, download it, verify it](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/). |

Signal qualification and extended evaluator testing are development directions, not features.
Measurements support human oversight and technical decisions; they are not certification of truth
or legal compliance.

## Start here

**1. [Install the SDK](https://pypi.org/project/neomundi/)** → **2. [Explore the documentation](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md)** → **3. [Run your first measurement](https://controltower.neomundi.io/welcome)**

**Explore further:** [Use cases and pilots](https://github.com/neomundi-io/neomundi-use-cases) ·
[Experimental qualification](https://github.com/neomundi-io/neomundi-metrology-validation) ·
[Exchange contracts](https://github.com/neomundi-io/neomundi-measurement-interoperability) ·
[Hugging Face · NeoMundi Research](https://huggingface.co/neomundi-research) ·
[AI Observatory](https://github.com/neomundi-io/neomundi-ai-observatory)

**Governance and data:** [AI Act & GDPR operational evidence](https://github.com/neomundi-io/ai-act-rgpd) ·
[Data protection and confidentiality](https://github.com/neomundi-io/neomundi-io-data-protection).
Data flows and retention depend on the integration and deployment path.

**Discuss a pilot:** [contact@neomundi.io](mailto:contact@neomundi.io)

## Infrastructure and programme support

NeoMundi benefits from infrastructure and startup-program support:

- [Infomaniak](https://www.infomaniak.com/) — infrastructure partner.
- [OVHcloud Startup Program](https://startup.ovhcloud.com/) — programme participant.
- [NVIDIA Inception](https://www.nvidia.com/en-us/startups/) — programme member.

These relationships do not imply certification or endorsement of scientific results.

<div align="center">

**[Explore NeoMundi](https://neomundi.io)** · **[Use cases](https://github.com/neomundi-io/neomundi-use-cases)** · **[Discuss a pilot](mailto:contact@neomundi.io)**

**Sophisticated technology.**  
**Simple experience.**  
**Verifiable evidence.**

</div>
