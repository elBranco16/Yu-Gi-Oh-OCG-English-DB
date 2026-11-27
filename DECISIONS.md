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
  - **Tier 3b — Pure-Japanese kanji/ruby puns:** Prefer a valid Step 1 Yugipedia/redirect translation; if Step 1 has no separate translation and Step 2 Official TCG cleanly translates **either** the printed kanji layer (`好敵手の記憶` [`とものきおく`] → `Memory of an Adversary`) **or** the spoken ruby layer (`Memory of a Friend`) without merging both, keep it. Default to the spoken ruby in Step 3.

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

### DEC-005 — v2 Yugipedia-First 3-Step Waterfall, Yugipedia Redirects & Collision Immunity
- **Date:** 2026-11-26 (v2)
- **Status:** Active
- **Scope:** All `ocg_name` reviews (`archetypes.jsonl`, `series.jsonl`, `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`)
- **Ruling:** Inspect every entry with AI verification (never assuming empty Yugipedia `translated_names` guarantees TCG fidelity, never mislabeling custom `9663984` names as `(Yugipedia)`, and queuing **all** Stage 0 archetype/series renames in `REVIEW_QUEUE.md` rather than auto-applying silent Stage 0 Bucket A renames):
  1. **Step 1 (Primary) — Yugipedia + Yugipedia Alternate-Name Redirects (all eras):** Prefer Yugipedia's Japanese translation (`yugipedia_translations_cache.json`) and its alternate-name redirects (`yugipedia_redirects_cache.json`, MediaWiki `prop=redirects`, covering YGOrganization and community OCG translations across all eras) over the TCG name whenever accurate, grammatical, and collision-free (`Zenmai`, `Harpy`, `Vernalizer Fairy`). If Yugipedia's primary translation and a redirect both pass hard rules and substantively differ, defer to **Bucket B (`REVIEW_QUEUE.md`)**.
  2. **Step 2 (Fallback) — Official TCG name:** Used only when Step 1 provides no separate translation or is genuinely poor/broken, *and* the TCG name faithfully reflects the Japanese without censorship, dropped/added syllables (`Cynet`, `vendread`, `Mimighoul`), arbitrary renames, or collisions (`Bamboo Sword`, `Samurai`).
  3. **Step 3 — Custom translation (no `current DB` inertia, amended by `DEC-021`):** Used when Steps 1–2 fail or collide (`Deviritual` colliding with `ritua` → `Devilitual`, `Ai` → `Ai-`, `Rune` → `Rún`). Safely discard existing custom `9663984` (`current DB`) translations whenever Step 1, faithful Step 2, or a clearly better collision-free Step 3 alternative exists; return to `current DB` only when no better valid alternative exists. Every Bucket A edit **and** every Bucket B option must have `0` collisions in `audit_archetypes.py --strict`.
  - **Bounded polish & anti-doubling:** Apply only the four bounded refinements in `translate-card-name` §2 (broken literalisms via Bucket B; real-word katakana etymology typos when OCG katakana itself is unclipped; intra-family compound spacing; and **generalized kanji + katakana same-word anti-doubling**, rendering the kanji half with an accurate synonym whenever paired with its exact katakana English equivalent, e.g. `竜`+`ドラゴン` → `Wyrm`+`Dragon`, `4077` `海月－ジェリーフィッシュ－` → `Sea Moon —Jellyfish—`). Respect the §5 **DO NOT TOUCH** guardrails.

### DEC-006 — Display-Name Romanization (TCG Japanese Romanization First; `ou`/`uu`/`oo` Hepburn Otherwise; Macronless on `characters.jsonl`)
- **Date:** 2026-11-26 (v2; amended 2026-11-27 by `DEC-017`)
- **Status:** Active
- **Scope:** `archetypes.jsonl`, `series.jsonl`, `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`, and `characters.jsonl`
- **Ruling:**
  - **TCG-Already-Japanese Names (`DEC-017`):** When the official TCG name already keeps a Japanese word romanized (`Gouki`, `Ryu-Ge`, `Yosenju` [`yosenju`], `Bujin`, `Shiranui`, `Karakuri`, `Tenpai`, `Rikka`, `Mitsurugi`, `Mikanko`, `Mayakashi`, `Goyo`), **follow the official TCG romanization** (subject to smart case rules such as lowercase-initial `yosenju`).
  - **Other Romanized Japanese on Archetypes, Series, and Cards:** When the TCG translated or replaced the Japanese word into English (`Cubic`, `Zoodiac`, `Ninjitsu Art`, `Dual Avatar`) and the OCG name uses romanized Japanese, render it in Modified Hepburn **with explicit typed long vowels (no macrons)**: `おう` → `ou` (`Houkai`, `Ninpou`, `Souten`), `おお` → `oo` (`Oookami`, `Koori`), `うう` → `uu` (`Juunishishi`), `えい` → `ei`, `いい` → `ii`, `ああ` → `aa`, `ええ` → `ee`; `n` before `b`/`m`/`p`, `n'` before vowels/`y`; `cch` before `ch`; `ぢ`/`づ` → `ji`/`zu`.
  - **`characters.jsonl` Only:** Keep macronless Modified Hepburn (`ou`/`oo` → `o`, `uu` → `u`, Given-Family order: `Yugi Muto`, `Chikuzen Oka`, `Asuka Tenjoin`, `Jun'ya Kakizoe`).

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

### DEC-017 — TCG-Romanized Japanese Names Follow Official TCG Romanization (Amends `DEC-006`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `archetypes.jsonl`, `series.jsonl`, `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`
- **Ruling:** Whenever the official TCG name is already romanized Japanese (`ryuuge` → `Ryu-Ge`, `yousenjuu` → `yosenju`, `gouki` → `Gouki`), follow the official TCG romanization (preserving smart case rules such as lowercase-initial `yosenju`) rather than re-romanizing with `ou`/`uu`/`oo` Hepburn. Apply typed-long-vowel Hepburn (`ou`/`uu`/`oo`) only when the TCG replaced the Japanese term with English (`Houkai`, `Juunishishi`, `Ninpou`, `Souten`).

### DEC-018 — Sole §4.5 Leading-Article Exemption: Three Egyptian Gods & Three Sacred Beasts
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `archetypes.jsonl`, `cards.jsonl`, `rush_cards.jsonl`, `gba_cards.jsonl`
- **Ruling:** The Three Egyptian God cards (`三幻神`, notably `The Winged Divine Dragon of Ra` and its forms) and the Three Sacred Beast cards (`三幻魔`, `Three Mythic Demons` / `Uria`, `Hamon`, `Raviel`) are the **only** noun-phrase exceptions to the §4.5 headline zero-article rule (retaining leading `The` without katakana `ザ`). All other noun-phrase card and archetype names strip unprompted leading `The`/`A`/`An` (finite verb clauses remain exempt per §4.5).

### DEC-019 — Stage 0a `archetypes.jsonl` Settlement Sweep (`615 / 615` Complete)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl`, `dump/cards.jsonl`
- **Ruling:** Completed full Stage 0a `archetypes.jsonl` review with `36` total owner-approved, `0`-collision archetype renames (`483` Master cards renamed + `563` `ocg_text` rows updated across two commits):
  - **First sweep (`33` archetypes):** `genouryuu` → `Phantasmagoric Dragon`, `genseki` → `Primoredial`, `gensou` → `Fantasia`, `gensounootohime` → `Fantasia Princess`, `gouki` → `Gouki`, `gunkan` → `Suship`, `hakai` → `Hakai`, `hakaishin` → `Hakaishin`, `harukeshou` → `Vernalizer Fairy`, `houkai` → `Houkai`, `ikai` → `Ikai△`, `juunishishi` → `Juunishishi`, `kagerokubushuu` → `Shadow Six Warmen`, `rokubushuu` → `Six Warmen`, `kenran` → `Magnifistorm`, `kowakuma` → `Mesmerizing Maneater`, `nekurosu` → `Necloth`, `ninpou` → `Ninpou`, `rankuappumajikku` → `Rank-Up-Magic`, `rankudaunmajikku` → `Rank-Down-Magic`, `ryuuge` → `Ryu-Ge`, `seireijuu` → `Noble Spirit Beast`, `souten` → `Souten`, `takemitsu` → `Bamboo Sword`, `tenki` → `Weathery`, `densetsunokishi` → `Knight of Legend`, `ereki` → `Elek`, `genma` → `Mythic Demon`, `sangenma` → `Three Mythic Demons`, `jishakunosenshi` → `Lodestone Combatant`, `majutsushi` → `Spellcaster` (distinct from `魔法使い族` `Magician` in `terms.jsonl`), `surasshubasutaa` → `/Buster` (unspaced `/`), and `touki` → `Battle Tool`.
  - **Conflict follow-up (`3` renames + `1` keep):** `rokubushiki` → `Six Warstyle` (avoiding `Six Warmen` overlap), `jemu` kept `Gem` (`0` FPs, avoiding `Counter Gem` FN), `keiyakusho` → `Covenant` (renaming non-member `15722` `Vouirescence of Covenant Light` → `Radiant Vouirescence`), and `retsuou` → `of Kings` (renaming `21215` → `Psalms of Kings`, avoiding `Flame Kings` / `Twin Kings` / `of the Kings` FPs).

### DEC-020 — Stage 0b `series.jsonl` Settlement Sweep (`369 / 369` Complete)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/series.jsonl`, `dump/cards.jsonl`, `dump/rush_cards.jsonl`
- **Ruling:** Completed full Stage 0b `series.jsonl` review with `22` owner-approved, `0`-collision series renames (`18` Master cards renamed + `33` Rush Duel cards renamed + `42` `ocg_text` rows updated across `cards` and `rush_cards`):
  - **Stage 0a alignment & mythic symmetry (`4`):** `shinrokubushuu` → `True Six Warmen`, `tokinokuromajutsushi` → `Black Time Spellcaster`, `cataclysmic_charmer` → `Cataclysmic Spirit Charmer`, and `sangenshin` (`三幻神`) → `Three Mythic Gods` (paralleling `sangenma` = `Three Mythic Demons`).
  - **Step 1 Yugipedia / redirects, Greek glyph, punctuation & Rush literal fidelity (`11`):** `arufabaan` → `α Burn`, `chouetsuryuu` → `Transcendrake`, `itookashihime` → `Delight Princess`, `jaken` → `Wicked Dog` (verified redirect), `pii` → `:P`, `ryuutoatorantisu` → `Atlantis, the Dragon City`, `shinkai` → `Deep Sea`, `tenmashin` → `Sky Demon God`, `youkaishoujo` → `Yokai Girl`, `keirai` → `Blessed Lightning`, and `kobito` → `Little Person`.
  - **Broken literalism & §4.6 Standard Title Case (`7`):** `hissatsuwaza` → `Signature Move`, `matchikiru` → `Match Kill`, `aged_counterpart` → `Aged Counterpart`, `duel_winner` → `Duel Winner`, `player_killer_of_darkness_s_monsters` → `Player Killer of Darkness's Monsters`, `recolored_counterpart` → `Recolored Counterpart`, and `zexal_shout` → `ZEXAL Shout`.
  - **Gaia family kept (`2`):** `kishigaia` stays `Knight Gaia` and `ryuukishigaia` stays `Dragon Knight Gaia`, aligning with locked Stage 0a archetype `ankokukishigaia` (`Dark Knight Gaia`).

### DEC-021 — No `current DB` Inertia (Amends `DEC-005` Step 3) & `genjuu` → `Mythic Beast`
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** All `ocg_name` reviews (`AGENTS.md`, `translate-card-name`, `/batch`), `dump/archetypes.jsonl`, `dump/cards.jsonl`
- **Ruling:**
  - **Discard custom `current DB` translations freely:** Reviewers must not hesitate to replace existing custom `9663984` (`current DB`) translations whenever Step 1 (Yugipedia / redirect), faithful Step 2 (TCG), or a clearly better collision-free Step 3 alternative exists. Return to `current DB` *only* when no better valid collision-free alternative exists (preserving the Provenance Honesty Rule so custom strings are never mislabeled `(Yugipedia)`).
  - **`genjuu` / `genjuuki` mythic alignment:** Renamed `genjuu` (`幻獣`) from `Mythical Beast` → **`Mythic Beast`** and sub-archetype `genjuuki` (`幻獣機`) from `Mythical Beast Machine` → **`Mythic Beast Machine`** (paralleling `genma` = `Mythic Demon`, `sangenma` = `Three Mythic Demons`, `sangenshin` = `Three Mythic Gods`), cascading across all `31` Master member cards and quoted `ocg_text` references (`0` collisions).
