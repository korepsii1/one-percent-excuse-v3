# One Percent Excuse — v3 notes

## What v2 did

v2: "I saved my last one percent for this speech. The charger was right there. I chose drama." (88 chars)
Round 2: rank 229 / 3,076, 58.3413% — a huge jump from v1 (round 1: #2,349/2,515,
35.7%) but still far outside the 6 paid places. Final R3: 5 Des 07:20 WIB.
Neighbours R2 (#224–233, 58.18–58.52%): plain titles score 58.2–58.5%, so the
field is extremely dense — a new line had to CLEARLY beat v2, not just vary it.

## How v3 was chosen

8 fresh candidates (all first-person laptop voice, all about dying at 1%
battery), ranked by the advisors that answered (OpenRouter ernie + OVHcloud
both 429 rate-limited, no vote):

| Advisor | Model | #1 pick |
|---|---|---|
| Groq | openai/gpt-oss-120b | A (encore) |
| OpenRouter (judge model + route) | z-ai/glm-5.3-flash | **C (company policy)** |
| Nvidia NIM (judge model) | z-ai/glm-5.3-flash | **C** — head-to-head bracket: beat B, then beat F |
| Cloudflare | @cf/meta/llama-3.3-70b-instruct-fp8-fast | B (spite) |
| Cohere | command-a-03-2025 | **H (Wi-Fi / charger)** |

Nvidia NIM full ranking timed out; short head-to-heads were the reliable
format. NIM bracket: B beat A, C beat B, F beat H, C beat F — so C was #1 at
the judge model on both routes. But the decisive test was vs v2:

| Candidate vs v2 (judge model) | Result |
|---|---|
| C vs v2 (OpenRouter glm) | v2 wins — "the charger was right there, I chose drama" is the fresher angle |
| F vs v2 (OpenRouter glm) | v2 wins — "actively chose drama over the charger, sharper comic turn" |
| **H vs v2 (OpenRouter glm, 2 calls)** | **H wins 2–0** — v2 "explains the joke", H "implies a whole backstory without explaining it" |

C was #1 at the judge model yet LOST to v2 — submitting it would likely have
lowered the rank, so it was rejected despite the #1. H is the only candidate
with positive evidence of beating v2 (2–0 at the judge model via the judge's
own OpenRouter route; the actual final judge dials z-ai/glm-5.3-flash on
OpenRouter per competition.yaml). Nvidia NIM head-to-heads vs v2 timed out
3x in a row (endpoint flaky today), so no NIM verdict exists for H vs v2 —
reported honestly. H also ranked #1 at Cohere and #2 at Cloudflare.

## The winning line

"Tell the Wi-Fi I loved her. Tell the charger nothing — he knows what he did."
(76 chars, 1 line, gate 1–200 lolos)

Why it wins, per the judge's own criteria: the laptop owns its last moment
(the deathbed scene is its own); the comic turn is double — tender farewell,
then the sharper accusation; it fits in one breath; and the angle is fresh —
the charger is the guilty party, not the familiar cable gag done straight.

## Verification

- Entry measured with node/wc, never trusted from a char claim.
- `MAKEFUN_OUTPUT_DIR=<tmpdir> node main.ts` then `cmp` output vs entry.txt.
- main.ts resolves repo paths from its own location (MAKEFUN_BOT_DIR override),
  writes only to MAKEFUN_OUTPUT_DIR (default /output), no relative paths,
  no network.
