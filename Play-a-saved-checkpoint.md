# Play a saved checkpoint

The generic checkpoint table lets a human play the pinned native two-deck profile against a saved ordinary-action scorer. It is separate from the later [first-baseline human table](https://github.com/haidmoham/tcg-agent/wiki/Run-the-local-human-table). Earlier Model 1/Model 2 receipts remain historical pipeline and evaluation evidence, not competitive-strength claims.

Use Node 22+ and the existing Python/PyTorch runtime. Prepare a private config under ignored `runs/` with `native`, `indigoRoot`, `cardArtRoot` and `models`. Each model entry identifies its name/version, training receipt and model executable/checkpoint/device/seed. Supply the complete pinned native configuration and locally available presentation assets. The model loader requires the checkpoint inside this checkout's `runs/` directory. Match its receipt and digest before admission.

The exact config schema, historical checkpoint identities and reproduction checks remain in the [versioned checkpoint guide](https://github.com/haidmoham/tcg-agent/blob/main/docs/checkpoint-play.md). Do not replace private files with copied public placeholders.

```powershell
node scripts/play-checkpoint.mjs runs/play-local.json 3852
```

Open the printed `http://127.0.0.1:3852/` URL on the same computer. The server binds to loopback, checks the Host and rejects foreign-origin mutations. Stop it with Ctrl+C. Closing a tab leaves the server game running; reopening resumes the current game. Starting a new game closes the previous worker and model processes.

The human chooses setup, actions, targets and prompts. The checkpoint chooses the opponent's ordinary actions, and the frozen helper resolves opponent setup/prompts. **Use helper for my next choice** explicitly attributes one assisted human choice. Native validation checks previews and submitted selections, including ordered, grouped and damage-allocation choices.

Inference uses CPU. Catalogs load at server startup, so changing a config does not update an existing game. To preserve another running session, use a different unused loopback port and its matching config.

The browser receives only the human policy view, visible names, whitelisted outcome and checkpoint metadata. It receives no raw authority, hidden cards, both-seat frames, seeds or private checkpoint paths. Commands use game/revision/request identity and one queue. An uncertain native transport result stops the game; do not retry it as a mutation.

Use the retained [verification commands and receipt](https://github.com/haidmoham/tcg-agent/blob/main/docs/checkpoint-play.md) to test a newly prepared private copy. Such a verifier plays a bounded game; running it requires the applicable execution authorization. Missing private prerequisites are not evidence of a broken public kernel.

Reviewed against source `b9dc8f7fb2895ef36b34f5a643bca9d70b35fb5d`. Artwork, native inputs and weights stay local. Full Standard support, exhaustive mechanics conformance, competitive strength and phone usability remain unverified.
