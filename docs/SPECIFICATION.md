# NeoMundi — the specification family

**One place to see every versioned, independently verifiable contract NeoMundi
publishes — instead of three sections of three different documents.**

This is not a claim of formal standard status. No standards body has
adopted any of this. What follows is the thing a standard looks like before
that happens: each piece below is versioned on its own line, has a
conformance mechanism anyone outside NeoMundi can run, and already has at
least one implementation that is not the reference one.

| Contract | Current version | What it specifies | Verify it yourself | Repository |
|---|---|---|---|---|
| Evidence protocol | `evidence-protocol/1`, revision `1.0.0-rc.1` | The archive format an evidence package must follow — members, manifest, hashing. | `pip install neomundi-evidence-verify` — offline, no account, no key. | [neomundi-evidence-gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) |
| Conformance corpus | `1.3.0` | The fixtures (valid and deliberately tampered archives) any implementation of the protocol above can be checked against. | Run the two example commands in the [verifier guide](https://github.com/neomundi-io/neomundi-evidence-gateway/blob/main/verifier/README.md) on the published fixtures. | [neomundi-evidence-gateway](https://github.com/neomundi-io/neomundi-evidence-gateway) |
| RGC — measurement interoperability contract | `0.1.0` in production, `0.3.0` merged into the serving backend | The signed identity/audit record attached to a measurement — what is attested, what is only requested, and by which key. | Verify the Ed25519 signature against the published public key — no call to NeoMundi required. | [neomundi-measurement-interoperability](https://github.com/neomundi-io/neomundi-measurement-interoperability) |
| Metric contract | `v0.0` | The shared vocabulary for reading and comparing signals across systems, kept distinct from any decision made on them. | [`READING_MEASUREMENTS.md`](https://github.com/neomundi-io/neomundi-metric-contract/blob/main/READING_MEASUREMENTS.md) | [neomundi-metric-contract](https://github.com/neomundi-io/neomundi-metric-contract) |

**The RGC number that matters most isn't the version — it's the volume
behind it.** As last recorded in that repository's own
[`SCHEMA_REFERENCES.md`](https://github.com/neomundi-io/neomundi-measurement-interoperability/blob/main/SCHEMA_REFERENCES.md)
(2026-12-14): **18,449 contracts on record, 100% at schema `0.1.0`, 100%
signed** under one key (`kid = neomundi-rgc-2026-01`). `0.3.0` changes
exactly one field (`identity.model` for an undeclared caller) and is merged
into the backend ([Backend PR #115](https://github.com/neomundi-io/Backend_plateforme_v2/pull/115));
this page does not independently reconfirm it live — check
`identity.schema_version` on a freshly issued contract for the current
figure.

**`v0.2.0` is published in the interoperability repository but has never
been produced by the API — 0 of 18,449.** If you are validating a NeoMundi
contract, do not validate it against `0.2.0`.

## What already implements this family, beyond NeoMundi's own tools

Proof that a spec is usable by someone other than its author: the
[Python SDK](https://github.com/neomundi-io/neomundi-python-sdk), the
[integration library](https://github.com/neomundi-io/neomundi-integrations)
(LangChain, LiteLLM, MLflow, OpenTelemetry, Langfuse, Google ADK and others,
each with an evidence level computed in CI) and the
[MCP server](https://github.com/neomundi-io/neomundi-measurement-mcp) all
read and write these same contracts — none of them is the only legitimate
way to produce or consume one.

## What this page is not

- Not a submission to ISO, CEN/CENELEC, AFNOR or any standards body —
  that is a distinct, ongoing effort tracked in
  `neomundi-standards-evidence` (private), which contributes evidence
  *toward* existing external regulations (EU AI Act and beyond); it does
  not make the contracts above an official standard.
- Not a guarantee that any version number here stays stable forever — each
  row names what is produced *today*, and `0.2.0` above is the standing
  example of why that distinction is written down rather than assumed.
