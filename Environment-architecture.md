# Environment architecture

Two environments serve different purposes. The native environment supports the current first-baseline research path. The dependency-free `basic-duel-v1` kernel is a small regression reference. Passing kernel tests does not establish native or full Standard conformance.

## Native research environment

`agents/first-baseline.mjs` opens the frozen ordinary and selection model services. A fresh `service.newGame()` creates each seat's history. `environment/native-game.mjs` delegates rules and execution to the existing native runner, gives each agent its own projected observation, and records accepted choices with explicit model or helper attribution.

| Boundary | Owner |
|---|---|
| Authoritative state, rules, chance and action acceptance | Native worker and `model6-training-episode.mjs`. |
| Actor-visible state, semantic IDs and unknown masks | `model6-policy-view.mjs` and `policy-view.mjs`. |
| Encoding and per-seat history | Pinned feature contract and `AgentBundle`. |
| Checkpoint identities and model processes | `openFirstBaseline`. |
| Experiment scenario, opponents, seeds and budgets | The experiment caller. |
| Official-client navigation and input | The separate client driver. |

Observe every visible revision, including out of turn. Record an action in agent history only after native acceptance. `propose` returns attributed decisions or a helper route; unsupported model decisions must not acquire invented probabilities.

The privileged `onFrame` callback and returned replay journal can expose both seats. Keep them outside policies and training features. Preserve the [policy/client contract](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/policy-client-contract.md).

The frozen wrapper retains historical module names and private prerequisites to preserve checkpoint compatibility. It also performs a second projection for agent lifecycle checks. These are preservation tradeoffs, not performance claims. Use the [versioned foundation guide](https://github.com/haidmoham/tcg-agent/blob/environment-v1.0.0/docs/first-baseline-foundation.md) for the exact API, preparation and verification commands. Never edit a prepared runtime in place.

## Regression kernel

From the source repository root:

```js
import { Environment } from './src/environment.mjs';
import { greedyPolicy } from './src/policies.mjs';

const environment = new Environment({ seed: 42, record: false });
while (!environment.terminated) {
  environment.step(greedyPolicy(environment.observe(environment.currentPlayer)));
}
console.log(environment.outcome);
```

The profile admits Machop `base1-52`, Rattata `base1-61` and basic Fighting Energy `base1-97`. It supports complete setup, turn decisions, knockouts, prizes and terminal outcomes for that restricted profile. Unknown mechanics fail admission. It is a custom research format.

Observations are detached and player-relative. Actions carry the current revision and must exactly match an offered choice. Equivalent copies share an action, while different targets remain distinct. `stepBatch` interleaves independent games synchronously; it is neither a worker pool nor an atomic transaction.

`replayRecord()` contains privileged decks and the seed. `replay(record)` replays from the start and checks actions, events and outcome against its declared version. `record: false` changes logging, not gameplay. Per-game RNG avoids shared random state.

Reviewed against source `b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d`. The [earlier architecture decision](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/docs/architecture.md) remains historical context for choosing the initial small kernel; it is not a direction to replace the current native environment.
