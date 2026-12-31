<div align="center">

[![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](https://github.com/neomundi-io/.github/blob/main/profile/README.md) · [![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](https://github.com/neomundi-io/.github/blob/main/profile/README.fr.md)

# Measuring and overseeing AI systems and agents

Discover how teams measure and oversee their AI systems and agents and demonstrate how they behave. NeoMundi automatically produces technical evidence for audits, insurance assessments, quality checks and regulatory compliance reviews.

Every figure, piece of evidence and capability presented here can be verified.

**Uses** · AI cybersecurity · AI use in shadow IT · Observability · Oversight of AI agents and workflows · Answer reliability and drift monitoring

**Sectors and application areas** · Finance, banking and fintech · Molecular AI · Public sector · Insurance · Human resources and recruitment · Healthcare · Software as a service (SaaS) · General-purpose AI models

[Capability catalogue](https://github.com/neomundi-io/neomundi-capability-registry) · [Connector catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) · [Use cases](https://github.com/neomundi-io/neomundi-use-cases)

</div>

## Use case · Bookings with n8n

Your AI assistant confirmed a booking. Did it appear in the reservation system?

[See the test on ten simulated bookings](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/n8n/README.md)

---

### Our research infrastructure is open. Create your account, experiment, measure, reproduce and challenge our findings.

**[Create your account](https://controltower.neomundi.io/welcome)** ·
**[Station — live observatory](https://station.neomundi.org)** ·
**[Use-case catalogue](https://station.neomundi.org/cas-usage.html)** ·
**[Connector catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)** ·
**[Datasets on Hugging Face](https://huggingface.co/neomundi-research)**

Reproduce a verification with no account and no network, re-run a connector's evidence and tell us
if its level does not hold, or measure a published corpus with your own stack and publish what you
observe — including a disagreement. **E3 means independently reproduced by a third party, and only
a third party can grant it.**


<a id="start-in-one-step"></a>
<a id="connect-your-existing-tools"></a>

## What do you want to check?

| Your question | First step |
| --- | --- |
| **n8n** · Did the provider report token usage for this model call? | [Try the node without a key](https://github.com/neomundi-io/n8n-nodes-neomundi#first-run-without-a-key) on self-hosted n8n |
| **NeoMundi Agentic Metrology · n8n** · When a simulated refund fails, does the agent tell the customer what happened? | [Inspect the n8n workflow](https://github.com/neomundi-io/neomundi-use-cases/blob/b67c89f5952c080b60cfc11a9eb49d70deb4654c/evidence/n8n-mission-agentique/qualification/workflow-tool-failure.json) · [Verify a model-call receipt](https://api.neomundi.io/v1/rgc/verify/36519a60-7ef0-489d-9880-e3396a217eb0) · [Follow the Llama and Mistral comparison](https://station.neomundi.org/agentic-mission-001.html?lang=en) |
| **Chatbot** · Does the refund amount match the policy the assistant cited? | [Compare two answers against one source](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/cohere-document-grounding/README.md) |
| **Application** · How can I measure an existing response? | [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk) · [REST API](https://github.com/neomundi-io/neomundi-runtime-measurement) · [MCP](https://github.com/neomundi-io/neomundi-measurement-mcp) |
| **Audit** · What can an independent reviewer check? | [Inspect 248 signed observations](https://dossier.neomundi.io/evidence-packs/) |
| **Monitoring** · How do answers change from day to day? | [Explore Station observations](https://github.com/neomundi-io/neomundi-station-public) |

<a id="measure-in-five-lines"></a>
<a id="why-teams-trust-neomundi"></a>

## Verify a record without an account

[Open the result in your browser](https://api.neomundi.io/v1/rgc/verify/2be2e954-0684-4311-8a90-42b79920b57b) or run this read-only command.

```sh
curl -fsS https://api.neomundi.io/v1/rgc/verify/2be2e954-0684-4311-8a90-42b79920b57b
```

For this example, `signature_valid` and `payload_hash_match` are both `true`. These checks establish the integrity of the signed record. To confirm that a booking exists, you still need the reservation system’s log.

For your own measurement, [request a signed contract first](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md#2-request-the-signed-interoperability-contract). Then replace the example ID with your request ID. [Verify offline](https://github.com/neomundi-io/neomundi-evidence-gateway)

## Learn more

- **Integrate** · [Connector catalogue](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md) · [Architecture](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md) · [Specifications](https://github.com/neomundi-io/.github/blob/main/docs/SPECIFICATION.md)
- **Evaluate** · [Use cases](https://github.com/neomundi-io/neomundi-use-cases) · [Enterprise dossier](https://dossier.neomundi.io/) · [Data protection](https://github.com/neomundi-io/neomundi-io-data-protection)

<a id="infrastructure-and-programme-support"></a>

**Infrastructure and programme support** · [Infomaniak](https://www.infomaniak.com/) · [OVHcloud](https://startup.ovhcloud.com/) · [NVIDIA Inception](https://www.nvidia.com/en-us/startups/)

[NeoMundi](https://neomundi.io/) · [Discuss a pilot](https://neomundi.io/contact-us/) · [All repositories](https://github.com/orgs/neomundi-io/repositories)
