# What Is Public and What Is Private

This repository is the **public** release of the Cooren Signal Protocol.
McLeod Interactive Group LLC is giving CSP to the world. A small, clearly
bounded set of components is **not** in this repository and remains MIG
property. This document draws that line so contributors never have to
guess, and so nothing private is ever accepted into the public tree.

## Public — everything in this repository

Released under Apache-2.0, free to use, fork, embed, and extend:

- **The protocol.** Wire format, framing, the CBOR encoding and canonical
  JSON audit expansion, the `op` vocabulary, the pulse and endpoint
  discovery loop, the two-gate admission model, deaf-by-default behavior,
  and the chain-of-custody mechanism. All of this is already described in
  the public CSP Specification v0.1.
- **The reference implementation.** `protocol.py`, `engine.py`
  (the appliance), `participant.py`, `tcp_transport.py`, `verify.py`,
  `keyvault.py` (reference genesis and derivation).
- **The intent-alignment *interface*.** `intent.py` — the `IntentAligner`
  protocol every deployment implements, plus a reference stub
  (`DigestMatchAligner`) that does exact digest matching. The interface is
  public so anyone can run CSP end to end; the stub is honest about being
  a floor, not the real thing.
- **Docs, tests, packaging.** Conformance mapping, key manifest,
  operations manual, acceptance suite, installer, systemd unit.

## Private — never in this repository

Held close by McLeod Interactive Group:

- **The Cooren AF gate logic.** The agentic-firewall decision logic and
  its core IP. CSP has its own two-gate admission (authentication +
  schema); that is public. The Cooren AF's gate logic is a different,
  private thing and does not appear here.
- **The intent-alignment scorer.** The production engine that scores how
  closely a successor's answers match the founding intent, and that
  distinguishes an honest paraphrase from authority capture (§5.5). This
  repository ships only the interface and a stub. A real deployment
  registers a private scorer via `intent.set_aligner()`; that scorer lives
  in a separate, private module and is never committed here.
- **The founding question set and canonical answers.** MIG's actual ten
  worded questions and their bound answers. This repository uses generic
  category labels ("Founding Intent", "Authority Scope", …) as reference
  placeholders only.
- **Key material.** K0, the vault operational secret, and every derived
  private key. These stay secret by architecture — you can publish the
  entire keyvault source and K0 is still yours, because secrecy lives in
  the key material, not the algorithm. `keys/` is git-ignored.

## The seam

The whole private surface reaches the public protocol through exactly one
interface: `cooren_signal_protocol.intent.IntentAligner`. A deployment
does:

    from cooren_signal_protocol import intent
    from mig_private.aligner import MIGSemanticAligner   # NOT in this repo
    intent.set_aligner(MIGSemanticAligner(...))

Absent a registered aligner, CSP runs on the reference stub and logs that
it is in reference mode. This means the public protocol is fully runnable
and testable by anyone, while the component MIG guards never has to be
disclosed to make CSP work.

## For contributors

A pull request must not add: real founding questions or answers, any
semantic-scoring or capture-detection logic, Cooren AF gate logic, or key
material. Contributions to the protocol, transports, adapters, docs, and
tests are welcome. If a change would require the private scorer to
function, it belongs behind the `IntentAligner` interface, not in the PR.
