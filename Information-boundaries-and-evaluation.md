# Information boundaries and evaluation

A rules-transition oracle can use authoritative hidden state to resolve a game. A playing policy chooses from its player's information history. A privileged critic or diagnostic is a separate, explicitly labeled experimental component. These roles must not share hidden features by accident.

Policies must not receive the true opposing hand, deck order, unrevealed prizes, game seed, raw authoritative frame or privileged replay. A sampled possible world derived from an authorized public prior is different from reading the true hidden world. Simulated opponents also need their own information boundaries. Test that changing a hidden allocation leaves an actor's inputs and decision distribution unchanged when that actor's information is unchanged.

The native path projects each seat separately. The small kernel's `src/policy-boundary.mjs` constructs frozen `policy-input-v1` values and admits only `basic-duel-v1`. Neither boundary is a sandbox for hostile plugins. Source-level observation and action audits remain necessary.

## Freeze the comparison

Declare the environment and agent hashes, exact decks, opponent mixture, seat pairing, seeds, budgets and error treatment before inspecting results. Keep development material separate from untouched confirmation seeds. Reusing inspected results for tuning consumes their held-out status.

Report actual outcomes and paired-seed uncertainty alongside failures, truncations, rejected commands, helper routes and decision coverage. An error or operational cap is not an invented strategic loss. A high imitation-agreement score, completed training run or favorable point estimate alone does not establish improved playing strength. Preserve the champion until comparison evidence supports promotion.

The kernel regression suite runs with:

```sh
node scripts/evaluate-suite.mjs experiments/offline-suite-v2.json
```

Its Basic-only fixtures and heuristic opponents test that declared contract. They do not measure native Standard strength or calibrate a TCG Live rating. The native foundation supports separate experiments with their own versioned contracts. Use [published experiment receipts](https://github.com/haidmoham/tcg-agent/tree/main/repro) for exact reproduction, rather than assuming different runtimes, prompt routes or opponent bytes are comparable.

## External play and prior art

Offline league ratings depend on their own anchor and pool. Record any observed client rating with its actual metric and season. Simulation work does not authorize official-client or ranked play; follow current task authorization and the [client contract](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/policy-client-contract.md).

Information-set search research motivates possible designs, not a certified optimal policy. The [versioned research discussion](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/oracle-and-evaluation.md) retains the inspected ISMCTS, RIS-MCTS and PTCG-Bench sources, original regression results and their limits. Treat its milestone-specific claims as history.

Reviewed against source `b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d`. Training has occurred since the earliest regression milestone; use [Training data and baselines](https://github.com/haidmoham/tcg-agent/wiki/Training-data-and-baselines) and the versioned evidence for its outcome.
