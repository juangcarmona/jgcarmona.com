---
title: 'When Correct Proofs Are Not Enough: Product Definition as Code Meets Proof-Driven Development'
description: 'An AI-driven investigation into PDaC and proof-driven development: valid proofs, changing product intent, failed comparisons, and the decision to keep PDaC v0.3.0 unchanged.'
pubDate: '2026-11-29'
tags: ['pdac', 'proof-driven-development', 'formal-verification', 'ai-sdlc', 'productshape']
heroImage: './images/proof-driven-development-hero.png'
lang: 'en'
---

*I investigated whether PDaC needed formal semantics. The most useful result was a working integration and a feature I decided not to build.*

**Author’s note:** I directed this investigation using AI agents for research, experimental implementation, review and article drafting. Formal tools performed the mathematical checks against the supplied models and contracts. Agent reviews were not independent human expert validation. The linked repository preserves the evidence, failures and limitations.

By Juan G. Carmona

Dafny reported two verified methods and zero errors. The program could still change a booking's owner from `7` to `8`.

I had deliberately removed the ownership postconditions, then changed the implementation to increment the owner identifier. The remaining contracts verified. Checking the executable against the intended behaviour found ownership mismatches in all 922 public runtime calls.

The verifier had done exactly what I asked. Ownership was no longer among its obligations.

I reached that experiment while investigating a possible next version of Product Definition as Code. It helped persuade me to keep the existing one.

## A promising reason to add something

A LinkedIn publication sent me to Microsoft's work on Proof-Driven Development, then to Alex Lavaee and Matthai Philipose's [PDD Kit walkthrough](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/). Their example uses Verus to check login logic in a Rust application. People review intent; formal tools check specified properties; tests cover selected behaviour outside the proof boundary. [PDD Kit](https://githubnext.com/projects/pdd-kit/) is a research collaboration between GitHub Next and Microsoft Research.

I recognised a complementary concern. [Product Definition as Code](https://pdac.dev/) keeps agreed product knowledge in versioned Markdown, with stable identities, explicit relationships and governed Product Changes. ProductShape checks its structure and citation freshness. It cannot establish the mathematical meaning of arbitrary prose.

Could that product knowledge help agents build and maintain better formal specifications? Would PDaC need formal semantics of its own?

The [research initiative](https://github.com/product-definition-as-code/spec/issues/121) explored those questions without committing to a v0.4.0 feature. Existing contracts, external integrations, an optional formal profile and native semantics all remained possible outcomes. So did no specification change.

This was not an attempt to replicate PDD Kit. Microsoft was already investigating the difficult part: [Intent Formalization](https://arxiv.org/abs/2603.17150) treats specification validation as a central challenge; [SPOTs](https://risemsr.github.io/blog/2026-04-16-spotting-specs/) uses small verified clients to probe specification gaps; [DeepTest](https://risemsr.github.io/blog/2026-05-04-deeptest/) explores AI-assisted specification inference and systematic testing. I wanted to understand where PDaC could contribute.

I started with established formal methods rather than designing another language. The executable work used Z3, cvc5, Alloy, Dafny and ProductShape. Booking supplied a small domain with enough interacting decisions to cause trouble: capacity, ownership, confirmation, cancellation and expiry.

## The experiment that challenged the premise

Before attributing anything to PDaC, I needed a comparison with equivalent formal tooling without it. We prepared four agentic workflows: ordinary requirements, PDaC alone, formal tools alone, and PDaC with formal tools.

The first attempt failed on tool transport and nested sandbox incompatibilities. After qualifying a compatible isolated executor, we ran the renewed trial. Then the fixture exposed another problem: some agents legitimately refused to invent Product Change approval where our synthetic authority was ambiguous. Governance friction became part of the result.

The [comparison failed its predefined benefit threshold](https://github.com/product-definition-as-code/spec/blob/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/reports/12c-renewed-comparison.md). Completed cases reached the benchmark's finite-case ceiling; blocked trajectories remained unknown. Approval confounding, dependent observations and missing matched human-effort measurements prevented a general superiority or inferiority conclusion.

I could not claim a PDaC benefit. I also could not infer that formal verification added nothing because ordinary agents passed the same finite cases. Our benchmark had insufficient discriminatory capacity.

We preserved both attempts and narrowed the work. Instead of another large cohort, I wanted executable examples that would expose specific failures.

## A proof can answer the wrong question

In the booking model, confirmation consumes capacity. The arithmetic includes:

```text
Invariant: capacity > 0, footprint > 0, 0 <= used <= capacity
Guard:     used + footprint <= capacity
Effect:    nextUsed = used + footprint
```

With the model's other guards held fixed, Z3 and cvc5 found no counterexample to capacity preservation. Removing the capacity guard produced one: `capacity = 1`, `used = 1`, `nextUsed = 2`.

That is a satisfiable failure query: there exists a permitted execution that breaks the invariant. An unsatisfiable failure query establishes preservation under the encoded assumptions. But I could also obtain `unsat` by making the transition guard `false`. A separate reachability query then showed that confirmation could never happen. The preservation result was vacuous.

Structured Behaviours supplied concrete examples of what should happen. Domain Lifecycles supplied states and transitions. Neither relieved me of interpreting guards, effects and assumptions. Our successful booking example still passed after a guard was removed: it never exercised full capacity. The symbolic counterexample did. The [models and raw results](https://github.com/product-definition-as-code/spec/tree/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/experiments/12-mechanisms/results) retain these probes.

The implementation bridge took the next step: handwritten Dafny contracts, verified methods, compilation to Python and execution through the generated code. Among the actual postconditions were:

```dafny
ensures accepted == Enabled(capacity, used, state, days, footprint, lead, op)
ensures Inv(capacity, nextUsed, nextState, footprint)
ensures nextOwner == owner
```

Removing the last obligation from the method and wrapper allowed the ownership mutation in the opening example. A weaker contract admitted an unwanted implementation. Verification had no remaining reason to reject it.

For the intended implementations, the baseline and reduced-lead wrappers each matched 922 public runtime calls; the two-slot wrapper matched 886. A conventional formal-tooling control used identical final source and inputs and matched all 886 too. Equivalent conventional tooling provided the same demonstrated mathematical verification capabilities.

The architectural prototypes reconstructed identical SMT by construction. That checked their consistency, not the equivalence of every possible architecture. More importantly, a wrong but well-formed association between a formula and its source artefact survived the tested mechanisms. Moving a formula closer to product knowledge did not establish that it represented that knowledge faithfully.

## A proof can also outlive its purpose

The original wrapper permitted confirmation within 60 days. We then applied a Product Change reducing that limit to 30.

At day 31, the old executable still accepted the booking. Its proof remained valid for the old contract. Against current intent, it was wrong: the historical wrapper produced 18 mismatches. We kept it and verified a new wrapper.

![A Product Change reduces the booking limit from 60 to 30 days. The old wrapper and proof remain valid for their historical contract, but accepting day 31 conflicts with current intent.](./images/proof-validity-and-product-change.svg)

*The research fixture separates historical proof validity from current applicability; it adds no normative PDaC mechanism.*

A subsequent change made bookings consume two slots. The old wrapper produced 103 mismatches on valid inputs. Even that count needed scrutiny: the first checker reported 104 because it continued after a bad output left the current precondition. We corrected it and preserved the original. A mixed-revision reproduction also remains qualified in the [assurance record](https://github.com/product-definition-as-code/spec/blob/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/review/implementation-bridge-findings.md).

These examples separated checks I might otherwise have bundled into “verified”:

- **Structural impact** identifies the neighbourhood requiring review under PDaC's Product Change contract.
- **Citation freshness** checks recorded source bytes.
- **Formal dependencies** declare which definitions and assumptions an obligation uses.
- **Mathematical validity** concerns what follows from the model.
- **Applicability** asks whether that result supports current intent and implementation.

An editorial edit can stale a citation without falsifying a proposition. A changed domain assumption can alter a contract's meaning while a direct citation to an unchanged Use Case remains current.

ProductShape checked and applied the research changes using explicitly scoped synthetic approval receipts. Real products still need human approval. PDaC recorded the decisions; it did not decide whether an old proof could be reused.

## What I kept

The [executable reference](https://github.com/product-definition-as-code/spec/tree/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/experiments/13-implementation-bridge) connects product intent, formal properties, implementation contracts, compiled code, evidence and subsequent changes. The [public integration guide](https://pdac.dev/formal-verification/) provides pinned setup and reproduction commands. After that setup, retained output can be audited with:

```sh
python3 docs/research/v0.4.0/experiments/13-implementation-bridge/audit.py /path/to/run
```

Once the interpretation is supplied, the validation, verification, compilation, execution and evidence checks run without an LLM. Semantic judgement remains necessary to approve that interpretation and its assumptions.

The boundary matters. We verified a bounded atomic component under explicit preconditions, including an already authorised caller. We did not verify persistence, concurrency, identity services or a production application. Runtime checks do not prove the compiler correct. Fresh agent reviews were useful, but shared provider and infrastructure trust; they were not independent human expert validation. Complete intent fidelity remains unestablished.

The useful working principle was:

> Formalize with AI. Verify without AI. Govern the evolution with PDaC.

The [accepted final recommendation](https://github.com/product-definition-as-code/spec/blob/049df50ecd35052e9e4027a8ebd291ece3fe8b05/docs/research/v0.4.0/reports/16-final-synthesis.md) retained PDaC v0.3.0 unchanged. Native formal semantics demonstrated insufficient additional value to justify an extension, formal profile or v0.4.0 release. Deferred scalability research and the omitted larger study supply no positive evidence. Future work might reach a different conclusion.

I began by asking what PDaC should gain. I finished with an integration engineers can inspect and reproduce, and no demonstrated need to enlarge the specification. Keeping the useful workflow while leaving the language alone was the simpler engineering decision.
