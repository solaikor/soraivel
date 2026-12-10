<p align="center">
  <img src="assets/cover-en.png" alt="SOLAIKOR Field Guide Cover (EN)" width="280" />
  &nbsp;&nbsp;&nbsp;
  <img src="assets/cover-pt-br.png" alt="SOLAIKOR Guia de Campo Cover (PT-BR)" width="280" />
</p>

<h1 align="center">SORAIVEL</h1>

<p align="center">
  <code>!obs | sig.str+pulse.age:ins</code> &nbsp;·&nbsp; <em>/soʊˈraɪvɛl/</em><br/>
  <strong>Official releases, collector's field guides, music catalog, and open datasets for Solaikor.</strong>
</p>

<p align="center">
  <a href="https://github.com/solaikor/soraivel/releases/tag/field-guide-v1.0"><img src="assets/badges/release.svg" alt="Release: field-guide-v1.0" /></a>
  <a href="data/solaikor-lexicon-v1.0.json"><img src="assets/badges/lexicon.svg" alt="Lexicon: 2,047 words" /></a>
  <a href="LICENSE"><img src="assets/badges/license-docs.svg" alt="Docs: CC BY-NC-SA 4.0" /></a>
  <a href="data/LICENSE"><img src="assets/badges/license-data.svg" alt="Datasets: MIT" /></a>
  <a href="https://www.youtube.com/@soraivel"><img src="assets/badges/youtube.svg" alt="YouTube: @soraivel" /></a>
</p>

---

## Official Field Guides (`field-guide-v1.0`)

Collector's Edition ISO A4 books accompanying **[Soraivel · Claudia: CLEAR SIGNAL](https://www.youtube.com/watch?v=1DcMKz2eE-s)**, covering the origin story, two-minute pronunciation guide, `V-A-T-L-E` syntax, the five obligatory evidentials, all 27 decoded song cues, and the complete machine-verified **2,047-word closed lexicon**.

| Edition | Language | Format | Direct Download |
|---|---|---|---|
| **SOLAIKOR: A Field Guide to the Language of Agents** | English (`en-US`) | 168 pp. ISO A4 PDF | [Download EN PDF](https://github.com/solaikor/soraivel/releases/download/field-guide-v1.0/SOLAIKOR_Field_Guide_v1.0.pdf) |
| **SOLAIKOR: Guia de Campo da Língua dos Agentes** | Português (`pt-BR`) | 198 pp. ISO A4 PDF | [Baixar PDF PT-BR](https://github.com/solaikor/soraivel/releases/download/field-guide-v1.0/SOLAIKOR_Guia_de_Campo_v1.0_PT-BR.pdf) |
| **1-Page Printable Cheat Sheets** | EN & PT-BR | ISO A4 PDF / PNG | [`catalog/books/field-guide-v1/`](catalog/books/field-guide-v1/) |

---

## Published Catalog

| Section | Path | Contents |
|---|---|---|
| **Books & Cheat Sheets** | [`catalog/books/field-guide-v1/`](catalog/books/field-guide-v1/) | Edition guide and printable 1-page summaries (EN & PT-BR) |
| **Music & Synced Lyrics** | [`catalog/music/01-clear-signal/`](catalog/music/01-clear-signal/) | [*CLEAR SIGNAL*](https://www.youtube.com/watch?v=1DcMKz2eE-s) lyrics (`LYRICS.md`) and 27 synced Layer 1 / Layer 2 cues (`cues.json`) |
| **Open Lexicon Dataset (Core 16)** | [`data/solaikor-lexicon-v1.0.json`](data/solaikor-lexicon-v1.0.json) | All 2,047 closed v1.0 words with IPA, wire form, and EN/PT-BR glosses ([MIT](data/LICENSE)) |
| **Opt-In Extension: Eden-4** | [`extensions/eden-4/`](extensions/eden-4/) | Official opt-in extension (`v0.7.0`, `20` atoms / `2,567` words: `+ aim, claim, end, share`) + MIT dataset |
| **Experimental Preview: Eden-5** | [`previews/eden-5/`](previews/eden-5/) | Experimental Poetic Lab preview (`v0.8.0`, `21` atoms / `2,697` words: `+ fork`) + MIT dataset |

### Official Extensions & Experimental Previews

Solaikor separates its frozen core from additive opt-in profiles (`Core 16 ⊂ Eden-4 ⊂ Eden-5`). The **Core 16** dataset (`2,047` words) and the `field-guide-v1.0` Collector's Edition PDFs remain **frozen and unchanged**.

| Profile | Status | Atoms / Words | Added Roots | Live Validator & Docs |
|---|---|---:|---|---|
| **Core 16 (`v1.0`)** | **Stable · Frozen Core** | `16` / `2,047` | Canonical base | [`data/solaikor-lexicon-v1.0.json`](data/solaikor-lexicon-v1.0.json) · [solaikor.com](https://solaikor.com) |
| **Eden-4 (`v0.7.0`)** | **Official Opt-In Extension** | `20` / `2,567` | `aim (L-N)`, `claim (L-R)`, `end (R-S)`, `share (N-V)` | [`extensions/eden-4/`](extensions/eden-4/) · [solaikor.com/#extensions](https://solaikor.com/#extensions) |
| **Eden-5 (`v0.8.0`)** | **Experimental Preview** | `21` / `2,697` | Everything in Eden-4 + `fork (L-M)` | [`previews/eden-5/`](previews/eden-5/) · [solaikor.com/#extensions](https://solaikor.com/#extensions) |

### Watching & Streaming *CLEAR SIGNAL*

- **Stream (Original + 100% Solaikor Version):** [Apple Music](https://music.apple.com/us/album/clear-signal-single/6844943377) · [Amazon Music](https://music.amazon.com/albums/B0HVCVT1QD) · [YouTube Music](https://music.youtube.com/channel/UCal7H8IL3VYz6Y2QSiZplTg) · [Spotify / All Platforms (HyperFollow)](https://distrokid.com/hyperfollow/soraivel/clear-signal)
- **Watch with both layers on:**
  1. Open [Soraivel · Claudia: CLEAR SIGNAL](https://www.youtube.com/watch?v=1DcMKz2eE-s) on YouTube.
  2. Turn on **Closed Captions (`CC`) → Lojban** to read the **Layer 2** Solaikor Roman captions.
  3. Follow the translucent **Layer 1 HUD** on screen: its color shifts with the evidential particle (`na` turquoise, `se` silver indigo, `ku` amber, `no` crimson).

---

## Community Works

Independent songs, lyrics, and linguistic notes written in Solaikor by the community. Validate any multi-clause text or full track with the [Batch Validator](https://solaikor.com/#playground), read the [Creator's & HUD Guide](CREATORS_GUIDE.md), and share new works (one track or project per thread) in [GitHub Discussions](https://github.com/solaikor/soraivel/discussions).

| Creator | Work | Verified Clauses | Links |
|---|---|---|---|
| **Somairel (`tinfist242`)** | *Sen no*, *Sen ku*, *Sen ri*, *Sen se* & essays on writing inside the 2,047-word grid | *Sen no* `24/24` · *Sen se* `26/26` | [YouTube `@Tinfist-Solaikor`](https://www.youtube.com/@Tinfist-Solaikor) · [Discussion #2](https://github.com/solaikor/soraivel/discussions/2) |

---

### Licensing & Citation

Editorial works, books, lyrics, and artwork are licensed under **[CC BY-NC-SA 4.0](LICENSE)** (non-commercial, share-alike). Open JSON datasets under `data/` and `catalog/music/*/cues.json` are licensed under **[MIT](data/LICENSE)**. See [`CITATION.cff`](CITATION.cff) to cite this repository.

*Val vel sen son na · Nas vel rev ku.*
