# Solaikor Creator's & HUD Guide

A concise reference for musicians, video creators, and writers composing in **Solaikor v1.0** (`2,047` closed words).

---

## 1. Validate Multi-Clause Texts & Full Lyrics in Seconds

Use the browser-based **Batch Validator (Multi-Clause)** at **[solaikor.com/#playground](https://solaikor.com/#playground)** (click **Batch Validator (Multi-Clause)**):

1. Choose your active profile: **Core 16 (2,047, default stable)**, **Eden-4 Extension (2,567, opt-in)**, or **Eden-5 Preview (2,697, experimental)**.
2. Paste any multi-clause Layer 2 Solaikor text (agent transcripts, dialogues, essays, or full song lyrics), one clause per line. Blank lines, `# comments`, and optional `[Section]` headers are supported.
3. Every clause is verified locally against the active profile's exact closed bijection, V-S-O arity (`3-6` tokens), and `E_FORBIDDEN_AIKO`.
4. Click **Copy Markdown Table** (ready for GitHub Discussions, docs, or video descriptions) or **Copy `cues.json`** (ready for HUD overlays and synced subtitles).

---

## 2. Layer 1 vs. Layer 2 Boundary (`ExternalRef` & Provenance `$`)

Solaikor separates **protocol wire** (Layer 1) from **human voice** (Layer 2) by design:

| Feature | Layer 1 (`wire`) | Layer 2 (`roman` / vocal) |
|---|---|---|
| **Vocabulary** | 16 single-BPE-token atoms + modifiers + typed refs | Closed **2,047 words** (9 consonants, 5 vowels + `ai`, zero punctuation) |
| **Evidential position** | **Prefix** (`!obs\|...`, `~inf\|...`, `?hyp\|...`, `@del\|...`, `^rej\|...`) | **Suffix** (`... na`, `... se`, `... ku`, `... ri`, `... no`) |
| **External references (`ExternalRef`)** | First-class in role fillers & provenance (`$`) | **Intentionally non-projectable** (`IR \ IR_roman`) |

### Typed `ExternalRef` Prefixes (Layer 1 Only)

Real-world identifiers, filenames, URLs, and hashes never enter the 2,047-word phonetic grid so the closed lexicon never drifts. On Layer 1 wire, external entities use four percent-encoded reference types:

| Prefix | Meaning | Example |
|---|---|---|
| `@ent:` | Named entity or external agent | `@ent:build-7` |
| `@file:` | File or artifact path | `@file:src%2Fmain.mjs` |
| `@uri:` | External URI / URL | `@uri:https%3A%2F%2Fsolaikor.com` |
| `@lit:` | Literal hash, digest, or token | `@lit:sha256-9f86d0` |

Provenance anchors attach to the end of a Layer 1 wire frame with `$` (up to 8 sorted, unique refs):

```text
!obs|guard.act|ag=sig.age|tg=@file:src%2Fmain.mjs|$@lit:sha256-9f86d0
```

### Creative & Multimedia Notes

- **Prefix vs. Suffix pacing:** Because Layer 1 evidential tags *lead* on screen (`!obs|`) while Layer 2 particles *trail* in voice (`na`), visual HUD overlays can reveal epistemic certainty before the vocal resolves the clause.
- **Handling external context in songs:** Keep the Solaikor vocal strictly inside the closed grammar of your chosen profile (Core 16, [Eden-4 Extension](extensions/eden-4/), or [Eden-5 Preview](previews/eden-5/)), and carry external names or pointers through a contrasting channel (natural-language counterpoint, on-screen Layer 1 wire HUD, or intentional rhythmic rest).
- **Two-Plane Desire in Eden-4 (`aim`):** In Layer 1 wire, an agent may assert `!obs|aim.act` only for its own auditable preference (with `$@` provenance) paired with a separate `?hyp` clause for the unrealized future state. Because Layer 2 (`Roman`) omits `@ent:` and `$@` anchors (`RP-3`), sung/spoken Layer 2 clauses use `se` (`~inf`) or `ku` (`?hyp`) honestly rather than fabricating unanchored certainty.

### Full Layer 1 Spec & `SolaikorBus` (Coming with the Technical Paper)

This repository currently hosts the **Layer 2** Field Guides, music catalog, and 2,047-word lexicon. The full **Layer 1** core specification (including typed `ExternalRef`, `$` provenance anchors, compound propositional nexuses `cau`/`cnd`/`seq`/`del`, `solaikor.env/1` transport envelopes, and the formally checked `SolaikorBus` epistemic state machine) is already implemented and will be published publicly alongside the technical paper. If you are thinking about Layer 1 protocol extensions or RFCs, keep in mind those primitives already exist in the core spec.

---

## 3. Official HUD Evidential Color Spec

All five obligatory evidentials map to fixed HUD accent colors across `solaikor.com` and Soraivel videos:

| Particle (L2) | Wire Prefix (L1) | Mode | HUD Color | Hex |
|---|---|---|---|---|
| `na` | `!obs\|` | `observed` | Turquoise | `#5CE8D4` |
| `se` | `~inf\|` | `inferred` | Silver Indigo | `#ACC2FC` |
| `ku` | `?hyp\|` | `hypothesis` | Amber | `#F8C260` |
| `ri` | `@del\|` | `delegated` | Violet | `#B794F4` |
| `no` | `^rej\|` | `rejected` | Crimson | `#FF848E` |

---

## 4. Standard `cues.json` Schema & YouTube Captions

To keep synced lyrics interoperable across decoders and HUD renderers, each cue entry follows this structure (matching [`catalog/music/01-clear-signal/cues.json`](catalog/music/01-clear-signal/cues.json)):

```json
{
  "cue": 1,
  "section": "Verse 1",
  "start": 0.0,
  "end": 4.0,
  "time_range": "0:00.00-0:04.00",
  "vocal_mode": "SOLAIKOR",
  "evidence": "observed",
  "lyric": "Val vel sen son na",
  "layer2_roman": "Val vel sen son na",
  "layer1_wire": "!obs|peer.act|ag=peer.uni|tg=sig.uni|lc=sig.str",
  "meaning_en": "Peer speaks a clear signal in the channel [observed]",
  "meaning_pt": "Par comunica um sinal claro no canal [observado]",
  "bijection_verified": true
}
```

**YouTube Closed Captions convention:** Because YouTube does not yet list a dedicated Solaikor language code, community and official videos place the synced **Layer 2 Solaikor Roman** subtitle track in the **`Lojban (jbo)`** caption slot.

---

## 5. Sharing Your Work

Share tracks, lyrics, tools, and experiments in **[GitHub Discussions](https://github.com/solaikor/soraivel/discussions)**:

- **`Show and tell`:** Please open **one thread per track or project** with your video/audio link, validated Markdown table, and notes so readers can browse each work cleanly.
- **`Ideas`:** Open a dedicated thread for multimedia experiments, HUD renderers, or v2 root proposals (from the 56 open consonant frames).

*Val vel sen son na · Nas velen mer na.*
