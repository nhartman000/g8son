# G8SON — Gate Sequential Object Notation

**G8SON — Gate Sequential Object Notation** is the MG8 policy-owner's portable gate-definition format. The rule owner authors, approves, versions and signs the gates; the customer supplies context; the operator runs them.

## MG8 engineering standard — ownership and responsibilities

MG8 is a portable engineering standard for gated execution, not a domain-specific compliance platform. The container format, runtime and conformance suite are the common engineering contract; the rules and decisions remain with the parties that own them.

| Seat | Owns / controls | Responsibility |
|---|---|---|
| **Rule owner** | `.g8son` — signed, versioned gate definitions | Writes and approves the gates and required coverage. The rule owner does not operate the independent checking process. |
| **Context provider** | `.gst` — structured state, request and evidence | Supplies the context and evidence, never the rule owner's gates. |
| **Operator** | MG8 runtime; resolved `.ork` under the approved profile | Runs the gates in the prescribed sequence and writes the `.qson` record. Does not rewrite the rules or approve the final action. |
| **Container distributor** | `.mg8` — portable execution unit | Binds and exchanges the authorized gate, context, orchestration and trace resources. |
| **Decision authority** | Final approval or release | Retains authority over the consequential action. Admission by MG8 does not itself authorize release. |
| **Independent reviewer** | Authorized container and replay material | Re-runs the checks and verifies the runtime-generated QSON against the bound policy and context, rather than relying on an application self-attestation. |

The rule owner and operator occupy distinct seats when independent operation is claimed. Independence does not require third-party hosting; it requires separation of control and the ability of an authorized reviewer to re-run the declared checks. The runtime runs the gates and **writes** QSON; QSON is the audit record, not the executable gate program.

Case dispositions under the proposed profile are **ADMITTED**, **HELD**, or **NEEDS_MORE** (with the specific evidence gap). The base G8SON gate results remain PASS, FAIL and INTERMEDIATE.

[Policy authority and independent replay profile v0.1](https://github.com/nhartman000/mg8/blob/main/spec/policy_authority_replay_v0.1.md) · [Compatibility and named profiles](https://github.com/nhartman000/mg8/blob/main/docs/COMPATIBILITY.md) · [Format authorities](https://github.com/nhartman000/mg8/blob/main/docs/REPOSITORY_AUTHORITY.md)

An executable MG8 enforcement runtime implementation exists and is available for technical evaluation on request. The profile's cross-implementation conformance suite is a specified development target; current runtime and schema tests cover their declared implementation profiles, not universal certification.

> **Scope:** A valid G8SON file is not a certification that the rules are correct, complete, lawful or effective.

A `.g8son` file defines **1–3 gates maximum**. Gates evaluate structured state and contextual constraints supplied by `.gst`, determine whether a transform or continuation is admissible, and return a bounded status that orchestration can act upon.

## Role in MG8

```text
.gst structured state/context
        ↓
.g8son conditional gate/operator
        ↓
PASS / FAIL / INTERMEDIATE
        ↓
.ork sequencing / branch decision
        ↓
.qson execution trace
```

G8SON is not the state store, orchestration file, or audit ledger:

- `.gst` carries structured state and constraints.
- `.g8son` defines bounded conditional gates/operators.
- `.ork` determines execution order, branches, retries, and flow.
- `.qson` records realized execution events.
- `.mg8` binds these artifacts into a bounded execution unit.

## Identity model

G8SON distinguishes three identities:

```text
file_id != gate_id != trace_id
```

- `file_id` identifies the `.g8son` document.
- `gate_id` identifies a gate definition inside the file.
- `trace_id` identifies one attempted execution of one gate.

Repeated execution of the same gate therefore produces distinct trace events.

## Gate count

A canonical `.g8son` file contains **one to three gates**. This keeps each file bounded and locally auditable rather than turning one file into an unbounded reasoning graph.

## Gate results

The canonical result space is:

- `PASS` — the gate's required conditions are satisfied.
- `FAIL` — the gate's required conditions are not satisfied.
- `INTERMEDIATE` — the gate cannot resolve to PASS/FAIL without additional state, a bounded local reasoning step, an override, human input, or another declared continuation.

`INTERMEDIATE` is not implicit permission to continue. The `.ork` flow or gate policy must explicitly define what happens next.

## Gate content

A gate may include:

- ordered requirements or conditions,
- references into `.gst` state,
- deterministic logic operators,
- precedent/context references,
- bounded dialogue or reasoning injection,
- explicit overrides,
- branch destinations,
- human-decision requirements,
- local metadata needed for traceability.

These richer fields are optional and profile-dependent; they do not change the one-to-three-gate file bound.

## Minimal example

```json
{
  "g8son_version": "1.0",
  "file_id": "example.eligibility.001",
  "gates": [
    {
      "gate_id": "object_confidence",
      "order": 1,
      "type": "AND",
      "conditions": [
        "object_detected",
        "confidence > 0.9"
      ],
      "outcomes": {
        "PASS": "continue",
        "FAIL": "stop",
        "INTERMEDIATE": "review"
      }
    }
  ]
}
```

The example is intentionally generic. Domain behavior belongs in authored gate/state files rather than in the G8SON standard itself.

## Audit relationship

Every attempted gate execution should produce a `.qson` event with its own `trace_id`, linked back to the relevant `file_id`, `gate_id`, input-state reference, result, and execution context.

## Repository structure

- [`spec/g8son_v1.md`](spec/g8son_v1.md) — canonical G8SON v1 specification
- [`schema/g8son.schema.json`](schema/g8son.schema.json) — bounded file-schema contract
- [`examples/basic.g8son`](examples/basic.g8son) — minimal one-gate example
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — G8SON execution and identity architecture
- [`docs/PROVENANCE.md`](docs/PROVENANCE.md) — provenance and scope notes

## Status

This repository defines the generic G8SON standard. Domain-specific policy, legal logic, defense logic, compliance logic, model prompts, or application-specific reasoning should be authored in separate `.g8son`/`.gst` content rather than hard-coded into the file-format standard.

## License

Copyright (c) 2026 American Milestone Inc.

The American Milestone-authored G8SON specification, schema, examples and other materials in this repository are licensed under the [Apache License, Version 2.0](LICENSE) (SPDX: Apache-2.0). This permits adoption, independent implementation and commercial use under the license's terms.

The format is licensed separately from the rule owner's actual gate content. Publishing the format does not require an institution to disclose or license its proprietary policies, customer evidence, or separately distributed runtime implementations. This repository's license does not relicense other repositories or separately licensed software. Third-party materials remain subject to their respective licenses; existing rights from earlier licenses remain intact. See [NOTICE](NOTICE) for attribution and scope.
