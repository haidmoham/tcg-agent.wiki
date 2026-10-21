# Training data and baselines

Simulation produces the current training experience. Tournament frequency can inform opponent and deck priors; it does not label the best action in a position. Policy training needs reconstructed actor information, legal alternatives and authorized trajectories. Public replay snapshots are not automatically a legal-action dataset.

## Upstream reference system

Use [Michal1337/pkmn-kaggle](https://github.com/Michal1337/pkmn-kaggle) and the supplied [Kaggle environments](https://github.com/Kaggle/kaggle-environments) as upstream references across the learning and execution system until evidence justifies divergence. Start from the working pipeline and interfaces, including observation tracking, encoding and transport, legal-selection semantics, simulation collection, training, opponent populations and evaluation gates. Reuse suitable authorized components before building parallel machinery; record the inspected version, inherited invariants and reasons for departures. The objective remains measured playing strength, with useful specialists retained alongside stable references.

Inspect actual implementation and distinguish author-reported results from reproduced evidence. Check access, dependencies and licensing for the component being reused; availability of a wrapper does not establish availability of its engine binaries or trained weights. Match our actor-visible information, card/rule contracts and complete legal domains. Preserve sequential selection, selected-set context and explicit stopping/submission semantics where they apply rather than assuming unordered single-action scoring is equivalent. A reference method earns adoption through compatibility and measured value, not an architecture mandate.

Training and evaluation should share the qualified policy/observation path. Preserve frozen comparison instruments, independent seed blocks and fresh confirmation before champion promotion. Profile our actual encoding, serialization/RPC, inference and native transitions before choosing a throughput change. An encoding-stage microbenchmark is not a whole-run speedup; qualify behavior and report end-to-end cost separately. Adopt improvements under explicit source/config identities at clean experiment boundaries, preserving earlier runtimes and receipts.

## Frozen references and completed work

The active reference is first-baseline, the unchanged former Model6 update23 ordinary actor plus its pinned selector. [The released foundation guide](https://github.com/haidmoham/tcg-agent/blob/environment-v1.0.0/docs/first-baseline-foundation.md) identifies its weights, catalog, runtime and preservation contract by hash.

Supervised imitation and outcome PPO have been implemented and run. The [human-bootstrap record](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/supervised-bootstrap.md) and [outcome-pilot result](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/model7-outcome-pilot-result.json) retain completed experiments. The latter records 24 training games, four batch updates and a 22–42 confirmation result with no promotion. These historical results do not justify replacing first-baseline. Current research results belong in the research owner's versioned ledger and receipts, not a second changing wiki scorecard.

Evaluate hypotheses by information gained per compute cost. Freeze old policies as explicit opponents when useful. Change one major experimental variable at a time, preserve negatives and interrupted attempts, and distinguish a pipeline check from playing-strength evidence. No method is preferred independently of measured strength.

## Model7 search and outcome training

The [versioned Model7 recipe and execution guide](https://github.com/haidmoham/tcg-agent/tree/main/repro/model7-overnight-001) use policy/value-guided native search, current-policy self-play and policy cross-entropy on search visits plus value error on natural game outcomes. The preserved first-baseline supplies the initial actor/critic tensors; a new optimizer serves the changed objective. Frozen baseline and teacher opponents provide a declared training mixture. Version 5 adds an actor-visible history ledger for covered deck-order and revealed-card constraints. Incomplete or contradictory ledger coverage uses an attributed policy fallback without inventing search targets. Belief reconstruction remains approximate; this AlphaZero-inspired adaptation provides no equilibrium guarantee.

Only accepted nonforced search decisions receive visit targets. Helpers, unsupported roots, forced empty answers and execution failures supply no invented search labels. Native-validated forced responses advance the hypothetical game without synthetic policy or value outputs. Whole-batch exclusion can change the admitted training distribution; retain all available failed and interrupted evidence and report its frequency.

The [current protocol](https://github.com/haidmoham/tcg-agent/blob/main/repro/model7-overnight-001/protocol-v5.json) preserves one training lineage and its original six-hour deadline through engineering repairs and a qualified source adoption at a clean batch boundary. Source guards, metadata-only reseal proofs, independent game/search seeds, immutable checkpoint announcements and separate collection/update timings support reproduction. Each learning announcement retains its own complete player identity; source adoption alone is not a learning update. The repository also includes the native search build recipe. A separate fresh 512-pair gameplay comparison measures whole-player strength; training loss and small engineering checks do not establish improvement.

## Data boundaries

Keep tournament, participant, deck version, match, card and decision identities separate. Preserve match versus game, byes, ties, drops and rematches. Split by event, date, deck and player where appropriate; keep games from one match together. Separate observed decks from inferred archetypes and preserve unknowns.

A reproducible metagame export needs its event window, canonical event IDs, distinct participation denominator, unknown-deck count, exclusions, archetype mapping and snapshot time. Retain original shares before renormalizing admitted subsets. Equal-weight deck fixtures are designed controls, not observed metagame frequencies.

Human choices, model choices, helper choices and driver failures need separate attribution. Accepted complete human labels may support imitation; they are not on-policy PPO samples when behavior log-probability is unknown. Retain privacy masks and complete prompt semantics. Inspect a failure replay before changing policy behavior.

## Source research

The [versioned source survey](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/training-data-and-baselines.md) preserves inspected tournament APIs, catalogs, replay samples and research implementations with their original citations and license limitations. Its observed service limits, availability and dated metagame gaps describe that inspection, not a live service guarantee. Verify present access and licensing before new ingestion. Do not bypass access denials or publish private assets.

Baseline and data-boundary history reviewed against source `b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d`. The upstream-reference direction was updated on 2026-10-21 at the user's request. Historical statements that no training or learned policy existed applied to the initial milestone and are superseded by the published experiment records above.
