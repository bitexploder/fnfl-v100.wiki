# The fastest published Flash-Next decode on V100

*FNFL · Qwen3.8-Flash-Next on four V100s. Updated October 29, 2026 · development build after v0.3.0 · measured with vLLM's own `bench serve` method.*

FNFL serves Qwen3.8-Flash-Next on four 32 GB V100s. It decodes faster than every published four-V100 result for this model, for one, four and eight users, and it answers short prompts in half the time. Long fresh prompts are the one place we trail, and that work is underway.

| | FNFL | Best published four-V100 result |
| --- | --- | --- |
| **One user, writing** | **216 tok/s** | 175-190 on real prompts¹ ³ |
| **Eight users, total** | **547 tok/s** | 498² ³ |
| **To first token, short prompt** | **156 ms** | 340 ms⁴ ⁵ |

## The benchmark table

Every system below runs Qwen3.8-Flash-Next on four 32 GB V100s. No two run identical prompts, quantization or speculative settings, so each number carries its conditions in the footnotes. FNFL's column comes first, and the best result in each row is in bold.

| Benchmark | FNFL (2 + 2 V100-32GB over 25G RoCE · Q4 GGUF · MTP draft 2) | 1Cat-vLLM, NVLink (4× V100-SXM2-32GB · NVFP4 · MTP4 · Oct 19) | 1Cat-vLLM, PCIe (4× V100-32GB at 200 W · NVFP4 · MTP4 · Oct 14) | 1Cat-vLLM 1.5.1, NVLink (4× V100-SXM2-32GB · NVFP4 · MTP4) |
| --- | ---: | ---: | ---: | ---: |
| **One user, writing** (output tok/s) | **216**¹ | 175-190³ | 161-165³ | 124-135⁵ |
| **Four users, writing** (total output tok/s) | **370**¹¹ | 332³ | 274-285³ | 240⁵ |
| **Eight users, writing** (total output tok/s) | **547**² | 498³ | 395-416³ | 270⁵ |
| **Short prompt** (time to first token) | **156 ms**⁴ | not published | not published | 340 ms⁵ |
| **Fresh 2-8K prompt** (prefill tok/s) | ≈5,000 engine, ≈1,190 at the client⁶ | not published | 3,607⁷ | **≈4,200**⁵ |
| **64K prompt** (prefill tok/s) | 5,240-5,650⁸ | not published | not published | not published |

Superscripts refer to the footnotes at the bottom of the page.

## Faster for one user

A single user writing a long answer gets about 216 tokens a second from FNFL, 4.6 ms per token after the first. That was measured on vLLM's own synthetic prompts, where FNFL's 2-token draft is accepted only 66% of the time. On real text it runs at about 198 tokens a second at temperature 0.

| System | Output tok/s, one user |
| --- | ---: |
| **FNFL** | **216** |
| 1Cat NVLink | 190 |
| 1Cat PCIe | 165 |
| 1Cat 1.5.1 NVLink | 135 |

> 1Cat also publishes 281 tokens a second for one user. That figure comes from a synthetic best case: an IQ3_S model with an FP16 4-token draft, on an 8K prompt built by repeating one story, where nearly five tokens are accepted every round⁹. FNFL has not yet run that exact test.

## More users, more throughput

With eight users writing at once, FNFL delivers 547 tokens a second in total, with each user still getting a token every 12 ms. Every V100 result published for this model is lower, including NVLink boxes, which have a faster interconnect than our two boxes joined over 25G Ethernet.

| System | Total output tok/s, eight users |
| --- | ---: |
| **FNFL** | **547** |
| 1Cat NVLink | 498 |
| 1Cat PCIe | 416 |
| 1Cat 1.5.1 NVLink | 270 |

## Prefill: what we're fixing next

Short prompts are fast: a 128-token prompt reaches its first token in 156 ms. Fresh prompts of a few thousand tokens are where FNFL trails today. When a 2,048-token prompt arrives while other users are working, the engine reads it in about 410 ms, roughly 5,000 tokens a second. Right after a server restart, a lone prompt could stall for about 800 ms: the engine looks up each token's per-layer embedding in a 28.8 GB table that is loaded from disk on first touch, and cold pages come off the SSD one at a time. Once the table is warm the stall disappears. A fix that warms the whole table in the background at startup is being built. Separately, work in progress replaces our one-size prompt kernels with ones sized to each prompt.

At 64K, FNFL reads 5,240-5,650 tokens a second. The best published V100 figure, from a 1Cat development build without a draft model, is 6,327¹⁰.

## Beyond V100

For context, the same model on other hardware:

- **DGX Spark (GB10, 128 GB unified memory), vLLM with NVFP4 and MTP3:** 41.7 tok/s for one user and 47 tok/s total at four streams. 32K prefill at about 1,670 tok/s. [ai-muninn](https://ai-muninn.com/en/blog/qwen38-flash-next-nvfp4-dgx-spark-vllm-recipe)
- **DGX Spark, single-node vLLM:** a forum report of 24 tok/s. [NVIDIA forum](https://forums.developer.nvidia.com/t/qwen-3-8-flash-next-single-node-vllm-24-tok-s/381551)

## Methodology and footnotes

FNFL's numbers use vLLM's `bench serve` random dataset and metrics (vLLM `c722f3a5`), ported line for line. The settings are temperature 0, ignore_eos, every request sent at once, and seed 0. The server is an FNFL development build after v0.3.0 with per-request ignore_eos added (both land in the next release), serving UD-Q4_K_XL split across two boxes, with 8 slots, q8 KV and an MTP draft of 2. The 1Cat figures are the authors' own, from their clients and prompts.

1. vLLM bench, write, one user: 128 tokens in, 2,048 out, 10 prompts. 2,048 tokens per request in 9.49 s (E2EL), 4.56 ms per token after the first, 65.8% draft acceptance. Real text: about 198 tok/s on the poetry fixture at T 0, and about 170-175 on production requests at T 1.0.
2. vLLM bench, write, eight users: 128 in, 2,048 out, 64 prompts, 546.9 total output tok/s, 12.15 ms per token for each user. vLLM bench, long (2,048 in, 2,048 out, eight users): 451.6 tok/s, median TTFT 1.1 s.
3. [1Cat-vLLM #746](https://github.com/1CatAI/1Cat-vLLM/issues/746). Three short prompts of 40-60 tokens, T 0, 512 out. NVLink box (Oct 19): solo 174.6 / 128.2 / 189.7 tok/s, decode excluding TTFT, 2.62 of 4 drafted tokens accepted. PCIe box (Oct 14): solo 160.8 / 117.0 / 165.2. On real 2-8K text, the NVLink box gives 143.6 solo, 247 at four users and 355 at eight.
4. vLLM bench, write, one user: a 128-token prompt, median time to first token 156 ms.
5. [1Cat-vLLM #1285](https://github.com/1CatAI/1Cat-vLLM/issues/1285). 470-512 tokens in, 512 out, T 0, ignore_eos. One client: TTFT 0.34 s, 124 tok/s total. An 8K prompt: TTFT 1.96 s, which works out to about 4,200 tok/s of prefill.
6. vLLM bench, prefill: 2,048 in, 128 out. The engine reads the prompt in about 410 ms when other requests are running. A lone request right after a restart stalled about 800 ms in one step, in page faults on the cold 28.8 GB PLE table; with the table warm, the live probe shows no stall. Client TTFT for a lone request is 1.72 s.
7. 1Cat-vLLM #746, the October 3 update: 8K cold prefill 3,607 tok/s, 32K 3,496, 128K 2,681.
8. FNFL engine logs: a lone 64K read, on development builds after v0.3.0. Four 64K reads at once total 5,700-6,150 tok/s.
9. 1Cat-vLLM repository, `docs/design/flashnext_mtp4_round12.md` and `benchmarks/benchmark_flashnext_acceptance.py`: 17.40 ms a round × 4.886 tokens a round, over a trimmed steady window. Their eight natural prompts accept about 46-47%.
10. 1Cat-vLLM PR 393: 64K, NVFP4, TP4, no MTP, PLE on the CPU. Their repo also reports 5,821 tok/s at 8K with the prefix cache off.
11. vLLM bench, write, four users: 128 in, 2,048 out, 64 prompts, 369.8 total output tok/s, 7.89 ms per token for each user, 58.9% draft acceptance. Long (2,048 in, 2,048 out, four users): 371.0 tok/s, median TTFT 1.14 s.
