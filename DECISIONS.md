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
  - **Gaia family kept (`2`):** `kishigaia` stays `Knight Gaia` and `ryuukishigaia` stays `Dragon Knight Gaia`, aligning with locked Stage 0a archetype `ankokukishigaia` (`Dark Knight Gaia`). *(Superseded by `DEC-040`: Gaia family renamed to `Gaia the …` order.)*

### DEC-021 — No `current DB` Inertia (Amends `DEC-005` Step 3) & `genjuu` → `Mythic Beast`
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** All `ocg_name` reviews (`AGENTS.md`, `translate-card-name`, `/batch`), `dump/archetypes.jsonl`, `dump/cards.jsonl`
- **Ruling:**
  - **Discard custom `current DB` translations freely:** Reviewers must not hesitate to replace existing custom `9663984` (`current DB`) translations whenever Step 1 (Yugipedia / redirect), faithful Step 2 (TCG), or a clearly better collision-free Step 3 alternative exists. Return to `current DB` *only* when no better valid collision-free alternative exists (preserving the Provenance Honesty Rule so custom strings are never mislabeled `(Yugipedia)`).
  - **`genjuu` / `genjuuki` mythic alignment:** Renamed `genjuu` (`幻獣`) from `Mythical Beast` → **`Mythic Beast`** and sub-archetype `genjuuki` (`幻獣機`) from `Mythical Beast Machine` → **`Mythic Beast Machine`** (paralleling `genma` = `Mythic Demon`, `sangenma` = `Three Mythic Demons`, `sangenshin` = `Three Mythic Gods`), cascading across all `31` Master member cards and quoted `ocg_text` references (`0` collisions).

### DEC-022 — Stage 1 Round 1 Bucket B Settlement Sweep (`#1`–`#17`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `17` Bucket B items from Stage 1 Round 1 (Batches 1–8; `13` renames, `1` `tcg_name` backfill, `3` keeps; `0` collisions) and locked the following reusable family precedents:
  - **`琰魔竜` → `Enma Dragon` (`12078` + `10842`/`12079`/`12080` family):** Render `琰魔竜` as **`Enma Dragon`** (dropping legacy censored `Fiend` and unprompted ` - `; avoids `hougyoku` `Jewel` collision in Yugipedia's `Jeweled Demon Dragon`), yielding `12078` → `Enma Dragon Red Daemon Abyss`.
  - **Novel `騎士`+`ナイト` anti-doubling (`1C.4`):** `20191` `鎧騎士竜－ナイト・アームド・ドラゴン－` → `Armored Cavalier Wyrm —Knight Armed Dragon—`.
  - **Collision-free TCG/custom fallbacks over `woriaa`/`papetto` FPs (`DEC-021`):** `5645` `アマゾネスの聖戦士` → `Amazoness Paladin` (`TCG`), `17612` `アマゾネスの戦士長` → `Amazoness War Chief` (`TCG`), `17985` `暗黒界の傀儡` → `Dark World Marionettes` (matching `13289` `Star Relic Marionettes`).
  - **Step 1 redirects & family alignment:** `23340`–`23342` `Ars Magna of Infinity and Finity` / `of Purification and Corruption` / `of Unification and Separation` (preserving JA pair order), `21465` `Divine Arts Academic City Artmegia`, `12323` `Assault Black Feather - Chidori the Rain Sprinkling`, `12446` `Assault Black Feather - Sayo the Rain Hider`, `21140` `Kurikulink @Ignister`, and `21409` `Dark Knight Gaia in the Soul` (post-modifying locked `Dark Knight Gaia`).
  - **Keeps & portmanteau preservation:** Keep `11044` `Artifact - Akhilleus`, `11101` `Artifact Theosophy`, `20814` `Abyssteam` (preserving unspaced Abyss portmanteau + double pun), and `5284` `Amazoness Swordswoman` (with `tcg_name` backfilled to `"Amazoness Swords Woman"`).

### DEC-023 — Stage 1 Round 2 Bucket B Settlement Sweep (`#1`–`#4`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** Resolved all `4` Bucket B items from Stage 1 Round 2 (Batches 9–12; `4` renames, `0` keeps; `0` collisions) and locked these reusable family precedents:
  - **`蛮` → `Savage` when Yugipedia's `Barbarian` collides with the `baabarian` archetype:** `10531` `ＢＫ 拘束蛮兵リードブロー` → `Burning Knuckler Bound Savage Lead Blow` (matching `12160` `Sinful Savage Wyrm - Buster Dragon`; seed-only `:` and ` - ` stripped).
  - **Yugipedia primary over a same-sound redirect when it matches the TCG:** `11038` `ＢＫ ベイル` → `Burning Knuckler Veil` (not redirect `Bail`).
  - **Bee Force / Black Feather `[Name] the [Epithet]` family lock (`§4.1`):** `14575` → `Bee Force - Big Ballista the Armageddon` (Yugipedia primary over redirect `the Final Battle`); `9092` `ＢＦ－二の太刀のエテジア` → `Black Feather - Etesian the Second Sword` (Yugipedia redirect over the broken primary literalism `of Two Tachis`, `1C.1`).

### DEC-024 — Stage 1 Round 3 Bucket B Settlement Sweep (`#1`–`#9`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `ocg_text`)
- **Ruling:** Resolved all `9` Bucket B items from Stage 1 Round 3 (Batches 13–20; `15` renames, `0` keeps, `1` external `ocg_text` cascade on `11880`; `0` collisions). Reusable precedents:
  - **Single-`－` `[Epithet]－[Name]` templates follow Yugipedia/TCG `Name, the Epithet` order (`§4.1`) when both agree:** `22716` → `Blue-Eyes White Dragon, the White Mythic Beast` (locked `genjuu` `Mythic Beast` for Yugipedia's `Phantom Beast`), `23568` → `Blue-Eyes Ultimate Dragon, the God-Surpassing Servant`.
  - **`心` → `Mind` when Yugipedia's `Heart` collides with the `heart` archetype:** `20480` → `Blue-Eyes in the Mind`.
  - **`霊術－「X」` family translates the quoted kanji per Yugipedia:** `6439` → `Spirit Earth Art - "Iron"`. Siblings in later batches follow the same rule (`6440` `"Mallow"`, `6441` `"Crimson"`, `6442` `"Elegance"`, `10100` `"Holiness"`, `15407` `"One Ring"`, `7469` `"Greed"`, keeping the locked `Spirit … Art` strings).
  - **Superheavy Samurai romanized names keep Yugipedia/family short-vowel spellings (owner ruling, overrides `DEC-006` `ou`/`uu` for this family):** `12599` → `Superheavy Samurai Soul Chusai`, `11527` → `Superheavy Samurai Kagebo-C`, `13136` → `Superheavy Steam Oni Tetsudo-O`, `18657` → `Superheavy Samurai DoC-N` (letter puns preserved; seed-only ` - ` stripped).
  - **Yugipedia translation over a romanized custom name:** `23318` `魔降雷` → `Demon Descent Lightning`.
  - **`§4.4` of-comma also applies to spaced `[Title of Noun] [Name]`:** `11149` / `11881` / `11887` → `Knight of Legend, Timaeus` / `Critius` / `Hermos`.
  - **Doubled Virtual World names follow the katakana:** `15522` `凰々` (`ファンファン`) → `Virtual World Fenghuang - Fanfan`.
  - **Same-template family spelling follows the katakana:** Deathtoy `シザー` → `Scissor` (`11378` `Deathtoy Scissor Bear`, `11617` `Deathtoy Scissor Tiger`, matching `11379` `Deathtoy Scissor Wolf`).

### DEC-025 — Stage 1 Round 4 Bucket B Settlement Sweep (`#1`–`#4`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `ocg_text`)
- **Ruling:** Resolved all `4` Bucket B items from Stage 1 Round 4 (Batches 21–24; `4` renames, `0` keeps; `0` collisions). Reusable precedents:
  - **Yugipedia agent-noun primary over a literal `の` redirect:** `19853` `原罪のディアベルゼ` → `Diabellze the Original Sinner` (paralleling `21148` `Diabellstar the Sin Adjudicator`).
  - **Deformer romanized onomatopoeia stays romanized, with `DEC-006` Hepburn (owner ruling over Yugipedia's translated `Slingshot`):** `8016` `Ｄ・パッチン` → `Deformer Pacchin` (`cch` before `ch`), matching romanized family coinages (`Chakkan`, `Remocon`, `Cleanen`).
  - **`Change` collides with the `change` archetype → verbatim Yugipedia redirect over a custom avoider (`DEC-021`):** `12012` `ＤＤＤの契約変更` → `DDD Contract Modification`.
  - **DDD `[ＤＤＤ][X王][Name]` family lock (`§4.1`) overrides a lone Yugipedia `Name the Title` order:** `22136` → `DDD Saint Sage King Alfred`, matching ~30 `DDD X King Name` siblings (`DDD Marksman King Tell`).
  - **Batch 21–24 Bucket A conventions (now settled):** Deformer `・` → space with no ` - ` (`Deformer Mobahon`); seed-only ` - ` stripped across DD/DDD `[X King][Name]` names; Yugipedia `D/D/D/D` → `DDDD` (extending locked `DD`/`DDD`); dragma/Diabell `Name, the Epithet` order per `DEC-024`.

### DEC-026 — Stage 1 Round 5 Bucket B Settlement Sweep (`#1`–`#15`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `15` Bucket B items from Stage 1 Round 5 (Batches 25–32; `14` renames, `1` keep [`19377` `Oath Emblema`], `1` external `ocg_text` cascade on `20232` `Millennium Cross`; `0` collisions). Reusable precedents:
  - **`冀望皇` / `希望皇` `hoopu` collision avoidance & `[Title of Noun], [Name]` order (`11133`, `23366`):** Render `冀望皇` as **`King of Wishes`** (matching `希望皇` `King of Wishes, Hope`) in Japanese `[Title], [Name]` order with `§4.4` `of`-comma (`Chaos Xyz: King of Wishes, Barian`; `Chaos Xyz King Wyrm of Wishes, Chaos Barian Dragon`).
  - **`四天の龍` cycle template (`22730` + upcoming `22702`/`22728`/`22729`):** Use verified Yugipedia redirect **`[Name] of the Four Heavenly Dragons`** (`Dark Rebellion Xyz Dragon of the Four Heavenly Dragons`) over appositive `, Four Heavenly Dragons`.
  - **`幻の` avoiding `fantomu` (`Phantom`) collision (`20212`):** **`Illusory Summoned God Exodia`** (stripping seed-only ` - ` to align with `5012` `Summoned God Exodia`).
  - **`Emblema` family (`19377`, `20242`):** Keep `[Noun] Emblema` order (`Oath Emblema`) with literal `贖い` → **`Atonement Emblema`**.
  - **Enneacraft printed Latin letters & redirects (`21947`, `21952`):** Preserve every printed Latin letter in `ja_base` after dropping silent Greek letters (`Enneacraft - Asta.PIXIEA`, `tcg_name` backfilled to `Enneacraft - Asta.PIXEA`); prefer verified redirect `Enneacraft - Rebirth` over TCG portmanteau `Reverth`.
  - **Novel `1C.4` anti-doubling (`20038`, `20410`):** `呪`+`カースド` → **`Accursed`+`Cursed`** (`Accursed Flame King Burst Cursed`); `影絵`+`シャドー` → **`Silhouette`+`Shadow`** (`Entermage Silhouette Artist - Shadow Maker`).
  - **Chinese-Pinyin tone marks (`14728`):** Strip stray tone diacritics (`Handsome Flame Star - Xiang Qing`).
  - **Entermage / Entermate Step 1 choices (`11960`, `11218`, `12401`, `12403`):** `Entermage Plushfire`, closed-portmanteau redirect `Entermate Kaleidoscorpion` (matching `Guitartle`/`Plusturtle`), `Entermate Gongcat`, and `Entermate Barrier Balloon Tapir`.

### DEC-027 — Stage 1 Round 6 Bucket B Settlement Sweep (`#1`–`#4`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `ocg_text`)
- **Ruling:** Resolved all `4` Bucket B items from Stage 1 Round 6 (Batches 33–35; `2` renames, `2` keeps, `0` external `ocg_text` cascades; `0` collisions). Reusable precedents:
  - **Collision-avoiding `current DB` keep over `toi` (`Toy`) FP (`5244`):** Keep `Elusive Elf Swordsman` (`翻弄するエルフの剣士`) because Yugipedia's `Toying Elf Swordsman` illegally collides with locked archetype `toi` (`Toy`).
  - **Standard katakana proper-noun / deity spellings over non-word or literal-kana Yugipedia guesses (`18830`, `22118`):** `エヴォルカイザー・ラーズ` → **`Evolkaiser Lars`** (over Yugipedia's non-word `Wrase`, matching `ラーズ` and TCG `Lars`); `耀聖の月詩フォルトナ` → **`Elfennotes Fortuna`** (over Yugipedia's `Fortona`, matching Roman deity *Fortuna* alongside `Lucina`/`Regina` and TCG `Fortuna`).
  - **Strict `§5.8` clipped-katakana preservation (`22143`):** Keep Yugipedia's **`Elfennotes Seraphim Stlitzia`** for `ストリチア` (omits `レ` vs full `ストレリチア` / `Strelitzia`).

### DEC-028 — Stage 1 Round 7 Bucket B Settlement Sweep (`#1`–`#13`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `13` Bucket B items from Stage 1 Round 7 (Batches 36–43; `8` renames, `5` keeps, `5` external `ocg_text` cascades on `12904`, `12971`–`12973`, `12988`; `0` collisions; owner approved `all ★` except `#12` → `B`). Reusable precedents:
  - **`鬼` (`おに`) renders as `Oni` (owner ruling, `#12` `5825`):** Keep **`Oni Goblin`** (`鬼ゴブリン`) rather than Yugipedia's `Demon Goblin`, because *Oni* is a well-known Japanese folklore concept in English (keeping `Oni` consistent across `Oni` cards and distinct from `悪魔` = `Demon`).
  - **Step 1 Yugipedia redirects & `DEC-021` TCG fidelity (`16545`, `16560`, `16845`, `10426`):** `Floowandereeze and the Unknown Wind`, `Floowandereeze and the City of Dreams`, `Performing Goblin` (capturing `見世物` sideshow/stage act), and `Guardian Chimera` (standard English `Chimera` when unlinked to series `kimaira`).
  - **Novel `1C.4` `守護`+`ガーディアン` anti-doubling (`19468`):** **`Protector God of Darkness - Dark Guardian`**.
  - **Non-`kaosu` `混沌` (`7342`, `15514`):** Use adjectival **`Chaotic`** in `[Name] the [Title]` order with `DEC-006` `ou` Hepburn (`Armityle the Chaotic Mythic Demon`; `Armityle the Chaotic Mythic Demon - Hollow Mirage Rashoumon`).
  - **`genouryuu` (`Phantasmagoric Dragon`) & `gaeru` family locks (`12942`, `12971`–`12973`, `13741`):** Monster uses redirect **`Spiral, the Phantasmagoric Dragon`** (`§4.1`), while Spells/Traps keep uniform **`Phantasmagoric Dragon Spiral Crash/Hold/Wave`**; `13741` keeps literal-kanji **`Sleep Gaeru`**.

### DEC-029 — Stage 1 Round 8 Bucket B Settlement Sweep (`#1`–`#17`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `17` Bucket B items from Stage 1 Round 8 (Batches 44–51; `13` renames, `8` keeps, `1` external `ocg_text` cascade on `17821`; `0` collisions; owner approved `all ★` except `#3` → `B`). Reusable precedents:
  - **Ghostrick yokai keep romanized folklore names (owner ruling, family coherence):** `10750` `Ghostrick Yuki-Onna`, `10909` `Ghostrick Nekomusume`, and `24024` `Ghostrick Yoko` (`妖狐`, over Yugipedia's `Spirit Fox`), extending the `DEC-028` `Oni` principle to well-known yokai names. Non-yokai Ghostrick cards keep Yugipedia (`Rollshift`, `Failed Angel`, `Reform`).
  - **Strict `§5.8` coined-katakana preservation over Yugipedia "corrections":** `13720` `ツープラトン` → **`Gouki Twoplaton`** (Yugipedia's `Two Platoon` also collides with `toon`); `9505` `ティゲル` → **`Gladial Beast Tigel`**.
  - **Katakana loanword `マシン` → `Machine` (`21772` `Gouki Machine Suprex`, TCG)** over Yugipedia's transliterated `Mashin`.
  - **Seed-only ` - ` stripped family-uniformly even when Yugipedia is split (`§4.1`/`§4.2`):** `破械神X` → `Hakaishin Ragia` / `Arba` / `Sharvara` / `Shyama`, `Hakaishin King Yama`; `Harpy Lady Syber Bondage` (`Syber` keeps avoiding `cyber`), `Harpy Lady Scratch Crush`, `Haze Beast Mecoleos` (katakana over redirect `Manticore`).
  - **Plural Yugipedia breaking a locked archetype → singular `Name the Title` (`17781`):** **`Vera the Vernalizer Fairy Goddess`**.
  - **Keeps:** `14697` `Bipolarity of the Hakai`, `14828` `Bipolar Hakaishin`, `10920` `Gravekeeper's Saniwa`.

### DEC-030 — Stage 1 Round 9 Bucket B Settlement Sweep (`#1`–`#17`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `17` Bucket B items from Stage 1 Round 9 (Batches 52–59; `10` renames, `7` keeps, `2` external `ocg_text` cascades on `12517`, `19520`; `0` collisions; owner approved `all ★` except `#2` → `C`, `#7` → `B`, `#16`/`#17` → `B`). Reusable precedents:
  - **Wynn familiar line keeps romanized katakana `リュウ` names (owner ruling, `#7` `15500`):** Keep **`Awakening of the Possessed - Rasenryu`** (over Yugipedia's `Spiral Dragon`). **Follow-up owed:** `4206` `プチリュウ` (currently `Petit Dragon`) must later be renamed **`Pettyryu`** to match this style, and related `14482` `ランリュウ` **`Ranryu`** must be kept.
  - **Jack-Knights Orphegel keep Japanese `[Archetype] [Name]` order (owner ruling, `#16`/`#17`):** `15010` **`Jack-Knights Orphegel Girsu`**, `20948` **`Jack-Knights Orphegel Enlilgirsu`** (over Yugipedia `Name, the Jack-Knights Orphegel`), matching `14297` `Jack-Knights Palladion Astram`.
  - **`宝玉の双璧` idiom (`#2` `7388`):** **`Jewel Twin Paragons`** (双璧 = two paragons), avoiding the doubled `Jewel Pair of Jewels`.
  - **`ホルスの黒炎X` family order (`19473`):** **`Horus the Black Flame God`**, aligning with locked `Horus the Black Flame Dragon`.
  - **Houkai `Name the Title` order with Yugipedia/TCG spellings (`12518`):** **`Buster Gundil the Houkai Super Beast`**; Houkai Spells/Traps keep Yugipedia-primary nouns (`Houkai Wave`, `Houkai Rebirth`, `Houkai Causality`) over redirects.
  - **`剣士` → `Swordsman` DB-wide over Yugipedia `Swordman` (`19620`):** **`Georgius, Swordsman of the Ice Barrier`**.
  - **Bare `魔` (not `魔法`) in `封魔` (`8405`):** **`Sealing Magic Team of the Ice Barrier`**.
  - **1C.1 & romanization:** `9386` **`Inverz Spearhead`**; `17032` **`Zektrike - Kou-ou`** (TCG romanization, single `－` kept); `23563` **`Ikai△ Realm - Valvors`** (Yugipedia).
  - **Keeps:** `23560` `Mad Tempest Ikai△ Ploutonion`, `17252` `Return of the Shinigami` (`死神` → `Shinigami`, extending `DEC-028`/`DEC-029` folklore names), `10052` `Inzektor Gullf`.

### DEC-031 — Text-Granted `King of Wishes, Hope` Memberships Are Rule Overrides
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/card_archetypes.jsonl` (`is_rule_override`), `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** When a card belongs to `kibououhoopu` (`希望皇ホープ`, `King of Wishes, Hope`) only through official "always treated as" text, or its Japanese name does not contain `希望皇ホープ` contiguously, its link is an official rule override (`is_rule_override = 1`) and the name follows the waterfall rather than being bent to embed the archetype string (owner ruling). Applied to `16000` → **`Dragon-Equipped Union - Dragonic Hope Ray`**, `16421` → **`Beast-Equipped Union - Lio Hope Ray`**, `11132` → **`Numbers 39: King of Wishes, Beyond the Hope`** (all verbatim Yugipedia; existing `tcg_name` values unchanged).

### DEC-032 — Stage 1 Round 10 Bucket B Settlement Sweep (`#1`–`#22`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `22` Bucket B items from Stage 1 Round 10 (Batches 60–67; `23` renames, `3` keeps, `2` external `ocg_text` cascades on `12581`, `22337`; `0` collisions; owner approved `all ★` except `#5` → `B`). Reusable precedents:
  - **Kanji `電磁石` → `Electric Lodestone` (owner ruling, `#5` `12576`):** `電磁石の戦士マグネット・ベルセリオン` → **`Magnet Berserion the Electric Lodestone Combatant`**, keeping Japanese kanji `電磁石` (`Electric Lodestone`) distinct from katakana English `エレクトロマグネット` (`Electromagnet`) while preserving locked `Lodestone Combatant`.
  - **Ordinal `号` / `第X次` / `第X` retains `#` per Yugipedia (`#2`–`#4`):** `22342` **`Genomix Applied Experiment #55`**, `22937` **`Old Genomix Lab #5`**, `4428` **`Artificial Human #7`**.
  - **TCG-romanized proper names (`DEC-017`, `#6`–`#7`):** `13307` **`Shadow Six Warmen - Fuma`**, `13310` **`Shadow Six Warmen - Doji`**.
  - **Anti-doubling (`1C.4`) & `DEC-022` `騎士`+`ナイト` → `Cavalier` (`#12`, `#13`, `#15`, `#16`, `#21`, `#22`):** `化石騎士` renders uniformly as **`[Era] Petrifaction Cavalier Skull [Pawn/Knight/King]`** (`3745`, `3746`, `7253`, `15366`, `15367`, seed-only ` - ` stripped); `世界`+`ワールド` → **`Realm`+`World`** (`15403` **`Household Appliancer Realm - Electrilyrical World`**); Chaos Synchro/Soldier `カオス`/`混沌` anti-doubling uses **`Turmoil`** (`8819` **`Chaos Goddess —Deity of Turmoil—`**, `14193` **`Combatant of Turmoil - Chaos Soldier`**, `18507` **`Chaos Ángel —Twin Wings of Turmoil—`** keeping Spanish `Ángel`; keep `18185` **`Chaos Beast —Demon Brute of Turmoil—`**).
  - **Collision-avoiders, family alignment & Step 1 primaries:** `17735` **`Spanning Bridge of the Mind`** (`DEC-024` `心` → `Mind`), `9100` **`Karakuri Samurai 6318`** (`武者` → `Samurai`, avoiding `woriaa`), `20517` **`Chaos Numbers 32: Marine Biting Dragon - Shark Drake LeVeiss`** (`海咬龍` family lock), `12392` **`Kaiju Appearance Files`** (`1C.1`), `14772` **`Dovelgus, Generaid of Iron`**, `12615` **`Chemical Beast Oxyn Ox`**, `15277` **`Chaos Ruler, the Chaotic Magical Dragon`**, `22950` **`Black Chaos the Super Magical Swordsman`**. Keeps: `10166` `Attack Soldier of the Sea Emperor`, `9125` `Karakuri Anatomy`.

### DEC-033 — Stage 1 Round 11 Bucket B Settlement Sweep (`#1`–`#8`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** Resolved all `8` Bucket B items from Stage 1 Round 11 (Batches 68–75; `12` renames, `3` keeps, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★` except `#3` → `B`, `#6` → `B`). Reusable precedents:
  - **Verbatim Step 1 redirect over custom collision-avoider (`DEC-021`/`DEC-025`, `#4`):** `魔弾の射手` (`13315`–`13320`, `14209`, where Yugipedia's `Musketeer` collides with `juushi`) → **`Magibullet Shooter <Name>`** (Caspar / Doctor / The Kid / Star / Calamity / Wild / Max), stripping seed-only ` - `.
  - **Distinct Step 1 redirect to preserve kanji distinction (`#3` `13662`):** `空牙団の豪傑 ダイナ` → **`Dyna, Champion of the Skyfang Brigade`** (distinguishing `豪傑` from `13664` `英雄` `Rafale, Hero of the Skyfang Brigade`).
  - **Etymology & clipping fidelity (`#1` `22541`, `#6` `13101`):** `道化の一座 ディアボロ` → **`Clown Clan Diabolo`** (juggling prop *diabolo*, matching `ボ` and TCG `1C.2`); keep `13101` **`Spellcraft Tome of Ldra`** (`ルドラの魔導書`, referencing the Icelandic grimoire *Galdrabók* per Yugipedia).
  - **`madou` / Prophecy order & anti-doubling (`#5`, `#7`, `#8`):** `10175` **`Hieron the Spellcraft Cloistered Emperor`**, `14445` **`Day-Breaker the Shining Spellcraft Combatant`** (avoiding `woriaa`), `19391` **`Masterful Spellcrafter, Servant of the Sanctuary`** (avoiding `Masterful ... Master` doubling).
  - **Keeps (`#2`):** `13508` `Crystron - Glassfiber` and `22216` `Crystron - Glassfiber Prism` (Yugipedia primary preserving the `玻璃` crystal/glass motif).

### DEC-034 — Stage 1 Round 12 Bucket B Settlement Sweep (`#1`–`#5`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`)
- **Ruling:** Resolved all `5` Bucket B items from Stage 1 Round 12 (Batches 76–83; `4` renames, `1` keep, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★`). Reusable precedents:
  - **Mayakashi `[Epithet]の魔妖－[Name]` family lock (`§4.1`, `#2` `14948`):** Every Mayakashi monster uses `Name, the Epithet` order, even where Yugipedia alone keeps Japanese order, while keeping Yugipedia's literal wording → **`Yuki-Onna, the Zero Ice Mayakashi`**.
  - **Melffy romanized custom names give way to Step 1 translations (`DEC-021`, `#3` `22983`, `#4` `23008`):** **`Joyful Melffys`** (Yugipedia primary over redirect `Excited Melffys`); **`A Melffy Has Fallen Over`** (Yugipedia finite verb clause keeps leading `A` per `§4.5`, with `§4.6` Title Case `Has`).
  - **`時の機械` family rendering (`1C.3`/`1C.4`, `#5` `20548`):** **`Chrono Contraption - Time Engine`**, matching `4794` `Chrono Contraption - Time Machine` and avoiding Yugipedia's doubled `Time Machine - Time Engine`.
  - **Keep (`#1` `12697`):** `Demon World Actor - Dandy Bi-Player` (Yugipedia primary with locked `Demon World Actor`).

### DEC-035 — Stage 1 Round 13 Bucket B Settlement Sweep (`#1`–`#18`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `18` Bucket B items from Stage 1 Round 13 (Batches 84–88; `16` renames, `2` keeps, `1` external `ocg_text` cascade on `11072`; `0` collisions; owner approved `all ★` except `#1` → `B`, `#11` and `#14` → owner-supplied names). Reusable precedents:
  - **Collision-avoiders on katakana loanwords must stay katakana-faithful (owner ruling, `#11` `14396`):** When a katakana foreign word collides with an archetype, never swap in an unrelated English word (`Tunneller`, `Earthmover`); use an obsolete/variant spelling or a respelling that still fits the katakana → `無限起動スクレイパー` **`Infinite Ignition Skraper`** (Yugipedia `Scraper` hits `sukurappu` `Scrap`).
  - **`鬼` read `き` (on'yomi) → `Ghost`, not `Oni`/`Demon` (owner ruling, `#14` `11025`):** `DEC-028` `Oni` applies to the `おに` reading; the Sino-Japanese `き` reading renders as `Ghost` (Chinese 鬼宿 Ghost mansion) → **`Numbers 58: Flame Pressure Ghost - Burner Visor`** (`炎圧鬼` `えんあっき`).
  - **Mikanko keeps TCG romanization `Hu-Li` with redirect noun `Orb` (owner ruling, `#1` `18482`):** **`Hu-Li the Orb Mikanko`** (TCG `Jewel` hits `hougyoku`).
  - **Mikanko Step 1 translations over romanized custom names (`DEC-021`, `#2`–`#4`):** `18863` **`Mikanko Spiriting Away`**, `18525` **`Mikanko Dance - Fascinating Bird`** (TCG name backfilled), `21617` **`Mikanko Divine Dance - Two Noble Children`** (no `The` after ` - `, `§4.5`).
  - **`巳剣之尊`/`巳剣之皇子` keep the Step 1/Step 2 comma with `-no-` hyphenation (`#6`–`#9`):** **`Mitsurugi-no-Mikoto, <Name>`** / **`Mitsurugi-no-Miko, Wousu`** (seed-only ` - ` stripped).
  - **Other renames:** `8121` **`Mist Valley Thunder God Oni`**, `14401` **`Infinite Ignition Fortress Megatongheir`** (Yugipedia primary over redirect `Megaton Gale`), `17432` **`Moke Moke Adrift`**, `11071` **`Numbers 103: Funerary Null Maiden Ragna Zero`** (`零`+`ゼロ` anti-doubling `Null`), `12545` **`Numbers 24: Dragulas the Drampire`**, `12547` **`Numbers 51: Finish Hold the Amazing`**.
  - **Follow-ups applied (owner-approved):** `4464` **`Thunder God's Wrath`** (Yugipedia, aligning `雷神` with `8121`); `傀儡鬼` (`くぐつき`) → **`Numbers 43: Spirit-Marionetting Ghost - Soul Marionetter`** (`11076`) and **`Chaos Numbers 43: Soul-Marionetting Ghost God - Chaos Marionetter`** (`11077`, `ocg_text` reference updated).
  - **Keeps:** `11420` `Naturu Gaiastrlio` (Yugipedia primary), `11490` `Necloth Demon-Summoning Mirror` (Yugipedia primary).

### DEC-036 — Stage 1 Round 14 Bucket B Settlement Sweep (`#1`–`#6`)
- **Date:** 2026-11-27
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `6` Bucket B items from Stage 1 Round 14 (Batches 89–93; `9` renames, `0` keeps, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★`). Reusable precedents:
  - **`傀儡` → `Marionette` DB-wide, including the `傀儡X－パペット・Y` family (`1C.4` anti-doubling with `パペット` = `Puppet`, `#5`):** `10724` **`Marionette Rite - Puppet Ritual`**, `14600` **`Marionette Funeral - Puppet Parade`**, `20249` **`Marionette Play - Servist Puppet`**, `20546` **`Marionette Style - Puppet Shark`** (retiring custom `Effigy`; `儀式` → `Rite` avoids doubling `リチューアル`).
  - **Real-word katakana etymology over literal-kana Yugipedia (`1C.2`, `#1` `7441`):** `ティンクル` → **`Neo-Spacian Twinkle Moss`** (TCG), over Yugipedia's `Tinkle`.
  - **French loanword accents restored in French-named families (`#2` `18803`):** **`Nemleria Dream Devourer - Réveil`** (matching `18802` `Réaliser` and the Yugipedia redirect).
  - **Step 1 translations replace romanized custom names for common nouns / idioms (`DEC-021`, `#3`, `#4`):** `17817` **`Ninpou Tool - Iron Mole`** (`鉄土竜` `かなむぐら`, locked `Ninpou` substituted for Yugipedia `Ninjitsu`); `18210` **`World Shrouded in Darkness`** (`天地晦冥`; Yugipedia's leading `A` stripped per `§4.5`; TCG `Tenchi Kaimei` backfilled to `tcg_name`).
  - **Palladion `X Palladion` family order with redirect wording (`§4.1`, `#6` `13726`):** `魔境のパラディオン` → **`Haunted Hollow Palladion`** (over romanized `Makyo` and redirect order `Palladion of the Haunted Hollow`).
  - **Round 14 Bucket A conventions (now settled):** `[X]の忍者－[Name]` monsters use `Name the X Ninja` order family-wide (`Tobari the Sky Ninja`, `Kagero the Gunmetal Ninja`, `Jioh the Stack Ninja`), while `黄昏の忍者－X`, `機甲忍者X` (Yugipedia `Armor Ninja - X`) and `ヴァリアンツの忍者－X` keep their Yugipedia forms; `覇王X竜` Odd-Eyes forms drop seed-only ` - ` (`Supreme King Black Wyrm Odd-Eyes Rebellion Dragon`).

### DEC-037 — Stage 1 Round 15 Bucket B Settlement Sweep (`#1`–`#4`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`)
- **Ruling:** Resolved all `4` Bucket B items from Stage 1 Round 15 (Batches 94–98; `6` renames, `0` keeps, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★`). Reusable precedents:
  - **Labrynth `白銀の城のX [Name]` family uses singular `Name the Labrynth X` order (`§4.1`/`1C.1`, `#1`):** `17362` **`Ariane the Labrynth Servant`**, `17363` **`Arianna the Labrynth Servant`**, `19159` **`Arias the Labrynth Butler`** (TCG; over Yugipedia's plural `Servants` on one person and Japanese-order `Labrynth Butler Arias`; seed-only ` - ` stripped).
  - **`Xの烙印` colour template follows the spoken ruby (`#2`):** `16543` `赫の烙印` (`あかのらくいん`) → **`Branded in Red`** (TCG), paralleling `16016` `Branded in White`.
  - **Verbatim Step 1 redirect when the Yugipedia primary drops a locked archetype (`#3`):** `18533` `赫ける王の烙印` → **`Blazing Branded King`** (Yugipedia `Sparkling King's Brand` breaks `Branded`).
  - **`アーク` on archangel/lord ranks → `Arch` (`1C.2`, `#4`):** `10884` **`Lightroad Arch Michael`** (matching TCG `Arch-Lightsworn`, `Arch-Perseus`, `Archlord`).
  - **Round 15 Bucket A conventions (now settled):** seed-only ` - ` stripped family-wide where Japanese has no `－` (`Predator Plants X`, `Glacial Beast X`, `Demonic Holy Champion Lancelot`); `竜剣士X`/`竜魔王X` Pendulum monsters use Yugipedia `Name, the Dragon Swordsman` / `Name, the Dragon Demon King`; `烙印のX` Spells/Traps use Yugipedia/TCG `X of the Branded`.

### DEC-038 — Stage 1 Round 16 Bucket B Settlement Sweep (`#1`–`#8`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`)
- **Ruling:** Resolved all `8` Bucket B items from Stage 1 Round 16 (Batches 99–106; `8` renames, `0` keeps, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★` except `#4`/`#5` → `B`). Reusable precedents:
  - **Rikka `六花X[Name]` monsters use `Name the Rikka X` order family-wide (`§4.1` family lock, owner ruling `#4`/`#5`), even where Yugipedia and TCG both keep Japanese order:** `15280` **`Strenae the Rikka Saint`**, `23853` **`Strenae the Great Rikka Saint`** (matching `15118` `Teardrop the Rikka Saint`, `23852` `Teardrop the Great Rikka Saint`); katakana flower names stay romanized (`#3` `15113` **`Botan the Rikka Fairy`**, over redirect `Peony`).
  - **Locked archetype substituted into a Yugipedia primary (`#6`):** `23875` `六花水月` → **`Rikka Moonlit Waters`** (Yugipedia `Snowflower Moonlit Waters`, over TCG/redirect `June Moon`).
  - **Real-word katakana phrases keep their idiomatic plural (`1C.2`, `#1`):** `ノーモアベット` → **`Cielo, the Night Sky of Raise Moon - No More Bets`** (over Yugipedia's singular `Bet`).
  - **§4.6 Title Case capitalizes `That` (not on the lowercase list, `#2`):** `23552` **`"Raise Moon" the City That Never Sleeps`** (TCG/redirect order, no comma).
  - **`影武者` → `Body Double` (Yugipedia, `DEC-021`, `#7`):** `9316` **`Body Double of the Six Warmen`**, retiring custom `Shadow Warman`. **Follow-up applied (owner-approved):** `4220` **`Shien's Body Double`** (Yugipedia), `4641` **`Queen's Body Double`** (family rendering over Yugipedia/TCG `Queen's Double`), `3981` **`Body Double Tanuki Token`** (Yugipedia); quoted `ocg_text` updated on `4578`, `10782`.
  - **Bare `魔` in `魔天使` → `Demon` per Yugipedia `Name, the X Angel` template (`#8`):** `9420` **`Rose Sorcerer, the Demon Angel`** (matching `9062` `Queen of Rose, the Stately Angel`).
  - **Round 16 Bucket A conventions (now settled):** seed-only ` - ` stripped family-wide (Revol Bot, Rescue-ACE, High-Speedroid, Regenesis, Spirit Beast, `SIN`); `X霊使いY`/`X霊媒師Y`/`X霊神Y` use Yugipedia `Name the X Spirit Charmer/Channeler/God`; Raise Moon monsters use Yugipedia/TCG `Name, the X of Raise Moon`; colliding closed Yugipedia compounds yield to verbatim spaced redirects (`Cross Rose Dragon`, `Rox Rose Dragon`).

### DEC-039 — Stage 1 Round 17 Bucket B Settlement Sweep (`#1`–`#2`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`)
- **Ruling:** Resolved both Bucket B items from Stage 1 Round 17 (Batches 107–109; `1` rename, `1` keep, `0` external `ocg_text` cascades; `0` collisions; owner approved `all ★`). Reusable precedents:
  - **German loanword umlauts restored in German-named families (extends `DEC-036`, `#1`):** `14047` `サイバー・ドラゴン・ネクステア` → **`Cyber Dragon Nächster`** (verified Yugipedia redirect; `tcg_name` backfilled to `Cyber Dragon Nachster`), consistent with `21163` `Cyber Jörmungandr`.
  - **OCG katakana deity readings are kept over standard deity spellings when the katakana itself diverges (`§5.8`, `#2`):** Keep `12771` **`Cyber Angel —Nasateiya—`** (`ナーサテイヤ`, kanji `帝`), over redirect `Nasatya`, matching `14170` `Izana`.
  - **Round 17 Bucket A conventions (now settled):** Rún monsters use Yugipedia `Name the Rún X` order (`Hugin the Rún Wings`); `竜剣士X`/`竜魔王X` complete `Name, the X Dragon Swordsman/Demon King` (`Master Peace, the True Dragon Swordsman`); single-`－` `[X竜]－[Cyber Name]` follows `DEC-024` `Name, the Epithet` with `Wyrm` anti-doubling (`Cyber End Dragon, the Final Strike Wyrm`); seed-only ` - ` stripped on `Tech Genus`, `SIN`, and `Shield Cruise Tank Stegocyber`.

### DEC-040 — Stage 1 Round 18 Bucket B Settlement Sweep (`#1`–`#4`) & Gaia Family Reorder
- **Date:** 2026-11-28
- **Status:** Active (supersedes the `DEC-020` Gaia-family keep)
- **Scope:** `dump/archetypes.jsonl`, `dump/series.jsonl`, `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`), `dump/rush_cards.jsonl` (`ocg_text`)
- **Ruling:** Resolved all four Bucket B items from Stage 1 Round 18 (Batches 110–113). The owner approved the recommended options for `#1`–`#3` and replaced `#4` with a family-wide Gaia ruling. Totals: `28` card renames, `1` archetype rename, `2` series renames, `24` external `ocg_text` cascade rows (`15` Master, `9` Rush), `0` collisions. Reusable precedents:
  - **French loanword accents restored outside French-named families (extends `DEC-036`/`DEC-039`, `#1`):** `12746` `光波異邦臣` [`サイファー・エトランゼ`] → **`Cipher Étranger`** (verified Yugipedia redirect; `tcg_name` backfilled to `Cipher Etranger`).
  - **`雷` + `サンダー` anti-doubling → `Lightning` (`1C.4`, `#2`):** In the `雷X龍－サンダー・ドラゴン` family, keep Yugipedia's word order and dash, rendering `雷` as `Lightning` and `龍` as `Wyrm`. The 9 coined `-bolt` names are replaced: `13905` `Lightning Origin Wyrm - Thunder Dragon`, `13906` `Lightning Bolt Wyrm - Thunder Dragon`, `13907` `Lightning Bird Wyrm`, `13908` `Lightning Beast Wyrm`, `13909` `Lightning Aeon Wyrm`, `13923` `Super Lightning Wyrm`, `13924` `Lightning God Wyrm`, `14195` `Roaring Lightning Mech Wyrm`, `15011` `Lightning Rumble Wyrm` (each `- Thunder Dragon`).
  - **Tier 3b mahjong-ruby Sangen spells keep the Yugipedia kanji-layer translations (`#3`):** `19901` `Sangen Gate Opening`, `20252` `Sangen Blooming`, `20537` `Sangen Furnace Sealing` (not TCG `Kaimen`/`Kaiho`/`Furo`), consistent with `19900` `Brimming Sangen Manor`.
  - **Gaia family uses `[Suffix] Gaia the [Epithet] Knight` order (owner ruling, `#4`):** archetype `ankokukishigaia` → **`Gaia the Dark Knight`**, series `ryuukishigaia` → **`Gaia the Dragon Knight`**, series `kishigaia` → **`Gaia the`** (the locked DEC-015 substring for `騎士ガイア` cards).
    - `暗黒騎士ガイア` family: `4044` `Gaia the Dark Knight`, `5243` `Gale Gaia the Dark Knight`, `11963` `Galloping Gaia the Dark Knight`, `12042` `Awakened Gaia the Dark Knight`, `12355` `Lord Gaia the Dark Knight`, `15238` `Soldier Gaia the Dark Knight`, `15363` `Origin Gaia the Dark Knight`, `21409` `Gaia the Dark Knight in the Soul`. `15235` `Gaia the Magical Knight` is kept (rule-override member).
    - `竜騎士ガイア`: `4043` `Gaia the Dragon Knight`, `12238` `Sky Soaring Gaia the Dragon Knight`.
    - `Xの騎士ガイアY`: `7697` `Knight Gaia the Earth Champion`, `9116` `Drake Gaia the Universal Knight`, `10069` `Dragoon Gaia the Thunderclap Knight`, `13090` `Saber Gaia the Lightning Shadow Knight`, `15271` `Gaia the Magical Dragon Knight`, `18829` `Blaze Gaia the Scorching Sun Knight`, `19175` `Prominence Gaia the Seraphic Knight`, `21458` `Stream Gaia the Graceful Knight`.
    - Quoted references cascaded in Master and Rush text (`"Dark Knight Gaia"` → `"Gaia the Dark Knight"`, `"Dragon Knight - Gaia"` → `"Gaia the Dragon Knight"`). Rush Duel card **names** (`19309`, `19995`, `22233`, …) and unlinked Master `10824`/`10825` (`…の騎士ガイア`, not in `kishigaia`) are left for their own stages.

### DEC-041 — Stage 1 Round 19 Bucket B Settlement Sweep (`#1`–`#8`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all eight Bucket B items from Stage 1 Round 19 (Batches 114–118). The owner approved the recommended option for `#1`, `#3`, `#4`, `#7` and `#8`, and chose option B for `#2`, `#5` and `#6`. Totals: `17` card renames, `0` external `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **`聖剣X` Equip Magics drop the ` - ` family-wide (`§4.1` family lock over the TCG `Noble Arms - X` pattern, `#1`):** `10317` **`Holy Sword Gallatin`**, `10356` **`Holy Sword Arondight`**, `10468` **`Holy Sword Caliburn`**, `10879` **`Holy Sword EX-Caliburn`**, `13987` **`Holy Sword Clarent`** (over its own Yugipedia `Holy Sword - Clarent`), matching the unspaced `Holy Champion X` monsters. `焔聖剣－X` keeps its real `－`.
  - **`§4.1` family lock beats a lone Yugipedia primary even in a small family (`#2`):** `10011` `セイクリッドの流星` → **`Meteor of the Sacred`**, matching `9829` `Star Sign of the Sacred` and `10009` `Super-Rebirth of the Sacred`.
  - **Dragon Rulers use `Name, Dragon Ruler of X` family-wide (`DEC-024`, `#3`):** `10581` **`Burner, Dragon Ruler of Flames`**, `21155` **`Spector, Dragon Ruler of Light`**, `21156` **`Nebulous, Dragon Ruler of Darkness`**, `21184` **`Chasmatis, Dragon Ruler of Poles`**, `21185` **`Eclepsis, Dragon Ruler of Woes`**, `21186` **`Disaster, Dragon Ruler of Superiority`** (Yugipedia wording kept, TCG order).
  - **Distinct kanji keep distinct English inside one family (`#4`):** `10521` `焔征竜` → **`Blaster, Dragon Ruler of Infernos`** (TCG), so `焔` does not reuse `炎` `Flames`.
  - **Archaic Greek letters outside the standard set are spelled out (`§3.3` limit, `#5`):** `15703` `プロフェッサー・Ϝ` → **`Security Force Professor Digamma`** (Yugipedia). Keep the glyph only for the common letters (`α`, `β`, `γ`, `δ`, `μ`, `ν`, `Σ`, `Ω`).
  - **`§4.6` Title Case capitalizes `That` everywhere, even over a verbatim Yugipedia/TCG lowercase `that` (reaffirms `DEC-038`, settles the open Round 16 question, `#6`):** `20181` **`Golem That Guards the Millennium Treasures`** (`tcg_name` keeps `Golem that Guards the Millennium Treasures`).
  - **One rendering per shared Japanese prefix (`#7`):** `閃術兵器` → **`Flash-Tactical Weapon`** (pun on `戦術`); `19740` **`Flash-Tactical Weapon - S.P.E.C.T.R.A.`**, matching `17033`.
  - **Katakana plurals kept (extends `DEC-038`, `#8`):** `17115` `セリオンズ“ブルズ”アイン` → **`Therions' "Bulls" Ain`** (Taurus star `Ain`, over redirect `Ein`).
  - **Round 19 Bucket A conventions (now settled):** seed-only ` - ` stripped on `Holy Champion X`, `Divine Holy Champion King Corneus`, `Security Force X`, `Prediction Princess X`, `Star Relic Guardragon Merodark`, `Disc Colosseum Therions' Ring`, and `Serket` beasts; spaced `聖騎士の…` / `…の聖剣` epithets use Yugipedia `Name, Epithet` order (`Guinevere, Queen Bearing the Holy Sword`, `Wanko, Holy Champion of the Forest`); Senet cards follow Yugipedia (`Senet Revelator - X`, `Tau-Senet Adjat`, `Senet-Mes Nekhbet`); a trailing preposition is capitalized as the last word (`Future the Holy Swords Lead To`).

### DEC-042 — Stage 1 Round 20 Bucket B Settlement Sweep (`#1`–`#9`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all nine Bucket B items from Stage 1 Round 20 (Batches 119–124). The owner approved the recommended option for every item except `#8`, where option B was chosen. Totals: `8` card renames, `2` keeps, `3` external `ocg_text` cascade rows (`15513`, `15732`, `18501`), `0` collisions. Reusable precedents:
  - **Seed-only ` - ` stripped to a verbatim Yugipedia redirect when the primary keeps it (`#1`):** `7336` `深海王デビルシャーク` → **`Deep-Sea King Devil Shark`**, with follow-up `7434` **`Superancient Deep-Sea King Coelacanth`** (owner-approved; dash stripped, keeping the shared `Deep-Sea King` spelling over Yugipedia's `Deepsea`).
  - **`鮫` + `シャーク` anti-doubling → `Selachian` + `Shark` (`1C.4`, `#2`):** keep `10652` **`Fanged Selachian Emperor - Shark Kaiser`** over Yugipedia's doubled `Fanged Shark Emperor`.
  - **`神鳥` → `Divine Bird` across the Simorgh family, even where Yugipedia alone says `God Bird` (`DEC-041` #7, `#3`):** `14935` **`Simorgh, King Divine Bird`**.
  - **Collision-avoiding Step 1 order (`#4`):** `14505` **`Elburz, the Spirit Peaks of Simorgh`**. It keeps Yugipedia's `Name, the Epithet` order but uses `Spirit`, because Yugipedia's `Spiritual` hits `ritua` and the redirect's `Sacred` hits `seikuriddo`. `Elburz` stays faithful to the katakana, over TCG `Elborz`.
  - **`ザ` ruby keeps `The` inside the family's `Name, the Title` order (`#5`):** `12960` `真竜皇Ｖ．Ｆ．Ｄ．` (`ザ・ビースト`) → **`The Beast, the True Dragon King`**, matching the `真竜皇` siblings over Yugipedia's `True Dragon King, the Beast`.
  - **Yugipedia primary when it already puts the name first, even if the epithet wording differs from the family (`#6`):** `17162` **`Pione, the Shinra Dancer`**.
  - **OCG katakana divergence kept (`§5.8`, extends `DEC-039`, `#7`):** `22980` `ベイバロン` → **`Invoked Beast Baybalon`**, not the Thelemic `Babalon`.
  - **Souten `双天Xの[Name]` monsters use `Name of the Souten X` with the TCG romanizations (owner ruling, `#8` B):** `15493` **`Yuhi of the Souten Fists`** and `15494` **`Kokoku of the Souten Feet`**. This follows the redirects' `of` form with the TCG short-vowel `Yuhi`/`Kokoku` (`DEC-017`).
  - **Distinct romanized animal names kept inside one family (`DEC-041` #4, `#9`):** keep `4922` **`Nimble Momonga`**, alongside `7662` `Nimble Musasabi`.
  - **Round 20 Bucket A conventions (now settled):**
    - The seed-only ` - ` is stripped where the Japanese has no `－` on `SIN X`, `Invoked Beast X`, `Palladium Priest X` and `Submersible Mothership Aero Shark`.
    - Yugipedia's `Name, Epithet` order is used for the Simorgh, Shinra (`Name, X of Shinra`), True Dragon (`Name, the True Dragon X`), Voiceless Voice and White Forest families.
    - `12142` **`Shiranui Samurai`** (`武士`/`もののふ`, matching `8251` `Samurai of the Ice Barrier`).
    - `15513` **`Souten General - Kongou`** (`DEC-006` ou rule; the TCG `Kon-Gyo` is a coined mutation).

### DEC-043 — Stage 1 Round 21 Bucket B Settlement Sweep (`#1`–`#3`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** Resolved all three Bucket B items from Stage 1 Round 21 (Batches 125–126). The owner approved the recommended option (keep) for every item. Totals: `0` renames, `3` keeps, `0` `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Yugipedia primary that equals the TCG name beats a katakana-fuller redirect when the clipping yields a real word (`#1`, `#2`):** keep `17122` **`Scareclaw Belone`** (`ベロネア`, Greek *belone* "needle") and `17123` **`Scareclaw Acro`** (`アクロア`), over redirects `Belonea` / `Acroa`.
  - **Established `1C.4` anti-doubling custom kept over a doubled Yugipedia primary (`#3`):** keep `19198` **`Divine Temple of the Serpent Gaze - Snake-Eye`** (`蛇眼` + `スネークアイ`), over Yugipedia's `Divine Temple of the Snake Eye - Snake-Eye`.
  - **Round 21 Bucket A conventions (now settled):** standard English `Chimera` for unlinked `キマイラ` (`8950` `Scrap Chimera`, extending `DEC-028`); seed-only ` - ` stripped on `ＴＧ X` names where the Japanese has only a space (`14262` `Tech Genus Halberd Cannon/Buster`).

### DEC-044 — Stage 1 Round 22 Bucket B Settlement Sweep (`#1`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** Resolved the single Bucket B item from Stage 1 Round 22 (Batches 127–128). The owner chose option B (keep current). Totals: `0` renames, `3` keeps, `0` `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **`DEC-018` leading-article exemption extends to Egyptian God / Sacred Beast support cards that name the god (`#1`):** keep `17743` **`The True Sun God`**, `23862` **`The Immortal Sun God`**, `23863` **`The Sun God Leading Down into Darkness`** (Yugipedia = TCG), matching `15143` `The Awakened Three Mythic Demons` / `22978` `The Chaotic Three Mythic Demons`. Unlinked siblings `17741` `The Revived Sky God` / `17742` `The Breaking Ruin God` keep `The` likewise. Ordinary noun-phrase titles still strip it (`10993` `First Primal High Emperor`).
  - **Round 22 Bucket A conventions (now settled):** unspaced `[X帝王][Name]` follows Yugipedia/TCG `Name the X High Emperor` order (`18810` `Thestalos the Wicked Flame High Emperor`, `21428` `Eidos the Underworld High Emperor`); seed-only ` - ` stripped on Stardust `閃珖竜`/`聖珖神竜` names, `22540` `Supreme King Violent Wyrm Starve Venom Wing Dragon`, and all `ＴＧ X` / `テックジーナスX` names whose Japanese has only a space.

### DEC-045 — Stage 1 Round 23 Bucket B Settlement Sweep (`#1`–`#13`) & `Walküre` Archetype
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl`, `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `13` Bucket B items from Stage 1 Round 23 (Batches 129–136). The owner approved the recommended option for every item except `#5` (owner-supplied name), and added an archetype rename to `#12`/`#13`. Totals: `33` card renames (`23` queued + `10` archetype cascade), `1` archetype rename, `11` external `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Locked archetype substituted into Yugipedia primaries (extends `DEC-038` #6, `#1`/`#2`):** Weathery `X天気[Name]` monsters use Yugipedia nouns (`13328` **`Snow Weathery Ciel`**, `13329` `Rain …`, `13330` `Cloud …`, `13331` **`Clear Weathery Bengara`**, `17161` **`Moon Weathery Arciel`**); `Xの天気模様` cards use **`[Adj] Weathery Condition`** (`13335`–`13340`, `14323`), retiring the seed `Clime` adjectives and `Weathery Pattern of X`.
  - **Printed Japanese “” quotes are kept as ASCII quotes even when Yugipedia/TCG drop them (`§4.6`, `#3`/`#4`):** `21817` **`Tri-Brigade Arms "Mouser"`**, `18193` **`Tri-Brigade Arms "Bucephalus II"`** (`tcg_name` backfilled).
  - **`世界` + `ワールド` anti-doubling → `Realm` + `World` (`1C.4`, reaffirms `DEC-032`, owner ruling `#5`):** `23161` `完全なる世界 トゥーン・ワールド` → **`Toon World the Perfect Realm`** (redirect order, dash-free).
  - **Loanword diacritics restored without a verified redirect (extends `DEC-039`/`DEC-040`, `#6`, `#9`, `#12`, `#13`):** `13646` **`Vampire Fräulein`**, `17359` **`Valiants-World - König Wissen`**, `13995` **`Walküre Brünnhilde`** (Wagnerian `-hilde` per the katakana `デ`), `13994` **`Walküre Älteste`**.
  - **Archetype `warukyuure` → `Walküre` (owner ruling, `#12`/`#13`; `tcg_name` stays `Valkyrie`):** all members renamed (`13992` `Walküre Dritte`, `13993` `Zweite`, `14359` `Sechste`, `14360` `Vierte`, `14536` `Fünfte`, `14537` `Erda`, `14903` `Sigrún`, `14538` **`Walküre Chariot`**, `14539` **`Walküre's Embrace`**), and quoted `"Walkure"` references cascaded. `13997` `Ｗａｌｋｕｒｅｎ Ｒｉｔｔ` becomes **`Walküren Ritt`**, keeping the locked substring contiguous (the umlaut is restored over the printed Latin letters).
  - **`武者` → `Samurai` where Yugipedia `Warrior` hits `woriaa` (`DEC-032`, `#7`):** `17350` **`Valiants Samurai - Hojo`**.
  - **No leading `The` on a `~ … ~` subtitle without `ザ` (`§4.5`, `#8`):** `17357` **`Valiants-War ~ Land of Beginning ~`**.
  - **`1C.3` intra-family spacing (`#10`):** `19147` **`Veda Upanishad`** (matching `18799` `Veda Kalanta`).
  - **`1C.2` real-word etymology via verified redirect (`#11`):** `9992` **`Verz Azathoth`**.

### DEC-046 — Stage 1 Round 24 Bucket B Settlement Sweep (`#1`–`#6`)
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `ocg_text`)
- **Ruling:** Resolved all six Bucket B items from Stage 1 Round 24 (Batches 137–139). The owner approved the recommended option for every item. Totals: `3` card renames, `3` keeps, `1` external `ocg_text` cascade row (`23376`), `0` collisions. Reusable precedents:
  - **`戦士` + `ウォリアー` anti-doubling → `Combatant` + `Warrior` (`1C.4`, `#1`/`#2`):** `4751` **`Jet-Black Leopard Combatant - Panther Warrior`**, `23323` **`Swiftwind Leopard Combatant - Panther Warrior`** (Yugipedia order and ` - ` kept). `Combatant` is the DB's non-`Warrior` word for `戦士` (`Lodestone Combatant`); `Fighter` stays reserved for `闘士`.
  - **Yosenju monsters keep romanized character names (owner ruling, extends `DEC-029`, `#3`–`#5`):** keep `11546` **`Yosenju Magatsusenran`** (verified redirect), `11547` **`Yosenju Tsujikirikaze`**, and `12864` **`Yosenju Divine Oroshi`** (Yugipedia primary), over Yugipedia's translated `Dire Spiral Storm` / `Passerby-Killing Wind` and the redirect `Mountain Winds`.
  - **One spelling per character name inside a family (`#6`):** `16823` `夢魔鏡の逆徒－ネイロイ` → **`Traitor of the Dream Magic Mirror - Neiroi`**, matching `15717` `Apostle of the Dream Magic Mirror - Neiroi` (Greek *Oneiroi*), with the `DEC-041` #2 family word order.
  - **Round 24 Bucket A conventions (now settled):** a verified spaced redirect replaces a seed hyphen when the Yugipedia/TCG closed compound breaks a case-sensitive locked archetype (`9293` **`Doppel Warrior`**, `woriaa`).

### DEC-047 — Stage 1 Round 25 Bucket B Settlement Sweep (`#1`) & Stage 1 Completion
- **Date:** 2026-11-28
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`)
- **Ruling:** Resolved the single Bucket B item from Stage 1 Round 25 (Batches 140–142, the final Stage 1 round). The owner approved the recommended option. Totals: `1` card rename, `0` keeps, `0` `ocg_text` cascade rows, `0` collisions. Stage 1 (`8,225` archetype-linked Master cards) is complete. Reusable precedents:
  - **Locked archetype substituted into a Yugipedia primary over a romanized portmanteau (extends `DEC-038` #6 / `DEC-045` #1, `DEC-021`, `#1`):** `9634` `ゼンマイマイ` → **`Zenmai Snail`** (Yugipedia `Wind-Up Snail` with locked `Zenmai`), matching `Zenmai Kitten` / `Zenmai Rat`.
  - **Round 25 Bucket C conventions (now settled):** the `X融合－Yフュージョン` family keeps its `1C.4` `Synthesis` / `Coalescence` anti-doubling over Yugipedia's doubled `Fusion` (`Dueling Synthesis - Battle Fusion`, `Tomorrow's Synthesis - Future Fusion`, `Spectral Coalescence - Ghost Fusion`).
