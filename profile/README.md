<div align="center">

[![English](https://img.shields.io/badge/EN-English-2563eb?style=flat-square)](README.md) · [![Français](https://img.shields.io/badge/FR-Fran%C3%A7ais-2563eb?style=flat-square)](README.fr.md)

# NeoMundi

**Measure the behavior of your AI systems in production.**

A single measurement can inform your operational rules, your evaluations, and your verifiable audit evidence.

See how it works in the Apple example. Follow a response from review to the evaluation verdict, then verify the signed record.

**[See one measurement, three benefits](https://github.com/neomundi-io/neomundi-use-cases/blob/main/evidence/one-measure-three-results/README.md#apple)**

[![Get an API key — 500 free observations](https://img.shields.io/static/v1?label=API&message=500%20free%20observations&color=1d4ed8&style=flat)](https://controltower.neomundi.io/welcome)

</div>

## Start in one step

| I want to… | Go |
| --- | --- |
| Measure from my AI assistant | [MCP server](https://github.com/neomundi-io/neomundi-measurement-mcp#try-your-first-measurement) |
| Check token usage in a self-hosted n8n workflow | [Get the NeoMundi node on npm](https://www.npmjs.com/package/n8n-nodes-neomundi) · [Try it without an API key](https://github.com/neomundi-io/neomundi-integrations/tree/main/integrations/n8n) |
| Measure inside my application | [Python SDK](https://github.com/neomundi-io/neomundi-python-sdk#measure) · [REST quickstart](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md) · [Framework integrations](https://github.com/neomundi-io/neomundi-integrations/blob/main/GETTING_STARTED.md) |
| Verify real evidence, no account needed | [EU AI Act Evidence Pack](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) |

## Measure in five lines

```sh
pip install neomundi
```

```python
import os
from neomundi import NeoMundiClient

with NeoMundiClient(api_key=os.environ["NEOMUNDI_API_KEY"],
                    base_url="https://api.neomundi.io") as client:
    with client.trace(model_name="gpt-4o") as t:
        answer, usage = my_llm(question)
        t.record(prompt=question, response=answer, token_count=usage.total_tokens)

print(t.record_.request_id)          # measurement ID
print(t.record_.result.measured_signals)
```

Use that ID to [request the signed contract](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md#2-request-the-signed-interoperability-contract). Once the contract has been issued, anyone can verify its signature and digest without a key using `GET https://api.neomundi.io/v1/rgc/verify/{request_id}`.

## Connect your existing tools

**Self-hosted n8n.** Install `n8n-nodes-neomundi` under **Settings → Community nodes**. Add NeoMundi after a model call and leave **Submit** off. You can check whether the provider returned a token count before sending anything to NeoMundi. The node flags missing or estimated counts.

**LangChain.** Install the connector with `pip install langchain-neomundi`.

The catalog also covers LiteLLM, MLflow, OpenTelemetry, Langfuse, Google ADK, OpenAI Agents and Microsoft Agent Framework. It shows what each connector captures, its evidence level and what you can try without a key.

**[See all integrations →](https://github.com/neomundi-io/neomundi-integrations/blob/main/CATALOG.md)**

## Why teams trust NeoMundi

- **Signed evidence from your measurements.** An issued RGC contract carries an Ed25519 signature and a canonical hash.
- **Independently verifiable.** An open-source verifier — [`neomundi-evidence-verify`](https://pypi.org/project/neomundi-evidence-verify/) — checks evidence without us.
- **Honest numbers.** A signal is published only when it was measured, with its provenance attached.
- **Audit-ready.** PDF, JSON and CSV exports, signed attestations, and [EU AI Act Evidence Packs](https://neomundi-io.github.io/neomundi-evidence-gateway/demo/) that feed your compliance file.
- **European infrastructure.** Built on [Infomaniak](https://www.infomaniak.com/) and [OVHcloud](https://startup.ovhcloud.com/); member of [NVIDIA Inception](https://www.nvidia.com/en-us/startups/).
- **Listed where the ecosystem already looks.** NeoMundi appears in [LangChain's official integrations directory](https://docs.langchain.com/oss/python/integrations/providers/all_providers), on the [Dify plugin marketplace](https://marketplace.dify.ai/plugins/neomundi/neomundi), and in the official [Model Context Protocol registry](https://registry.modelcontextprotocol.io) — also browsable on [glama.ai](https://glama.ai/mcp/servers/neomundi-io/neomundi-measurement-mcp) — pages we do not control, not compatibility claims we make about ourselves.

## Learn more

[Product architecture](https://github.com/neomundi-io/.github/blob/main/docs/PRODUCT_ARCHITECTURE.md) ·
[Specification family](https://github.com/neomundi-io/.github/blob/main/docs/SPECIFICATION.md) ·
[Use cases](https://github.com/neomundi-io/neomundi-use-cases) ·
[Evidence gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) ·
[Station](https://station.neomundi.org/) ·
[Data protection](https://github.com/neomundi-io/neomundi-io-data-protection) ·
[All repositories](https://github.com/orgs/neomundi-io/repositories)

<div align="center">

**[Get your API key](https://controltower.neomundi.io/welcome)** · **[Discuss a pilot](mailto:contact@neomundi.io)** · **[neomundi.io](https://neomundi.io)**

</div>
