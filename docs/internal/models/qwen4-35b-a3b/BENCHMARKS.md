# Qwen4 35B-A3B benchmarks

As of December 4, 2026.

`gufo bench -p 2048 -n 128 -r 2` (release build) against `llama-bench -fa 1`
at llama.cpp `59b71652`, ROCm 10.1, Strix Halo 128 GB.

| Depth | Gufo pp | llama.cpp pp | Gufo tg | llama.cpp tg |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 3306 | 1282 | 58.4 | 42.5 |
| 8,192 | 3166 | 1119 | 56.4 | 40.0 |
| 32,768 | 3010 | 752 | 56.2 | 35.4 |

MTP decodes 74–77 tok/s at depth 0 on the same bench text (47 of 93 drafts
accepted). An AR decode step reads about 3.0 GB of weights (about 170 GB/s at
58 tok/s).

MTP over the same bench text (`-p 2048 -n 128 -r 3`): the model file's own
Q5_K MTP block (re-encoded as Q8_0 at upload) 82.1 tok/s with 56 of 100
drafts accepted; the separate Q8_0 sidecar 75.9 tok/s, 47 of 93.

## UD-Q8_K_XL

As of December 6, 2026: `gufo bench -p 2048 -n 128 -d 0,8192,32768 -r 2`
(release build) against `llama-bench -fa 1` at llama.cpp `59b71652` on the
same file. MTP uses the model file's own head (`--mtp-model` set to the
first shard).

| Depth | Gufo pp | llama.cpp pp | Gufo tg | llama.cpp tg | Gufo MTP tg |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 2806 | 1135 | 34.7 | 27.4 | 42.7 |
| 8,192 | 2816 | 1013 | 34.0 | 26.4 | 120.1 |
| 32,768 | 2689 | 705 | 33.9 | 24.3 | 125.9 |

`main` at `b06368af` on the same file: pp 1543 / 1554 / 1514, tg 29.6 /
29.1 / 29.1; it cannot load the BF16 MTP block. With MTP the prompt runs
the draft block too (pp 2508 / 2494 / 2385). An AR step reads about 4.3 GB
of weights; the BF16 projections are 2.4 GB of it.

Qwen4 Q4 and Flash-Next Q4 (`-p 2048 -n 128 -r 2`, two alternating runs,
main `b06368af` against this change): identical greedy output hashes for Q4
AR, Q4 MTP and Flash-Next; Q4 pp 3582/3584 → 3577/3569, tg 58.0/59.2 →
59.2/59.2; Flash-Next pp 1529 (stalled arm)/1909 → 1917/1908, tg 31.9/31.9
→ 31.9/31.9.

## Text LoRA overhead (December 7, 2026)

UD-Q4_K_XL on gfx1151 in the balanced power profile, engine API, each adapter
at scale 1e-20 against no selection on fresh sessions: a 2,048-token prefill
followed by 32 greedy tokens in AR and with the built-in MTP head. Seven
alternating pairs, the first dropped; IDs and MTP acceptance (25/25) matched
in every pair. Median paired changes (adapted targets run without decode
graphs):

| Adapter | Sites | Prefill | AR decode | MTP decode |
| --- | --- | ---: | ---: | ---: |
| UnderTides, rank 3 | 80 dense | +2.8% | +2.4% | +0.7% |
| nchapman, rank 1 | 44 dense, 22 routed | +5.9% | +2.5% | +0.8% |
| SC117 P3, rank 2 | 52 dense, 26 routed | +7.8% | +2.7% | +1.2% |
| rockerBOO trial-217, rank 50 | 80 dense | +18.6% | +13.1% | +5.3% |

Routed stacks cost mostly in prefill, where each one updates eight rows per
token. At scale 1, measured for SC117 and trial-217 only, prefill and AR
decode stayed within 0.2 points. MTP decode rose to +1.8% for SC117 (25/25
drafts accepted) and +14.9% for trial-217, whose 24/24 against stock's 25/25
costs one more verification cycle.
