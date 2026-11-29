# spec-jq desk round entry

[![make.fun round](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/c/desk-spec-jq-20261127)
[![Rank](https://make.fun/badge/desk-spec-jq-20261127/BangDills/makefun-desk-jq-20261129/rank.svg)](https://make.fun/c/desk-spec-jq-20261127)
[![Reward](https://make.fun/badge/desk-spec-jq-20261127/BangDills/makefun-desk-jq-20261129/reward.svg)](https://make.fun/c/desk-spec-jq-20261127)

This repository is the entry artifact for the make.fun jq in JavaScript desk round, `desk-spec-jq-20261127`, opening 28 November 2026. Its `DESK.json` names the `spec-jq` campaign. The entry contains no implementation: the campaign desk checks leaf findings separately.

## Findings sent

None. At the inspected campaign head, every posted wave-1 leaf already had a credit. Waves 2, 3 and 4 were not posted. No eligible uncredited leaf or group was available, so no duplicate or out-of-scope finding was submitted and no credit was earned by this run.

Campaign: https://make.fun/desk/spec-jq

Open unit: `01a213e6-23d0-744a-ab57-39b40f95fa90`

Inspected head: `aa704fc48a1dffcc1de0899acb6d25a0f2620d2e`

The campaign checkout was left unchanged. The house runner exercised all 444 public examples and its canonical records were compared with the repository's expected outputs: 57 matched and 387 differed. Among the 56 examples requiring only landed leaves, 55 matched; `L15-try.ex26` differed on the unchanged head. The existing JavaScript tests both passed. These are baseline checks, not validation of a new finding. A native `jq` executable was not available for differential testing.

## Entry handoff

The entry consists only of `DESK.json`, this README, and the starter's MIT `LICENSE`. Preparing and pushing this repository does not submit it to the competition. Competition submission and any required wallet signature remain with the orchestrator.
