# Run the local human table

This table lets a human play the retained Hammerpult scenario against first-baseline. It uses an existing private native runtime, frozen weights and local presentation assets. They are not distributed by the public repository. Starting this table does not train or promote a model and does not interact with the official client.

## Prepare and launch

Use the existing Node 22+ and Python/PyTorch runtimes. Follow the [versioned preparation and evidence](https://github.com/haidmoham/tcg-agent/blob/main/docs/human-local-play.md) for required files, exact checkpoint/deck hashes and the preparation command. Preparation copies into a fresh private directory and refuses overwrite. Do not use a running trainer's changing files as the frozen opponent.

From the repository root with a prepared private config:

```powershell
node scripts/play-human.mjs runs/human-local/config.json 3860
```

Open the printed `http://127.0.0.1:3860/` URL on the same computer. The server binds only to loopback, checks the Host and rejects foreign-origin commands. It is not a public deployment or phone-accessible service.

Choose **Start game**. Select setup and prompt options, then **Submit selection**. **Check selection** previews a choice through the native validator. Ordinary actions appear as legal-action buttons. **Inspect** shows actor-visible card faces, attachments and status without changing the game.

The ordinary actor, frozen selector and helper routes have separate attribution. first-baseline does not imply that every setup or prompt choice is learned. Missing local artwork falls back to visible card names and printing IDs.

## Stop and retain records

Use **Stop game** to retain an interruption, or Ctrl+C to stop a foreground server. Closing the browser tab leaves the current server game running. Reopening reconnects to it. A new game preserves an unfinished predecessor as interrupted. Games do not resume across server restarts; the next startup marks unfinished journals interrupted and retains torn final appends with uncertainty. Only one server may own a records directory.

Private records preserve human, model and helper attribution, exact offered choices and native acceptance. Unknown behavior log-probability prevents treating human records as PPO samples. The [versioned journal contract and executed checks](https://github.com/haidmoham/tcg-agent/blob/main/docs/human-local-play.md) remain in source. No raw journals, screenshots, model weights, extracted assets or private configs belong in the wiki or source repository.

Reviewed against source `b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d`. Full Standard conformance and competitive strength remain unverified. Synthetic smoke checks produce no human demonstrations.
