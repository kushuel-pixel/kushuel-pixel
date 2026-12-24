# Research notes in English

[Profile](https://github.com/kushuel-pixel) · [日本語の活動紹介](https://github.com/kushuel-pixel/ai-development-notes-public) · [Interactive apple simulator](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab-en#case-gust)

I work with AI in Japanese. I set the goal, choose the scope of the experiment, and decide what to keep. AI helps with research, implementation, testing, proof attempts, translation and writing. These notes cover selected public examples. I also explore programming languages, compilers, connecting AI to existing software, and economic simulation.

## Anti-Newton

**What happens when you take away the power cord?** In the first model, the thrusters produce enough force to lift the apple alone. The battery and the rig weigh over seven times as much as the apple.

[Run the windy trial](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab-en#case-gust) and press **Fly**. Increase **Thrust per watt** from 2.4× to 2.5× and try again. The multiplier is relative to measurements on a small thruster. The model also assumes an improved battery and a lighter rig. A successful hover here is a simulation result. Real flight remains untested.

[Follow the experiments](https://anti-newton-lab.cream-giant-3354.chatgpt.site/en) · [Measurements, assumptions and sources](https://anti-newton-lab.cream-giant-3354.chatgpt.site/lab-en#sources)

## Shogi

**If an engine searches faster, does that explain why it picks a different move?**

I started out wanting to win more games. We compared two builds of YaneuraOu V9.00 using Suisho 5. The AVX512VNNI build searched about 7.15% more nodes per second than the AVX2 build in these games. The score was 13–11 across 24 games, too little evidence to call a clear winner.

The builds chose different moves in 12 of the 54 positions we could compare. We took those 12 positions and tried to reproduce the exact switch. If the original move changed from A to B, changing from A to C counted as a miss.

| Follow-up on the same 12 positions | Exact switches reproduced |
| --- | ---: |
| Restart AVX2 each time and raise the node budget by about 7% | 1 / 12 |
| Restart both builds and match their node budgets | 0 / 12 |
| Keep the AVX2 node budget fixed and vary whether search state carries over | 2 / 12 |

Carrying search state over changed the move in **8 positions**, yet only **2** reproduced the original switch. That left the original cause open. We selected these positions because they already showed a difference, so the counts say little about typical positions.

Codex then searched for candidates and tested them on fresh starting positions. One early favorite tied 64–64 on retest. AobaNNUE v1.1 went on to score 85 wins, 13 draws and 30 losses over 128 games, swapping sides across 64 fresh starts at 500 ms per move. I adopted it as the new baseline for this project.

[Japanese report and software references](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/shogi.md) · The report summarizes past trials. It does not include the game records, engine files or raw logs needed to repeat them.

## Andrews-Curtis Challenge

**When can we avoid a move that every shortest path seems to need?** In one AK(3) experiment we transformed a pair of words into a fixed intermediate pair. We limited the sum of their freely reduced lengths at every step. With that cap set to 22, all 119,880 shortest sequences used the same transition on move 36. At 23 we could bypass it in the same 42 moves. At 25 we could do it in 41.

These **12 submissions** cover partial results on specific inputs, moves, endpoints or branches. Posting to the competition does not establish independent verification or peer review. The full conjecture remains outside these claims. Each link below goes to the corresponding submission.

| Submission | Question and scope |
| --- | --- |
| [019](https://competition.sair.foundation/contributor-network/acc/ACC-P000019) | Construct a path of length n + 8 for the specified family. Lean 4 checks the upper bound. |
| [020](https://competition.sair.foundation/contributor-network/acc/ACC-P000020) | Is n + 8 minimal for n ≥ 3 without direct inversion? The proposed general argument depends on unproved assumptions. |
| [030](https://competition.sair.foundation/contributor-network/acc/ACC-P000030) | In that restricted model, Lean checks the minimum separately for n = 0 through 5. The six distances are 4, 7, 9, 11, 12 and 13. |
| [024](https://competition.sair.foundation/contributor-network/acc/ACC-P000024) | Count the shortest paths under cap 22. The Lean distance check relies on native computation. |
| [026](https://competition.sair.foundation/contributor-network/acc/ACC-P000026) | Study conditions on paths from the intermediate pair. Reaching the sufficient condition remained open in this submission. |
| [029](https://competition.sair.foundation/contributor-network/acc/ACC-P000029) | Compare detours and shorter paths as the cap rises. Parts of the bounds use native computation or C++ searches. The cap-30 search result is an assumption in Lean. |
| [034](https://competition.sair.foundation/contributor-network/acc/ACC-P000034) | Reach the same intermediate pair from the official starting point in 44 moves at minimum height 22. Minimal move count is open here. |
| [039](https://competition.sair.foundation/contributor-network/acc/ACC-P000039) · [040](https://competition.sair.foundation/contributor-network/acc/ACC-P000040) | For two fixed endpoints, reduce fewer than eight right multiplications to two alternating patterns, then rule both out. The follow-up combines formal, computational and written arguments. Whether a path exists is a separate question. |
| [041](https://competition.sair.foundation/contributor-network/acc/ACC-P000041) | Prove noncommutation in an explicitly defined group. The quotient map and derivation of the seven relations are outside the formalization. |
| [059](https://competition.sair.foundation/contributor-network/acc/ACC-P000059) | Characterize a return with exactly three right multiplications on the second word by four conditions. One specialization picks out powers of two. |
| [060](https://competition.sair.foundation/contributor-network/acc/ACC-P000060) | Show that the projected length is at least 13 on one fixed branch. This bound concerns word length after projection. |

[Japanese index with verification details and repository snapshots](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/acc.md)

## Timeline

Selected 2026 milestones. The start date comes from my recollection. Some dates are approximate.

| When | What I tried |
| --- | --- |
| May 30 | Started using AI. My first small project was a [rock-paper-scissors game](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/janken.md). I don’t know its exact completion date. |
| June–September | Changed inputs in [Path of Building](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/pob.md) and compared the results. |
| August | Built and reconsidered a [tool prototype](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/cases/vln.md). |
| September | Compared shogi engines and retested candidates on different openings. |
| October–December | Used Lean 4 for selected checks and submitted 12 partial results to the challenge between October 24 and December 1, Japan time. |
| December | Published small verification examples and built the [apple simulator](https://anti-newton-lab.cream-giant-3354.chatgpt.site/en) with AI. |

[Full timeline in Japanese](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/TIMELINE.md) · [Human and AI roles](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/AI_USE.md) · [Scope of verification](https://github.com/kushuel-pixel/ai-development-notes-public/blob/main/REPRODUCIBILITY.md)

## Examples with verification instructions

- [Lights Out, 4×4](https://github.com/kushuel-pixel/lean-lights-out-4x4) — Check move counts for solvable boards with Lean and a separate calculation.
- [Dunce hat × interval](https://github.com/kushuel-pixel/lean-dunce-hat-collapse) — Check a 131-step collapse and a continuous contraction for a known example.
- [An n + 8 upper bound](https://github.com/kushuel-pixel/acc-nplus8-lean) — Inspect the construction for the specified input family and move model.
