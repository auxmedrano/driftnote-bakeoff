# Driftnote landing page — model bake-off results

Same prompt (`prompt.txt`), same hardware (AMD RX 9070 XT, 16GB VRAM, Ollama
0.32.14, ROCm), each model run independently via direct `ollama run` CLI
calls — no MCP tooling in the loop, no worker-imposed timeout.

| Model | Quant | Context used | Output size | Tokens generated | Wall time | Gen speed | `@media` breakpoints | `aria-*` attrs | `<footer>` | `prefers-reduced-motion` |
|---|---|---|---|---|---|---|---|---|---|---|
| `qwen3.8-27b-q3` | Q3_K_L (3-bit) | 32,768 / 262,144 native | 33.4 KB | 11,265 | 6m 41s | 28.1 tok/s | 8 | 42 | Yes | Yes |
| `gpt-oss:20b` | MXFP4 | 131,072 / 131,072 native | 7.9 KB | 2,457 | 28.4s | 100.6 tok/s | 3 | 18 | No | Yes |
| `gemma4:latest` | Q4_K_M | 131,072 / 131,072 native | 23.6 KB | 6,172 | 1m 28s | 73.6 tok/s | 3 | 37 | Yes | No |
| `gemma4:12b` | Q4_K_M | 262,144 / 262,144 native | 16.3 KB | 4,270 | 1m 27s | 51.6 tok/s | 3 | 10 | Yes | No |
| `deepseek-r1:14b` | Q4_K_M | 32,768 / 131,072 native | 9.4 KB | 2,792 | 1m 1s | 48.6 tok/s | 3 | 0 | No | No |
| `qwen3.8-27b-gsqrco` | IQ3_S (3-bit) | 32,768 / 262,144 native | 39.8 KB | 13,014 | 5m 43s | 38.1 tok/s | 6 | 60 | Yes | Yes |
| `qwen3.8-27b-ad-mtp` | IQ4_XS/IQ3_S mixed | 64,256 / 262,144 native | 49.9 KB | 52,292 | 15m 41s | 55.6 tok/s | 12 | 88 | Yes | Yes |
| `qwen4-35b-a3b` (Strata) | Strata Compact pack | 131,072 / 131,072 | 14.1 KB | 4,853 | 36.1s | 135.4 tok/s | 4 | 42 | Yes | No |
| `muse-glimmer-1.5` (thinking `low`) | UD-Q3_K_XL (3-bit) | 64,000 / 1,048,576 native | 34.5 KB | 11,044 | 4m 29s | 41.1 tok/s | 6 | 64 | Yes | Yes |

**Context window is not equal across rows, and that matters.** The three
qwen configs all had their context deliberately throttled to 12-25% of
their 262,144-token native max — this is a known necessity on this 16GB
card: the full native context blows the KV cache past available VRAM and
forces a CPU/GPU split that tanks throughput roughly 5x (see the linked
project memory this bake-off draws on). `deepseek-r1:14b` needed the same
treatment despite being a completely different model family: at its full
131,072-token native context, `ollama ps` showed it loaded **35% CPU /
65% GPU** — confirmed via a discarded first attempt — so it's capped to
32,768 here too, same as the qwen rows. Only three models
(`gpt-oss:20b`, `gemma4:latest`, `gemma4:12b`) ran at their **full native
context** with zero compromise, confirmed 100% GPU resident via
`ollama ps` even at 262,144 for `gemma4:12b` — their weights (8-21B) are
small enough that even a huge KV cache doesn't overflow this card. Four
of the seven rows could not have run at anywhere close to their
advertised native context on this hardware without a throughput collapse;
only those three smaller models could, and did.

The two other `qwen3.8-27b` rows (`gsqrco` and `ad-mtp`) are **not distinct models** — both are other versions of
the same Qwen3.8-27B tested in the first row, each run under different
conditions to isolate one variable at a time. Necessary details for
`qwen3.8-27b-gsqrco`: a different quant (`IQ3_S`) from a different
quantizer (`ISTA-DASLab`'s GSQ-RCO recipe, vs. `unsloth`'s `Q3_K_L` for the
row above), served through `llama.cpp`+Vulkan(RADV) via `llama-server`'s
OpenAI-compatible endpoint instead of `ollama run`+ROCm/HIP — same GPU,
same `prompt.txt`, reasoning disabled to match the other rows' no-thinking
baseline, and confirmed to tokenize the prompt to the identical 258 tokens
as the ROCm run. Necessary details for `qwen3.8-27b-ad-mtp`: a third
quant/quantizer (`AtomicChat`'s mixed `IQ4_XS`/`IQ3_S` per-layer recipe)
that ships a built-in MTP speculative-decoding draft head, also served via
`llama-server` on Vulkan — but this one tokenized the same `prompt.txt` to
298 tokens, not 258, so its input handling isn't even like-for-like with
the other two qwen rows. Both are included here for at-a-glance
comparability against the original four, but because the quant/quantizer
changed alongside the backend in each case, their size and
`aria-*`/breakpoint numbers aren't clean isolations of "the backend made it
better" — see [Does Vulkan actually go faster?](#does-vulkan-actually-go-faster-backend-follow-up)
and [Does a built-in MTP draft head help?](#does-a-built-in-mtp-draft-head-help-atomicchat-quant-follow-up)
below for the full caveats.

All seven outputs are well-formed (verified: every `<html>`/`<head>`/`<body>`/
`<style>`/`<script>`/`<header>`/`<nav>`/`<section>`/`<footer>` tag balanced)
and satisfy the letter of the brief. What differs is scope and polish:

- **`qwen3.8-27b-q3`** wrote by far the most complete implementation —
  8 independent breakpoints (hero/features/pricing/footer/nav each handled
  separately), the most `aria-*` coverage, `prefers-reduced-motion` support,
  and a synchronous head-script theme loader that avoids flash-of-wrong-theme
  entirely. Slowest by a wide margin (6m41s) — a real cost for that scope at
  this quant's ~28 tok/s.
- **`gpt-oss:20b`** was the fastest by ~2.5x over the next fastest, but also
  the smallest and least complete output — it skipped the footer entirely and
  used only 3 breakpoints total (one shared cutoff rather than per-section
  tuning).
- **`gemma4:latest`** landed a strong middle ground: fast (73.6 tok/s),
  reasonably complete (37 `aria-*` attrs, has a footer), but no
  `prefers-reduced-motion` handling.
- **`gemma4:12b`** (the multimodal variant) was the slowest of the three
  small/mid models and had the thinnest accessibility coverage (10 `aria-*`
  attrs) despite being a larger, vision-capable model than `gemma4:latest`.
- **`deepseek-r1:14b`** wrote the thinnest output in the entire bake-off:
  zero `aria-*` attributes anywhere in the document (the only model here
  to score exactly 0), no `<footer>`, no `prefers-reduced-motion`, and its
  FAQ accordion triggers are unlabeled `<div>`s with no keyboard operability
  at all — not even a `tabindex`. Also worth flagging: `think=false` did
  not actually disable this model's reasoning — ollama still returned a
  2,764-character `thinking` trace in a separate field, just not inlined
  into the answer. DeepSeek-R1 appears to have no true "off" state for
  reasoning, only a "where it's returned" toggle. Also run via ollama's
  API rather than the `ollama run` CLI (needed to pass `num_ctx` directly
  for the context fix above) — the only row besides the two Vulkan follow-
  ups not run through the CLI. One more concrete bug, found by reading the
  CSS rather than just the checklist: `--background: 1;`/`--background: 0;`
  (light/dark) are bare numbers, not colors, so `background-color:
  var(--background)` is invalid CSS and every browser ignores it — the
  page's background never actually themes, regardless of light/dark mode.
  Every other color token (`--primary`, `--secondary`, `--text`,
  `--border`) is a correctly-formed hex color; only this one is broken.
- **`qwen3.8-27b-gsqrco`** — same underlying architecture as
  `qwen3.8-27b-q3` above, different quant/quantizer, different backend
  (Vulkan instead of ROCm). Landed the most `aria-*` coverage of any row
  (60) and kept `prefers-reduced-motion`, but with fewer breakpoints (6)
  than its ROCm sibling (8). Ran faster in wall time (5m43s vs. 6m41s)
  despite generating more tokens (13,014 vs. 11,265) — see the dedicated
  section below for whether that speed difference is really about Vulkan.
- **`qwen3.8-27b-ad-mtp`** — a third quant of the same Qwen3.8-27B, this
  one with a built-in MTP speculative-decoding draft head. Wrote by far
  the most elaborate page of any model here (7 sections instead of 5,
  including an unrequested "how it works" section and a testimonials
  band, 12 breakpoints, 88 `aria-*` attrs) and is unambiguously the most
  complete output in this bake-off. But it's also the **slowest wall-clock
  time of everything tested** (15m41s) despite a decode speed (55.6 tok/s)
  faster than both other qwen rows — it needed 52,292 tokens to get there,
  4-4.7x more than the other qwen quants used for a similarly-scoped page.
  Tokens-per-second flattered this one; time-to-page did not. See the
  dedicated section below.

None of the seven used identical color palettes or fonts — see each file's
`<style>` block. `qwen3.8-27b-q3` reached for a warm-cream/serif/terracotta
combination that's a well-known "default AI aesthetic" pattern; the others
picked distinct blue/indigo-leaning palettes.

## Dark-theme follow-up (qwen3.8-27b-q3 only)

Human review flagged `qwen3.8-27b-q3`'s dark theme as noticeably weaker than
its light theme. Checking the actual WCAG contrast ratios showed this
wasn't an accessibility defect — dark mode measured *higher* contrast than
light mode on every text/background pair (body text 15.75:1 vs. 14.61:1;
accent text 5.93:1 vs. 3.99:1). The problem was color harmony: the accent
was brightened and re-saturated for dark mode (`#cf4a2b` → `#f4623f`)
rather than desaturated, reading as hot/neon against the warm brown-black
background instead of calm and considered.

We asked `qwen3.8-27b-q3` to regenerate *only* the
`html[data-theme="dark"]{...}` token block, supplying the light-theme block
as a working reference and the harmony critique above as the brief, with
explicit contrast-ratio floors (body text >7:1, accent text >4.5:1, button
text >4.5:1). One shot, 9.7s, no page regeneration needed. Result:
`--accent:#f4623f` → `#e29471` (muted salmon) and `--accent-2:#63b096` →
`#7a9c8e` (muted sage) — it desaturated `--accent-2` too, unprompted,
applying the same principle consistently. New contrast: accent text on
background 7.75:1, button text on accent 7.66:1 — both improved, not just
maintained. The fix is now live in `qwen3.8-27b-q3.html`; the original
values were `--accent:#f4623f; --accent-ink:#1a120e; --accent-2:#63b096;`
(see git history for the pre-fix version). Full transcript:
`qwen-dark-theme-fix.raw.txt`.

## Does Vulkan actually go faster? (backend follow-up)

A separate session benchmarked `llama.cpp`+Vulkan(RADV) against ollama's
ROCm/HIP backend on this same RX 9070 XT and found Vulkan ~24-39% faster
across several models when it loads cleanly (see that session's notes;
`qwen3:14b` is a documented exception — it silently falls back to CPU and
can hang on Vulkan in this build, so ROCm stays the pick there). This
follow-up puts that claim through the actual Driftnote brief instead of a
synthetic `llama-bench` run.

**Caveat up front:** this is not a pure backend A/B on identical bytes. The
Vulkan run uses `hf.co/ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF:IQ3_S` — a
different quant from a different quantizer than the bake-off's
`qwen3.8-27b-q3` (`unsloth`'s `Q3_K_L`). Both are ~3-bit quants of the same
27.3B-parameter `qwen35` architecture, but output size/quality differences
below aren't isolated to the backend alone.

| Model | Quant | Backend | Context | Output size | Tokens generated | Wall time | Gen speed | `@media` breakpoints | `aria-*` attrs | `<footer>` | `prefers-reduced-motion` |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `qwen3.8-27b-q3` (unsloth) | Q3_K_L | ROCm/ollama | 32,768 | 33.4 KB | 11,265 | 6m 41s | 28.1 tok/s | 8 | 42 | Yes | Yes |
| `qwen3.8-27b-gsqrco` (ISTA-DASLab) | IQ3_S | Vulkan/llama.cpp | 32,768 | 39.8 KB | 13,014 | 5m 43s | 38.1 tok/s | 6 | 60 | Yes | Yes |

Run via `llama-server`'s OpenAI-compatible endpoint directly (not
`ollama run`), reasoning disabled to match the no-thinking baseline used
for the other three models, identical `prompt.txt`. Prompt tokenized to
exactly 258 tokens on both backends — same chat template, same tokenizer,
and the same 32,768-token context window explicitly set on both, so this
pair is a genuinely fair like-for-like on input handling and context.

The **decode-speed gain (28.1 → 38.1 tok/s, +35%)** lines up with the
isolated `llama-bench` measurement on this exact blob from the earlier
session (28.42 → 39.48 tok/s, +39%) — close enough that the speedup looks
attributable to the backend, not to the quant swap, since both quants are
the same bit-width class. Output completeness moved in Vulkan's favor too
here (60 `aria-*` attrs vs. 42, most of any model tested), but that's the
quant/quantizer talking, not proof Vulkan itself improves quality — a
different sampling draw on the same backend could easily land lower.
Fewer breakpoints (6 vs. 8) than the original qwen run, still ahead of the
three smaller models (3 each).

Full transcript and raw JSON timings: `qwen3.8-27b-vulkan.raw.txt`. Output:
`qwen3.8-27b-vulkan.html`.

## Does a built-in MTP draft head help? (AtomicChat quant follow-up)

A companion session set up a third quant of Qwen3.8-27B:
`AtomicChat/Qwen3.8-27B-GGUF`'s mixed `IQ4_XS`/`IQ3_S` per-layer quant,
which ships a native MTP (Multi-Token Prediction) speculative-decoding
draft head baked into the same GGUF file — no separate drafter model to
load. It reported raw decode speed climbing 56.68 → 69.58 → 72.93 tok/s
across three short test calls as MTP draft acceptance rose 71.8% → 95.5%,
VRAM essentially maxed out (17.086/17.096 GB), and confirmed tool-calling
worked correctly through both a raw OpenAI-compatible request and the Pi
agent harness. It did not run the Driftnote brief itself — that's what
this follow-up does.

**Caveats up front, in addition to the usual different-quant/different-
quantizer one:** the prompt tokenized to 298 tokens here, not the 258 every
other qwen row got — so even the input side isn't like-for-like. And this
run's own MTP draft acceptance rate landed at 71.4% (30,763/43,056
accepted) — matching the *low* end of the companion session's reported
range, not the improved 95.5% end, on a single real generation rather than
three short calls.

| Model | Quant | Draft head | Context | Output size | Tokens generated | Wall time | Gen speed | `@media` breakpoints | `aria-*` attrs |
|---|---|---|---|---|---|---|---|---|---|
| `qwen3.8-27b-q3` (unsloth, ROCm) | Q3_K_L | none | 32,768 | 33.4 KB | 11,265 | 6m 41s | 28.1 tok/s | 8 | 42 |
| `qwen3.8-27b-gsqrco` (ISTA-DASLab, Vulkan) | IQ3_S | none | 32,768 | 39.8 KB | 13,014 | 5m 43s | 38.1 tok/s | 6 | 60 |
| `qwen3.8-27b-ad-mtp` (AtomicChat, Vulkan) | IQ4_XS/IQ3_S mixed | MTP (built-in) | 64,256 | 49.9 KB | 52,292 | **15m 41s** | 55.6 tok/s | 12 | 88 |

Worth noting: this row also runs a **2x larger context window** (64,256
vs. 32,768) than the other two qwen rows — likely sized specifically to
have room for a generation this long, since 32,768 total tokens would not
have fit this run's 52,590-token prompt+completion total. So the larger
context isn't an independent variable here either; it may simply be a
consequence of the higher token count, not a cause of it.

### Controlled test: forcing the same 32,768 context

That "may" above was worth resolving, not leaving as a guess. Same model,
same command, only `-c` changed from 64,256 down to 32,768 — matching the
other two qwen rows exactly.

**The generation did not finish.** `finish_reason: "length"`, not `"stop"`
— the server hit the 32,768-token budget (298 prompt + 32,468 completion)
and cut the model off mid-sentence, inside FAQ answer #5. The extracted
HTML has an unclosed `<html>`, an unclosed `<body>`, one unclosed
`<section>` (the FAQ), and never reaches the page's actual `<footer>` —
the only `<footer>` tag present is a small decorative "saved locally"
mockup inside the hero section. This is not a well-formed page; it's
invalid HTML that stops mid-word. See `qwen3.8-27b-atomicchat-32k.html`
and `qwen3.8-27b-atomicchat-32k.raw.txt` for the full transcript.

Decode speed (57.1 tok/s) and draft acceptance (68.2%, 18,733/27,472) both
landed in the same range as the 64,256-context run — the smaller KV cache
didn't meaningfully change per-token speed. What changed is that this
quant/config **could not complete the Driftnote brief inside the same
context budget its two qwen siblings used comfortably** (they finished at
11,265 and 13,014 tokens, nowhere near their own 32,768 ceiling). The
larger context in the original run wasn't an unfair advantage layered on
top of an otherwise-fair comparison — it was a hard requirement for this
model/config to produce *any* complete result on this prompt. That's a
real, structural difference between this quant and the other two, not
just a token-count curiosity.

**The catch this run surfaced:** raw decode speed (55.6 tok/s) sits right
where you'd expect — faster than ROCm's 28.1, faster than plain Vulkan's
38.1. If you stopped at that number, `qwen3.8-27b-ad-mtp` looks like the
speed winner. But **wall-clock time to get an actual page was the slowest
of anything tested in this entire bake-off** — 15m41s, 2.3x the ROCm
baseline and 2.75x the plain-Vulkan run — because this quant needed
52,292 tokens to write a page that, while genuinely the most complete of
any model here (a "how it works" section and testimonials band nobody
asked for, 12 breakpoints, 88 `aria-*` attrs), isn't 4-5x more content
than the other two. Tokens-per-second is not time-to-page, and this is the
clearest case of that gap in the whole bake-off. Whether the extra
elaborateness or the extra token cost belongs to the MTP head, the
quant/quantizer, or just this one sampling draw isn't something this
single run can separate out — a repeat run (or one without MTP for
comparison) would be needed before trusting the completeness result over
noise.

Also worth weighing before reading too much into the raw speed numbers:
this config runs with VRAM essentially maxed out (17.086/17.096 GB per the
companion session) — fragile to any larger prompt or longer generation —
and the community benchmark this quant recipe is based on reports it a
step below full `Q4_K_M` on reasoning quality.

Full transcript and raw JSON timings: `qwen3.8-27b-atomicchat.raw.txt`.
Output: `qwen3.8-27b-atomicchat.html`.

## Does more planning produce better results?

Separate follow-up experiment: all four models re-run under internal
reasoning (`think=high`) and under an explicit two-step plan-then-build
workflow, scored against a fixed 23-item checklist. See
[`planning-experiment/results.md`](planning-experiment/results.md).
Headline finding: for `gpt-oss:20b`, an explicit written plan reached the
same perfect score as heavy internal reasoning at ~5.5x less wall-clock
time. A follow-up there also tests **cross-model planning** — having
`qwen3.8-27b-gsqrco` write the plan and `gpt-oss:20b` build from it —
which matched gpt-oss:20b's own-plan checklist score but was ~3.6x slower
and produced *fewer* responsive breakpoints despite a longer, more
detailed plan.

## Qwen4-35B-A3B on Strata (added 2026-12-08)

The last row is the only model that does **not fit in the card's 16GB**. It is a
35B mixture-of-experts (3B active per token) run through
[Strata](https://github.com/Niko1221/Strata), which keeps the active experts on the
GPU and streams the rest from RAM and NVMe, using Strata's own "Compact" pack rather
than a GGUF. It was served over Strata's OpenAI-compatible endpoint (not Ollama),
with reasoning turned off (`reasoning_effort: none`) to match the other rows'
no-thinking baseline. The prompt tokenized to 270 tokens.

- **Fastest row in the bake-off:** 4,853 tokens in 36.1s (135.4 tok/s), faster than
  `gpt-oss:20b` while producing nearly twice the page.
- **Planning checklist (`planning-experiment/score.py`): 22/23**, tied with
  `gemma4:latest`. The one miss is `theme_persisted_localstorage`: the manual theme
  toggle works but is not remembered across reloads. No `prefers-reduced-motion`.
- **Thinking and planning did not help:** with thinking on (`high`, `xhigh`) and with
  plan-then-build it still lands at 22/23 with a small, generic page — see
  [the planning follow-up](planning-experiment/results.md#qwen4-35b-a3b-on-strata-planning-changes-nothing-added-2026-12-08).
- Output: [`qwen4-35b-a3b-strata.html`](qwen4-35b-a3b-strata.html), raw response in
  `qwen4-35b-a3b-strata.raw.txt`. Single run, no retries.

## Muse Glimmer 1.5 on llama.cpp (added 2026-12-20)

`muse-glimmer-1.5` is Meta's dense 30B model, in unsloth's `UD-Q3_K_XL` (3-bit) version, run with
`llama.cpp` b13494 on Vulkan. It was served through `llama-server`'s OpenAI-compatible endpoint, not
Ollama, with a 64,000-token context, entirely on the GPU. The prompt tokenized to 390 tokens,
including the chat template's own text.

**Muse has no thinking "off".** Its levels are `low`, `medium`, `high` and `xhigh`; asking for `none` still
produced thinking. So the baseline row uses `low`, as `gpt-oss:20b` does. It thought very
little there (614 characters).

- **23/23 on the planning checklist on the first try**, like `qwen3.8-27b-q3` and `gemma4:12b`, in less
  time than any Qwen3.8 version (4m 29s against 5m 43s to 15m 41s).
- **A full page:** 34.5 KB, 64 `aria-*` attributes, a footer, `prefers-reduced-motion`, a saved theme, and a mock app
  window in the hero.
- **Used in a real browser** at 375, 767, 768, 800, 901 and 1440px: no sideways scrolling, the phone menu opens, only one
  FAQ answer stays open, the theme button works both ways and survives a reload, and there are no script errors.
- **One visible flaw:** in dark mode, the "PERSONAL" label in the mock app is pale purple on white and almost
  unreadable.
- More thinking and plan-then-build didn't raise the score. See
  [the planning follow-up](planning-experiment/results.md#muse-glimmer-15-full-marks-without-planning-added-2026-12-20).
- Output: [`muse-glimmer-1.5.html`](muse-glimmer-1.5.html), raw response in `muse-glimmer-1.5.raw.txt`. Single run, no retries.

## Files

- `prompt.txt` — the exact prompt sent to every model
- `<model>.html` — each model's raw output (dark-mode accent in
  `qwen3.8-27b-q3.html` has one targeted fix applied — see above)
- `<model>.raw.txt` — the full CLI transcript (includes `--verbose` timing
  stats) each `.html` file was extracted from
- `qwen-dark-theme-fix.raw.txt` — transcript of the isolated dark-theme
  regeneration described above
- `qwen3.8-27b-vulkan.html` / `qwen3.8-27b-vulkan.raw.txt` — the Vulkan
  backend follow-up (`qwen3.8-27b-gsqrco`, IQ3_S), see above
- `qwen3.8-27b-atomicchat.html` / `qwen3.8-27b-atomicchat.raw.txt` — the
  MTP draft-head follow-up (`qwen3.8-27b-ad-mtp`, IQ4_XS/IQ3_S mixed), see
  above
- `qwen3.8-27b-atomicchat-32k.html` / `qwen3.8-27b-atomicchat-32k.raw.txt`
  — the controlled 32,768-context test of the same model/config, which did
  not finish (invalid, truncated HTML), see above
- `qwen4-35b-a3b-strata.html` / `qwen4-35b-a3b-strata.raw.txt` — Qwen4-35B-A3B on
  Strata (the raw file is the model's text response; Strata's API, not a CLI
  transcript), see above
- `muse-glimmer-1.5.html` / `muse-glimmer-1.5.raw.txt` — Muse Glimmer 1.5 on llama.cpp (the raw file is
  the model's text response, without its thinking), see above
