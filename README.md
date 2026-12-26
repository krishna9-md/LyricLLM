# LyricLLM

[English](README.md) | [Bahasa Indonesia](README.id.md)

LyricLLM is a rulebook and workflow (`AGENTS.md`) for translating and localizing English hiphop/rap lyrics into Indonesian using an AI agent with human curation.

Literal translations of rap lyrics usually fail in three places: they miss double entendres and beef references, flatten the rapper's voice into stiff formal Indonesian, and break syllable-level timing. This repo defines the rules, quality gates, and source lookup protocols to handle those three issues consistently.

> **Scope:** This pipeline is built specifically for **hiphop/rap**. Non-hiphop tracks require case-by-case decisions from the curator.

---

## What It Produces

1. **Indonesian Enhanced LRC (`.lrc`)** *(default)* — Word-by-word `<mm:ss.xx>` timestamps on the original English line, paired with the Indonesian translation in parentheses underneath.
2. **Word-by-Word JSON (`.json`)** *(only when explicitly requested)* — Minified single-line JSON for music player lyric schemas, with translations placed in `"backgroundText": ["(...)"]`.
3. **Meaning & Subtext Notes (`output/<slug>.makna.md`)** *(mandatory)* — Explains idioms, wordplay, references, and Genius subtext for lines that carry meaning beyond the surface text, along with why a specific Indonesian phrasing was chosen.

---

## How to Use

Point an AI coding or chat agent to `AGENTS.md` as its instruction file, then provide either:

- **Option A (Raw lyrics provided):** Supply a word-by-word `.json` or `.lrc` file. The agent converts timestamps if needed, uncensors tokens, and runs the translation pipeline.
- **Option B (Artist & title only):** Give the song title and artist name. The agent fetches word-synced lyrics and Genius annotations automatically using the protocols in `AGENTS.md`.

During curation, the agent outputs an HTML review page with numbered lines for feedback rather than regenerating `.lrc` files on every revision. Final `.lrc` and `.makna.md` files are written once the lines are approved.

---

## The 3-Gate Pipeline

Every track goes through three gates defined in `AGENTS.md`:

### Gate 1: Lyric Extraction, Uncensoring & Genius Context
- Fetch word-by-word or syllable-synced lyrics following the source hierarchy.
- Scrape annotation IDs from the Genius lyrics page and fetch full annotation text via `https://genius.com/api/annotations/{id}` using browser headers.
- Break down each line across four lenses: beef/diss targets, double entendres/wordplay, street/social/financial references, and the artist's emotional state.
- Save all structure, uncensoring, and annotation findings to `notes/<slug>-genius.md`.
- Restore censored `*` tokens from NetEase/Kugou per token against the Genius transcript without shifting millisecond timestamps.

### Gate 2: Re-Authoring & Ghostwriting
- Adopt the first-person perspective of the MC on the mic (except for third-party samples such as news clips, movie dialogue, or voicemails).
- Write a **blind rewrite** in `work/<slug>-blind.md` from the concept and Genius subtext alone—ignoring English sentence structure—before drafting the final lines.
- Check concept reasoning, clear referents, and the mental image formed in Indonesian before locking a line.
- Keep the bar compact, singable, and natural in colloquial Indonesian (matching cadence, rhyme, and beat), avoiding calques, formal affixes, soap-opera/dubbing phrasing, or softened profanity.

### Gate 3: Pre-Save Audit & Curation
- Audit every line against the banned-word and calque rules in `AGENTS.md`, formal affix patterns (`ke-...-an`, `pe-...-an`, `-isasi`, `-itas`), daily-speech checks, line density, hook/chorus consistency, and standalone clarity without reading the English original.
- Flag uncertain lines upfront in the first draft (`v1`) for the curator.
- Before finalizing, verify with grep that zero `*` characters remain in the `.lrc` file and ensure `output/<slug>.makna.md` is complete.

---

## Lyric Source Hierarchy

When no lyric file is supplied, the agent searches sources in this order:

1. **NetEase Cloud Music (`yrc`)** — Primary source for millisecond word-level timing. Requires token-by-token uncensoring via Genius.
2. **Kugou Music (`krc`)** — First fallback (`Base64` → strip `krc1` header → `XOR` → `zlib`). Must check all available candidates and pick the one with complete word-level timestamps across all lines.
3. **QQ Music (`qrc`)** — Second word-sync fallback.
4. **LRCLIB (`syncedLyrics`)** — Last-resort line-by-line fallback when no public word-synced data exists.

---

## Output Format Example

Default Enhanced LRC output:

```lrc
[00:14.20]<00:14.20>I'm <00:14.40>straight <00:14.70>out <00:14.90>the <00:15.00>mud, <00:15.40>no <00:15.60>cap
[00:14.20](Gua beneran mulai dari nol, gak pake boong)
```

---

## Workspace Files

Depending on how far a track is in the pipeline, the methodology uses these paths:

```text
.
├── AGENTS.md                   # Single source of truth for rules, glossary, and protocols
├── notes/<slug>-genius.md      # Saved Genius annotations, structure, and uncensoring notes
├── work/<slug>-blind.md        # Concept-first blind Indonesian rewrites per unique line
└── output/
    ├── <slug>.lrc              # Final Indonesian Enhanced LRC
    └── <slug>.makna.md         # Companion meaning & translation rationale notes
```

If an agent session is compacted or interrupted mid-track, `AGENTS.md` instructs the agent to reload `AGENTS.md`, `notes/<slug>.md`, `notes/<slug>-genius.md`, `work/<slug>-blind.md`, and the track's audit notes from disk before editing any line.

---

## Example Output

Translations produced with this methodology are published as Indonesian lyric translation videos on TikTok: [@lyricllm](https://www.tiktok.com/@lyricllm).
