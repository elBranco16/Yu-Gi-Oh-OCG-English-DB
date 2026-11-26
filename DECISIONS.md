# DECISIONS.md — `ocg-standard-db` Precedents & Settled Rulings

Authoritative log of baseline policy rulings and resolved batch precedents for `ocg-standard-db` (**v2 Naming Baseline**, reset from pre-Stage 0 commit `9663984`). Agents must read this file alongside `STATUS.md` before running batches.

## How to Use This File
- **Before queuing or asking** about a borderline naming or terminology call, check whether a precedent already exists here or in `.agents/skills/translate-card-name/SKILL.md`.
- **When the user resolves `REVIEW_QUEUE.md` items**, append a compact `DEC-###` entry under `## Batch Precedents` before closing the sweep.
- **Superseding a ruling:** Mark replaced entries `Status: Superseded by DEC-###` and add the replacement entry cleanly.

---

## Baseline Project Rulings (v2)

### DEC-001 — Tier 3 Furigana Resolution (Coined Ruby vs. Pure-Japanese Double Meanings)
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl` (`ocg_name`)
- **Ruling:** Never combine kanji and ruby meanings into one bloated hybrid `ocg_name`:
  - **Tier 3a — Coined katakana / portmanteau ruby:** Always use the coined ruby alone (`天霆號アーゼウス` [`ネガロギアアーゼウス`] → `Negalogia AA-ZEUS`, never `Divine Arsenal AA-ZEUS - Sky Thunder`).
  - **Tier 3b — Pure-Japanese kanji/ruby puns:** If the official Step 1 TCG name cleanly translates **either** the printed kanji layer (`好敵手の記憶` [`とものきおく`] → `Memory of an Adversary`) **or** the spoken ruby layer (`Memory of a Friend`) without merging both, keep the TCG name. When Step 1 is discarded or absent, follow Step 2 (Yugipedia / YGOrganization), defaulting to the spoken ruby in Step 3.

### DEC-002 — Unified `融合` / `フュージョン` Archetype Mapping
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl`, `dump/cards.jsonl`
- **Ruling:** Map `融合` and `フュージョン` to a single lowercase-initial archetype (`yuugou_fyuujon` → `fusion`), matching both `Fusion` and `fusion` under `audit_archetypes.py --strict`. Preserve `"Fusion; Polymerization"` on `archetypes.archetype_id = 'yuugou_fyuujon'` (intentional one-off multi-variant `tcg_name`) and `"Polymerization"` on applicable card `tcg_name` fields.

### DEC-003 — `デーモン` Archetype (`Daemon`) vs. `悪魔族` Race (`Demon`)
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl`, `dump/terms.jsonl`, `dump/cards.jsonl`, `ocg_text`
- **Ruling:** Translate the `デーモン` archetype uniformly as `Daemon` across every member (`Daemon's Summon`, `Red Daemon's Dragon`), keeping `悪魔族` strictly distinct as `Demon` (race) in `ocg_text`.

### DEC-004 — Shared-Letter / Different-Ruby Archetype Splits & Natural Expansion Spacing
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl`, `dump/cards.jsonl`
- **Ruling:** Never leave colliding single-letter archetypes as bare letters; expand them per `dump/archetypes.jsonl` (`Ｃ` [`コクーン`] → `COCOON`, `Ｃ` [`チェーン`] → `CHAIN`, `Ｄ` [`ディフォーマー`] → `Deformer`). When abbreviated codes containing internal `－` expand into full English words, use natural spaces (`Ｄ－ＨＥＲＯ` → `Destiny HERO`, `Ｅ－ＨＥＲＯ` → `Evil HERO`, `Ｈ－Ｃ` → `Heroic Champion`, `Ｓ－Ｆｏｒｃｅ` → `Security Force`), keeping `-` only on unexpanded code prefixes or fixed compounds (`Ｘ－セイバー` → `X-Saber`, `Ｒ－ＡＣＥ` → `Rescue-ACE`).

### DEC-005 — v2 3-Step Candidate Waterfall & Post-`2013-07-31` YGOrganization Co-Authority
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** All `ocg_name` reviews (`archetypes.jsonl`, `series.jsonl`, `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`)
- **Ruling:** Inspect every entry with AI verification (never assuming empty Yugipedia `translated_names` guarantees TCG fidelity) in strict 3-step order:
  1. **Step 1 — Official TCG name:** Keep (with locked Priority 1 archetype/series/term swaps) across both Stage 0 and card tables whenever faithful to the OCG original (`Bamboo Sword` for `竹光`, `Wind-Up` for `ゼンマイ`, `Samurai` for `武士`/`もののふ`). Discard for censorship, arbitrary renames, dropped/added meaning, rule band-aids, or kanji+ruby hybrids.
  2. **Step 2 — Yugipedia + YGOrganization (`> 2013-07-31`):** When Step 1 is discarded or absent, evaluate Yugipedia—and for entries whose OCG debut is **after `2013-07-31`** (`ocg_date > "2013-07-31"`, Master OCG `cid >= 10730`, all Rush Duel cards, or earliest member debut for Stage 0), also check YGOrganization (`ygorganization.com`). If both exist, pass hard rules, and substantively differ after mechanical normalization, defer to **Bucket B (`REVIEW_QUEUE.md`)** with both candidates.
  3. **Step 3 — Custom translation:** Used only when neither Step 1 nor Step 2 yields a valid candidate.
  - **Bounded polish & anti-doubling:** Apply only the four bounded refinements in `translate-card-name` §2 (broken literalisms via Bucket B; real-word katakana etymology typos when OCG katakana itself is unclipped; intra-family compound spacing; and **generalized kanji + katakana same-word anti-doubling**, rendering the kanji half with an accurate synonym whenever paired with its exact katakana English equivalent, e.g. `竜`+`ドラゴン` → `Wyrm`+`Dragon`, `4077` `海月－ジェリーフィッシュ－` → `Sea Moon —Jellyfish—`). Respect the §5 **DO NOT TOUCH** guardrails.

### DEC-006 — Display-Name Romanization (`characters.jsonl` & Step 3 Romaji vs. Established Spellings)
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** `dump/characters.jsonl` and untranslated Japanese words in `ocg_name`
- **Ruling:** Use Modified Hepburn without macrons (`ou`/`oo` → `o`, `uu` → `u`, `aa` → `a`, `ii` → `i`, `ee` → `e`, keep `ei`; `n` before `b`/`m`/`p`, `n'` before vowels/`y`; `cch` before `ch`; `ぢ`/`づ` → `ji`/`zu`) for `characters.jsonl` (Given-Family order: `Yugi Muto`, `Jun'ya Kakizoe`) and **new Step 3 custom romanizations** (`Hokai`). **Do not rewrite** established TCG/Yugipedia/YGOrganization romanizations on archetypes, series, or cards (`Gouki`, `Ryu-Ge`, `Zektrike - Kou-ou`, `Yosenju` stay untouched).

### DEC-007 — Normal Monster Prose Flavor Text Review Boundary
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `ocg_text` on Normal Monsters (`cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`)
- **Ruling:** Hold Normal Monster prose flavor text containing any prose word overlapping a locked game term—both legacy TCG (`fairy`, `fiend`, `spell(s)`, `graveyard`, `zombie`, `tribute`, `pyro`, `aqua`, `banish`) and migrated OCG (`angel`, `demon`, `magic`, `cemetery`, `undead`, `release`, `flame`, `race`/`type`, `exclude`)—or Rush Duel series flavor references for case-by-case human approval. Mechanical `-Type` → `-Race` updates unambiguously referring to Monster Races may be applied automatically.

### DEC-008 — Paired Japanese Dashes Use Tight Paired Em Dashes (`—...—`)
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl` (`ocg_name`)
- **Ruling:** Convert Japanese paired dashes (`－...－`) into tight paired em dashes (` —Subtitle—`: space before opening `—`, no inner spaces, trailing space after closing `—` only before variant tags like `(Tag Force Special)`), unless `dump/archetypes.jsonl` locks a different substring (`Holy Barrier —Mirror Force—`, `Chaos Emperor Dragon —Envoy of the End—`).

### DEC-009 — Final-Item `-Race` Suffixing Policy
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `ocg_text` (`cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`)
- **Ruling:** Append `-Race` **only to the final race** in multi-race lists before `monster` and in `are <Race>` lists (`Beast-Warrior, Plant, Beast, and Insect-Race`).

### DEC-010 — Hands-Off Ultimate Card Text Mod Prose & `Cemetery(ies)` Standardization
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `ocg_text` (`cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`), `apply_text_mod.py`
- **Ruling:** Do **not** rewrite or paraphrase existing Ultimate Card Text Mod effect/ruling prose (preserve `Select`/`Choose` and `(s)` hedges). Standardize plural-hedge `Cemetery` as **`Cemetery(ies)`**; for brand-new card text drafts, use **`choose`** for non-targeting selection.

### DEC-011 — Core OCG Terminology Authority (`dump/terms.jsonl`) & Katakana Loanword Safeguard
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `dump/terms.jsonl`, `ocg_name`, `ocg_text`
- **Ruling:** `dump/terms.jsonl` is the single source of truth for core OCG game terms. Apply locked mappings **only when the Japanese source uses the underlying OCG term** (`魔法`, `天使`, `悪魔`, `アンデット`, `墓地`), **never** to katakana English loanwords (`フェアリー・ドラゴン` stays `Fairy Dragon`; `ゾンビキャリア` stays `Zombie Carrier`). `FLAME Flame-Race` and `WATER Water-Race` are intentional; `Reverse` / `Reverse Summon` applies strictly to `リバース` and `反転召喚`.

### DEC-012 — `overriden_check` Auto-Derived Yugipedia Divergence Flag
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`, `sync_db.py`, DB Studio
- **Ruling:** `overriden_check = 1` indicates `ocg_name` differs from Yugipedia's baseline translation (`0` = matches or unchecked default), maintained automatically by `python sync_db.py check` (without `--skip-yugipedia`) and Studio Save & Export, and set to `1` during offline `--skip-yugipedia` batches on clear Yugipedia divergences.

### DEC-013 & DEC-014 — Retired in v2
- **Status:** Superseded by `translate-card-name` §4.4 (commas in unspaced Japanese-order `[Title][Name]` compounds appear **strictly** after `of [Noun]` phrases such as `King of Wishes, Hope`, never via semantic "common-word proper name" guessing such as `Future King Hope` or `DDD Marksman King Tell`).

### DEC-015 — Mandatory Series-Name Incorporation When Present in Japanese Name
- **Date:** 2026-11-25
- **Status:** Active
- **Scope:** `cards.jsonl` (`card_series.jsonl`), `rush_cards.jsonl` (`rush_card_series.jsonl`), `dump/series.jsonl` (`ocg_name`)
- **Ruling:** Every card linked to a series in `card_series.jsonl` or `rush_card_series.jsonl` must incorporate `series.ocg_name` (stripping metadata suffixes such as `(Rush Duel series)`) **whenever** the card's Japanese name (`ja_base`/`ja_kana`) literally contains the series's Japanese name. Do not force the series name otherwise, and stop and ask if it conflicts with Priority 1 archetype substrings.

### DEC-016 — Empty `tcg_name` / `tcg_dub_name` Rename-Backfill Invariant
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`, `archetypes.jsonl`, `series.jsonl`, `characters.jsonl`, `sync_db.py`
- **Ruling:** `tcg_name` / `tcg_dub_name` is `null` whenever identical to `ocg_name`. An empty value therefore means **"the official TCG/dub name equals the current `ocg_name`"**—so renaming any row whose `tcg_name`/`tcg_dub_name` was `null` **must** copy the old `ocg_name` into that column (clearing back to `null` if a later rename matches it again). Enforced by `python sync_db.py diff-ids` (`--allow-null-tcg <pk>` only for verified OCG-only rows).

---

## Batch Precedents (v2)

*(Append newly settled `DEC-017+` rulings here as `REVIEW_QUEUE.md` sweeps are resolved.)*
