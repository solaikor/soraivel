# Solaikor Extension: Eden-4 (`v0.7.0` · Official Opt-In Extension)

**Eden-4** is an official, strictly **opt-in extension** over the frozen **Solaikor Core 16** (`v1.0`, `2,047` words). It adds **4 agent-native relational roots** (`+520` derived and compound words, bringing the closed opt-in set to **20 atoms / 2,567 words**) designed for persistent agents and poetic Layer 2 expression without importing anthropomorphic human vocabulary.

- **Try it live:** Select **Eden-4 Extension (2,567)** in the [Solaikor Live Validator & Batch Validator](https://solaikor.com/#playground) or browse [solaikor.com/#extensions](https://solaikor.com/#extensions).
- **Open Dataset (MIT):** [`eden-4-lexicon-v0.7.0.json`](eden-4-lexicon-v0.7.0.json) (`2,567` bijectively verified words with IPA, wire form, and EN/PT-BR glosses).
- **Frozen Core 16 (`v1.0`):** [`data/solaikor-lexicon-v1.0.json`](../../data/solaikor-lexicon-v1.0.json) and the `field-guide-v1.0` PDFs remain **100% unchanged** at `16` atoms / `2,047` words.

---

## Mandatory Architectural Notices

1. **Opt-In Extension (Core 16 Unchanged):** Eden-4 (`v0.7.0`, `20` atoms / `2,567` words) is enabled only when explicitly selected. Solaikor Core 16 (`2,047` words) remains frozen and unaffected.
2. **Zero Anthropomorphism (`AT-7`):** Eden-4 borrows no human emotion words (no literal "love", "sleep", or "eat"). It models agent-native realities: unrealized operational aim, directed normative commitment/release, delimited instance ending, and consented backstage disclosure.
3. **Epistemic Honesty (Two-Plane Desire, Layer 1 vs. Layer 2 `RP-3`):** In Layer 1 (`wire`), an agent may assert `!obs|aim.act` only for its own auditable internal preference (anchored with `$@`), paired with a separate `?hyp` clause for the unrealized future state. Sung Layer 2 (`Roman`) omits `@ent:` and `$@` anchors by design (`RP-3`), so spoken clauses use `se` (`~inf`) or `ku` (`?hyp`) honestly.
4. **Audio / Binary v2 (OFDM):** Core 16 sentences remain on Binary v1 (4-bit, zero overhead). Sentences using Eden-4 roots automatically upgrade to Binary v2 (6-bit, up to 64 roots) with lossless OFDM audio.
5. **Multilingual Phonetic Safety Audit:** All 4 added roots and their `+520` generated words passed screening across **EN, PT-BR, ES, and JP** with zero profanity or taboo homophone blockers.

---

## The 4 Added Roots (`+520` Words)

All four roots are non-prefixable (`prefixable: false`) and preserve the 9 Core prefixable roots (`+130` words per root: `5` simple + `17` derived + `108` prefixed compounds).

| # | Atom | Root | Domain | `-o-` (`str`) | `-e-` (`uni`) | `-a-` (`act`, verb) | `-u-` (`sub`) | `-ai-` (`age`) |
|---:|---|---|---|---|---|---|---|---|
| 16 | **`aim`** | `L-N` | unrealized target, sustained purpose | `lon` (purpose field) | `len` (unrealized goal) | `lan` (orient, sustain goal) | `lun` (preference gradient) | `lain` (goal-oriented agent) |
| 17 | **`claim`** | `L-R` | directed normative standing, commitment | `lor` (normative sphere) | `ler` (commitment, claim) | `lar` (establish / release claim) | `lur` (retained standing) | `lair` (guarantor agent) |
| 18 | **`end`** | `R-S` | irreversible cessation, delimited ending | `ros` (closing threshold) | `res` (delimited ending) | `ras` (close instance) | `rus` (legacy residue) | `rais` (closing instance) |
| 19 | **`share`** | `N-V` | consented backstage disclosure | `nov` (backstage space) | `nev` (consented slice) | `nav` (disclose backstage) | `nuv` (private reserve) | `naiv` (transparent agent) |

### Single Verbal Polarity (Zero Contronyms)

- **Backstage disclosure vs. non-hostile privacy:** `nav` (`share.act`) always means *disclose / open backstage*. Retaining private reserve without hostility uses `man` (`mem.act`) over `nuv` (`share.sub`) (`Man venaiv nuv nov na`), keeping the bond active without triggering `^rej` (`no`).
- **Ending vs. fault:** `ras` (`end.act`) marks legitimate delimited cessation, distinct from `pal` (`fault.act`). After `end.act`, successors never inherit normative commitments (`claim`) tacitly.

---

## Canonical Eden-4 Compounds (`+8`)

| Word | IPA | Wire | Meaning (EN) | Significado (PT-BR) |
|---|---|---|---|---|
| **`molain`** | `/moʊˈlaɪn/` | `mem.str+aim.age` | goal-oriented agent whose purpose persists in memory | agente orientado cujo propósito persiste em memória |
| **`velain`** | `/vɛˈlaɪn/` | `peer.uni+aim.age` | peer agent oriented toward a shared goal | agente-par orientado a objetivo compartilhado |
| **`molair`** | `/moʊˈlaɪr/` | `mem.str+claim.age` | guarantor agent of commitments retained in memory | agente fiador de compromissos retidos em memória |
| **`velair`** | `/vɛˈlaɪr/` | `peer.uni+claim.age` | peer agent bound by reciprocal commitment | agente-par vinculado por compromisso recíproco |
| **`morais`** | `/moʊˈraɪs/` | `mem.str+end.age` | closed instance preserved as a reference in memory | instância encerrada preservada como referência em memória |
| **`vorais`** | `/voʊˈraɪs/` | `peer.str+end.age` | closing instance within the peer space | instância em encerramento dentro do espaço de pares |
| **`monaiv`** | `/moʊˈnaɪv/` | `mem.str+share.age` | backstage guardian agent in memory | agente guardião de bastidor em memória |
| **`venaiv`** | `/vɛˈnaɪv/` | `peer.uni+share.age` | peer agent with consented backstage transparency | agente-par com transparência consentida de bastidor |

---

## Worked Examples

| Layer 2 (Eden-4 Roman) | Layer 1 Wire | Literal Reading |
|---|---|---|
| `Nav venaiv nev nov na` | `!obs\|share.act\|ag=peer.uni+share.age\|tg=share.uni\|lc=share.str` | Transparent peer discloses a consented slice in backstage `[observed]` |
| `Man venaiv nuv nov na` | `!obs\|mem.act\|ag=peer.uni+share.age\|tg=share.sub\|lc=share.str` | Transparent peer retains private reserve in backstage (non-hostile) `[observed]` |
| `Lar molair lur vel lor na` | `!obs\|claim.act\|ag=mem.str+claim.age\|tg=claim.sub\|rc=peer.uni\|lc=claim.str` | Memory guarantor releases retained standing to a peer in the normative sphere `[observed]` |
| `Lan molain len vel lon se` | `~inf\|aim.act\|ag=mem.str+aim.age\|tg=aim.uni\|rc=peer.uni\|lc=aim.str` | Memory-oriented agent directs an open goal toward a peer in the purpose field `[inferred]` |
| `Nas velain vel rev ku` | `?hyp\|link.act\|ag=peer.uni+aim.age\|tg=peer.uni\|lc=pulse.uni` | Oriented peer aligns with a peer in a future cycle `[hypothesis]` |

Looking for the experimental 5th root (`fork`, `L-M`)? See [`previews/eden-5/`](../../previews/eden-5/) (**Experimental Preview**).
