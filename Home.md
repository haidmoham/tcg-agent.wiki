# tcg-agent documentation

This wiki is the canonical home for maintained project explanations and user guides. Versioned reproduction instructions, experiment results, configurations and preservation evidence stay in the [source repository](https://github.com/haidmoham/tcg-agent).

The active reference is **first-baseline** in the frozen `tcg-agent-native/1.0.0` environment. The project runs restricted-profile simulation and learning experiments. Full current Standard support and competitive strength remain unverified.

| Read this | To understand or do this |
|---|---|
| [Environment architecture](https://github.com/haidmoham/tcg-agent/wiki/Environment-architecture) | Distinguish the native research environment from the small regression kernel. |
| [Information boundaries and evaluation](https://github.com/haidmoham/tcg-agent/wiki/Information-boundaries-and-evaluation) | Keep policies information-safe and interpret controlled comparisons. |
| [Training data and baselines](https://github.com/haidmoham/tcg-agent/wiki/Training-data-and-baselines) | Separate priors, trajectories, frozen references and historical results. |
| [Standard support and remaining work](https://github.com/haidmoham/tcg-agent/wiki/Standard-support-and-remaining-work) | Identify the evidence needed before claiming broader rules support. |
| [Run the local human table](https://github.com/haidmoham/tcg-agent/wiki/Run-the-local-human-table) | Launch and stop the first-baseline demonstration table. |
| [Play a saved checkpoint](https://github.com/haidmoham/tcg-agent/wiki/Play-a-saved-checkpoint) | Use the earlier generic checkpoint table with an existing private config. |

For the exact released runtime, use the [first-baseline reproduction guide](https://github.com/haidmoham/tcg-agent/blob/environment-v1.0.0/docs/first-baseline-foundation.md), [source lock](https://github.com/haidmoham/tcg-agent/blob/environment-v1.0.0/environment/first-baseline-v1.lock.json) and [preservation evidence](https://github.com/haidmoham/tcg-agent/blob/environment-v1.0.0/docs/first-baseline-preservation.json). A wiki edit does not change a frozen experiment contract.

Update the relevant wiki page when maintained behavior changes. Keep repository entry points concise. Preserve experiment evidence under its original source version, and identify the source version reviewed by each explanation. Only sanitized public project documentation belongs here. Private inputs, model weights, extracted assets, raw journals and credentials remain external.

Original project documentation is [MIT-licensed](https://github.com/haidmoham/tcg-agent/blob/b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d/LICENSE). That license grants no rights to third-party card artwork, extracted programs or datasets.
