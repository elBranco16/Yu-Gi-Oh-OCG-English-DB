# DECISIONS.md — `ocg-standard-db` Precedents & Settled Rulings

Authoritative log of baseline policy rulings and resolved batch precedents for `ocg-standard-db` (**v2 Naming Baseline**, reset from pre-Stage 0 commit `9663984`). Agents must read this file alongside `STATUS.md` before running batches.

## How to Use This File
- **Two parts:** **Part I — Summary** (sections `1`–`8`) condenses every ruling by topic and is what agents read at session start. **Part II — Full Decision Log** keeps every `DEC-###` entry verbatim (card ids, options considered, owner choices). Summary citations like `` `052` `` mean `DEC-052`.
- **Reading Part II:** don't read it whole. When a summary rule cites a `DEC-###` and you need its card-level precedent, grep `### DEC-###` and read only that entry.
- **Before queuing or asking** about a borderline naming or terminology call, check whether a precedent already exists here or in `.agents/skills/translate-card-name/SKILL.md`.
- **When the user resolves `REVIEW_QUEUE.md` items**, append a compact `DEC-###` entry at the end of Part II (`## Batch Precedents (v2)`), then fold any new reusable rule into the matching Part I section, citing the new number.
- **Superseding a ruling:** Mark replaced entries `Status: Superseded by DEC-###`, add the replacement entry cleanly, and update Part I (including §8 Retired / Superseded).

---

# Part I — Summary

## 1. Core Naming Waterfall & Database Invariants

* **3-Step Waterfall (`DEC-005`, `DEC-021`):** AI-verify every entry (never assume empty Yugipedia `translated_names` means TCG is faithful; never mislabel custom names as `(Yugipedia)`).
  1. **Step 1 — Yugipedia Primary & Redirects (`prop=redirects`):** Prefer over TCG when accurate, grammatical, and collision-free. If primary and a redirect both pass hard rules and substantively differ → **Bucket B**. A Yugipedia-documented intended reading beats a literal redirect (`Hero Arrive`, `DEC-052`); a verified katakana-faithful redirect beats an empty Yugipedia translation (where baseline = TCG) (`DEC-058`, `DEC-067`).
  2. **Step 2 — Official TCG Fallback:** Use only if Step 1 is absent/poor *and* TCG faithfully reflects the Japanese (no censorship, arbitrary idioms, added/dropped syllables, or collisions).
  3. **Step 3 — Custom Translation (No `current DB` Inertia, `DEC-021`):** Use when Steps 1–2 fail or collide (including arbitrary TCG idioms when Yugipedia is empty, `DEC-053`). Freely discard custom `9663984` names whenever a better valid Step 1, Step 2, or Step 3 option exists.
* **Bounded Refinements (`DEC-005`):** Only apply four bounded edits: (`1C.1`) broken literalisms (via Bucket B), (`1C.2`) real-word katakana etymology typos when OCG katakana is unclipped, (`1C.3`) intra-family compound spacing, and (`1C.4`) kanji+katakana anti-doubling. Respect §5 **DO NOT TOUCH**.
* **Zero Collisions & Gating (`DEC-005`):** Every Bucket A edit and every Bucket B option must pass `audit_archetypes.py --strict` with `0` collisions. All Stage 0 archetype/series renames must be queued in `REVIEW_QUEUE.md`.
* **Tier 3 Furigana (`DEC-001`, `DEC-040`, `DEC-056`, `DEC-058`):** Never merge kanji and ruby into a hybrid.
  * **Tier 3a (coined katakana/portmanteau ruby):** Ruby alone (`Negalogia AA-ZEUS`).
  * **Tier 3b (pure-JP pun):** Prefer Step 1 Yugipedia/redirect (including kanji-layer primaries like `Sangen Gate Opening` or `Glutton the Eater of Millions`); else faithful Step 2 translating *either* layer cleanly; Step 3 defaults to spoken ruby (`Samsara Calico Cat`, `Suspicious Rain`).
* **Archetype vs. Series Priority:**
  * **Archetypes (Priority 1):** Must match contiguously unless membership is text-granted ("always treated as") or non-contiguous in JA → mark `is_rule_override = 1` and follow waterfall (`DEC-031`). Substituting a locked archetype into a Yugipedia primary beats romanized/seed customs (`DEC-038`, `DEC-045`, `DEC-047`).
  * **Series (`DEC-015`, `DEC-058`, `DEC-062`, `DEC-065`):** Mandatory whenever JA name literally contains the series JA name (strip suffixes like `(Rush Duel series)`). Beats `1C.4` anti-doubling (`DEC-058`), yields to Priority 1 archetypes (stop & ask). Coined lowercase compounds match case-insensitively (`Dwellchair`, `Multistrike`, `Rijersey`); suffix locks (`-leon`) match without the leading dash, case-insensitively.
  * **Membership follows the reading (`DEC-073`):** a card whose ruby reads differently from the archetype/series JA is not a member (`磁石の戦士α` `マグネット・ウォリアー` ∉ `じしゃくのせんし`; `地縛霊` `アース・バウンド・スピリット` ∉ `じばく`). Series links without the JA string are thematic (Yugipedia) and stay; DEC-015 binds only literal matches.
  * **Rush Duel Nuances (`DEC-063`, `DEC-064`, `DEC-066`):** `audit_archetypes.py` covers Master only. Rush cards *must* replace unsupported Master archetype strings (including coincidental lowercase English substrings like `Exchange`→`Swap`, `Encounter`→`Encount`, `Spiritual`→`Spirit`), **except** coined katakana containing a Master archetype sound (`Praime Phantomite`). Conversely, Rush cards *may* drop a Master archetype when fused into a series pun (`Chaos Soljersey`, `Chaos Rijersey`) or `heart` pigeon pun.
* **Metadata Invariants:**
  * **`tcg_name` / `tcg_dub_name` Backfill (`DEC-016`):** `null` means identical to `ocg_name`. Renaming any row with `null` *must* copy the old `ocg_name` into `tcg_name` (and clear back to `null` if it later matches again). Enforced by `sync_db.py diff-ids` (`--allow-null-tcg` only for verified OCG-only rows).
  * **`overriden_check` (`DEC-012`):** `1` = differs from Yugipedia baseline; `0` = matches/default. Auto-maintained by `sync_db.py check` / Studio; set manually during `--skip-yugipedia` runs.
  * **Character Aliases (`DEC-076`):** `dump/characters.jsonl` embeds `"aliases": [{"type", "ocg", "tcg"}, ...]` (`type ∈ {short, persona, title, nickname}`, always `[]` when empty), backed by SQLite child table `character_aliases`. Unlike top-level `tcg_dub_name`, alias `"tcg": null` means **OCG-only** (not "same as OCG"), while `"tcg" == "ocg"` is valid for shared aliases. Non-null `(series, tcg)` must be unique within each series.
  * **Lore Terminology (`DEC-077`):** Anime/manga/media lore terms live in a separate table/dump (`dump/lore_terms.jsonl`: `term_id`, `series`, `category`, `ja_base`, `ja_kana`, `ocg_name`, `tcg_dub_name`, `en_legacy_terms`; `series = "Shared"` for cross-series terms), keeping `dump/terms.jsonl` strictly scoped to locked OCG game-rule terminology (`DEC-011`) used by `lint_ocg_text` and `batch_packet.py`.
  * **Variants & Tokens (`DEC-048`, `DEC-053`):** Tag Force / Speed Spell variants align with their base card + tag; Tokens and creators align with each other. Drop unneeded disambiguators (`Speed Turn`, `DEC-064`).

---

## 2. Card Text (`ocg_text`) & Core Terminology

* **`dump/terms.jsonl` Authority (`DEC-003`, `DEC-011`, `DEC-019`, `DEC-055`):** Single source of truth. Apply locked terms **only** when JA uses the OCG term (`魔法`, `天使`, `悪魔`, `アンデット`, `墓地`, `鳥獣`→`Bird-Beast`, `レリース`→`Release`), **never** to katakana English loanwords (`Fairy Dragon`, `Zombie Carrier`).
  * Keep distinct: `デーモン` = `Daemon` (archetype) vs. `悪魔族` = `Demon` (race); `魔術師` = `Spellcaster` (archetype) vs. `魔法使い族` = `Magician` (race).
  * `幻神獣族` = **`Mythic God Beast`** (`070`, matching the Mythic quartet `幻` → `Mythic`); `幻竜族` stays `Phantom Dragon`.
  * `FLAME Flame-Race` and `WATER Water-Race` are intentional; `Reverse` / `Reverse Summon` strictly for `リバース` / `反転召喚`.
* **Normal Monster Flavor Text (`DEC-007`):** Hold for human review if prose contains any word overlapping a locked game term (legacy TCG *or* migrated OCG) or Rush Duel series flavor references. Unambiguous Monster Race `-Type` → `-Race` fixes may be auto-applied.
* **Final-Item `-Race` (`DEC-009`):** Append `-Race` **only to the final race** in multi-race lists (`Beast-Warrior, Plant, Beast, and Insect-Race`).
* **Quoted Names in Text (`DEC-071`):** Speed Spell cards quote their full name (`"Speed Spell - X"`); ` (Tag Force Special)` variants quote the base name. Printed-quote names stay doubled (`""Case of K9""`). Family and Token quotes use OCG names, never TCG (`"Drunken"`, `"Tingling Token"`).
* **Rush race `魔導騎士族` = `Magical Knight` (`DEC-071`):** owner keep; Master `魔導騎士` names stay `Spellcraft Knight`.
* **Hands-Off UCTM Prose (`DEC-010`):** Never rewrite/paraphrase existing Ultimate Card Text Mod text (keep `Select`/`Choose`, `(s)`). Standardize plural-hedge `Cemetery` as **`Cemetery(ies)`**. Use **`choose`** for non-targeting selection in brand-new drafts.
* **Master `ocg_text` Line Breaks (`DEC-078`):** Enforced automatically by `sync_db.format_ocg_card_text()` (wired into `write_jsonl`, `export_db`, `check_invariants`, Studio `normalize_row`/`export_to_dump`, and `apply_text_mod.py`). Separates pre-`①` non-effect conditions, mid-box `"following effects"` HOPT headers, and trailing `per turn` / `per Duel` HOPT clauses onto their own LF (`\n`) lines while keeping `① ② ③` inline, splitting Pendulum boxes independently, preserving mid-sentence `; ①` and in-effect `"for the rest of this turn."` clauses, and keeping consecutive trailing HOPTs on a single line (Option A). Rush Duel (`[Requirement]`) and GBA cards are untouched.

---

## 3. Romanization, Katakana, Loanwords & Diacritics

### A. When to Keep Japanese Romanized (`DEC-059`, `DEC-060`, `DEC-061`, `DEC-063`)
Translate ordinary Japanese/katakana words **unless** romanization is supported by at least one of:
1. **Official TCG name** (including `tcg_name = null`, or partial romanization on a deity name like `Yakusa` → `Yakusaikazuchinokami`).
2. **Yugipedia primary** or **verified Yugipedia redirect** (e.g., `Oriori no Kamigami`, `Shichigosan Shugo`, `Akutsuki`).
3. **Official Korean card name** (`Kareiha`, `Kamaitachi`, `Yatonokami`, `Heno Kappa`).
4. **Locked/consistent family or folklore set:** `gaeru`/`kaeru`, Yokai Girls (`Haru Urara`, `Fuyu Sakura`, `Yashiki Warashi`), `Oni` (`おに`), `Yomi`, `Ghostrick` yokai, `Yosenju`, Wynn `-ryu` familiars (`Rasenryu`, `Ranryu`), `Deformer` onomatopoeia (`Pacchin`), `Rikka` katakana flowers (`Botan`), paired puns (`Akutsuki`/`Akunori`).
5. **Reference to a real game character:** `Ryukotsuki` (boss of *Getsu Fūma Den*).
6. **Explicit owner rulings:** `Daikaminari`, `Nezumi Hanabi` (word-spaced ateji), `Sekitori - Musoumaru`.

### B. How to Spell Romanized Japanese (`DEC-006`, `DEC-017`, `DEC-024`, `DEC-050`, `DEC-054`, `DEC-056`, `DEC-058`)
1. **If TCG is already romanized Japanese → follow TCG romanization** (`Gouki`, `Ryu-Ge`, `yosenju`, `Mooyan`, `Fuh-Rin-Ka-Zan`, `Jowgen`/`Kycoo` [avoiding Yugipedia macrons], `Tokusano Shinkyojin`, `Ryu Okami`, `Shateki`, `Mamemaki`, `Hanewata`, `Watapon`, `Majioshaleon`, `Zuttomozaurus`, `Samegalon`, `Yuhi`/`Kokoku`, `Fuma`/`Doji`).
   * *Exceptions:* Ignore TCG romanization errors on real references (`Ryukotsuki`, not `Ryu Kokki`, `DEC-060`) and TCG pun respellings when Yugipedia is katakana-faithful (`Kaen`, not `Kayenn`, `DEC-054`).
2. **Otherwise → Modified Hepburn with explicit typed long vowels (no macrons):** `ou`, `oo`, `uu`, `ei`, `ii`, `aa`, `ee`; `n` before `b`/`m`/`p`, `n'` before vowels/`y`; `cch` before `ch`; `ぢ`/`づ` → `ji`/`zu`.
   * *Family exception:* **Superheavy Samurai** keeps Yugipedia/family short vowels (`Chusai`, `Kagebo-C`, `Tetsudo-O`, `DoC-N`, `DEC-024`).
   * *Deity vs. place hyphenation:* Ruby-spelled deity names are **unhyphenated** (`Kawanokami`, `Yatonokami`, `Yakusaikazuchinokami`); places/rituals and `Mitsurugi` titles keep `-no-` (`Ama-no-Iwato`, `Mitsurugi-no-Mikoto, X`).
3. **`characters.jsonl` Only:** Macronless Modified Hepburn (`ou`/`oo` → `o`, `uu` → `u`), Given-Family order (`Yugi Muto`, `Jun'ya Kakizoe`).

### C. Katakana Fidelity vs. Real-Word Etymology, Diacritics & Symbols
* **Keep deliberately clipped/altered OCG katakana (`§5.8`):** `Stlitzia`, `Twoplaton`, `Tigel`, `Nasateiya`, `Baybalon`, `Vennu`, `Bassdru`, `Death Dendle`, `Mokomokko`, `Ooyatsuhime`, `Ldra` (*Galdrabók*). Also keep `Belone`/`Acro` where Yugipedia = TCG clips to a real word (`DEC-043`).
* **Fix Yugipedia misreadings when OCG katakana matches the real word (`1C.2`):** `Lars`, `Fortuna`, `Diabolo`, `Twinkle`, `Arch`, `Klein`, `Carbonara`, `Valuable`, `Vivid`, `Jundi`, `Lindorm`, `Kataphraktos`, `Azathoth`, `Machine` (not `Mashin`), `Kreis`, `Verger`, `Enginel`, `Aither`, `Idea`, `Verdandi`, `Freia`, `Benghalances`, `Gaiarm`, `Gearpard`, `Raisealter`, plus idiomatic plurals (`No More Bets`, `"Bulls"`, `King of the Beasts`).
* **Diacritics (`DEC-026`, `032`, `036`, `039`, `040`, `045`, `048`, `054`, `059`):** Restore real French/German/Spanish/Norse diacritics even without a redirect (`Ángel`, `Réveil`, `Nächster`, `Étranger`/`Étrangeyes`, `Fräulein`, `König`, `Walküre`/`Walküren`, `École`, `Tannhäuser`, `Bifröst`). **Strip** Chinese Pinyin tone marks (`Xiang Qing`).
* **Greek Letters (`DEC-041`):** Keep glyphs for common letters (`α`, `β`, `γ`, `δ`, `μ`, `ν`, `Σ`, `Ω`); spell out archaic letters (`Digamma`). Keep printed Latin letters (`XENO`, `Enneacraft - Asta.PIXIEA`, `DEC-026`, `050`).

---

## 4. Formatting, Punctuation, Word Order & Grammar

* **Dashes:**
  * Paired JA dashes (`－...－`) → tight paired em dashes (` —Subtitle—`; trailing space only before variant tags, `DEC-008`).
  * Strip seed-only ` - ` whenever JA has no `－` (even if Yugipedia has it, `DEC-029`, `042`, `055`, `063`, `070`). **Exception:** the Numbers family keeps its Yugipedia-majority ` - ` between title and name (`070`). Preserve real `－` (`焔聖剣－X`, `Sekitori - Musoumaru`).
  * Expanded single-letter/code archetypes use spaces (`Destiny HERO`, `Evil HERO`, `Heroic Champion`, `Security Force`); keep `-` only on unexpanded code prefixes or fixed compounds (`X-Saber`, `Rescue-ACE`, `DEC-004`).
* **Commas (`§4.4`, `DEC-013/014` retired, `024`, `026`, `050`, `054`, `059`, `066`):**
  * In Japanese-order `[Title][Name]` compounds (spaced or unspaced), use a comma **strictly** after `of [Noun]` phrases (`King of Wishes, Hope`, `Knight of Legend, Timaeus`, `King of Ashes, Ash Gash`). Drop non-`of` commas (`Future King Hope`, `Citadel in the Sky Coulomb`).
  * In `Name the Epithet` order, add a comma if the name itself begins with `The` (`The End, the Divine Mad Demon of Despair`, `DEC-066`).
* **Leading Articles (`§4.5`, `DEC-018`, `034`, `035`, `044`, `045`, `048`):** Strip unprompted leading `The`/`A`/`An` on noun phrases, after ` - `, and inside `~ ... ~` subtitles without `ザ`. **Only exemptions:** (1) finite verb clauses (`A Melffy Has Fallen Over`), (2) katakana `ザ`/`ジ` (`The Beast, the True Dragon King`), and (3) Three Egyptian Gods, Three Sacred Beasts, and support cards naming them (`The True Sun God`, `The Revived Sky God`, `The Awakened Three Mythic Demons`).
* **Title Case & Quotes (`§4.6`, `DEC-034`, `038`, `041`, `045`, `056`, `062`):**
  * Always capitalize **`That`** (even over verbatim Yugipedia/TCG `that`), trailing prepositions (`Lead To`), and verbs (`Has`). Keep `for` lowercase.
  * Preserve printed JA `“”` as ASCII `""` even if Yugipedia/TCG drop them (`Tri-Brigade Arms "Mouser"`). Title-case all-caps Latin words inside quotes to match their family (`"Resort"`).
* **Ordinals (`DEC-032`):** Keep `#` for `号` / `第X` per Yugipedia (`#55`, `#7`).
* **Word-Order & Family Consistency (`§4.1`, `DEC-024`, `041`, `053`):**
  * Single-`－` `[Epithet]－[Name]` and unspaced `[Epithet] [Name]` generally follow Yugipedia `Name, (the) Epithet` when aligned, *unless* overridden by a family lock (see §7).
  * Keep one rendering per shared JA prefix, one spelling per character in a family (`Neiroi`, `Roardrake`, `Fadronir`), and distinct English for distinct kanji inside one family (`焔` `Infernos` vs. `炎` `Flames`; `豪傑` `Champion` vs. `英雄` `Hero`).

---

## 5. Anti-Doubling (`1C.4`) Reference Table

Whenever JA pairs a kanji/native term with its exact katakana English equivalent, render the kanji half with an established synonym (**except** where Priority 1 series lock [`DEC-058`] or established family wording [`DEC-066`] overrides):

| Japanese Pair | Settled English Pair | Precedent |
|---|---|---|
| `竜` + `ドラゴン` | **Wyrm** + Dragon | `005`, `039`, `040` |
| `海月` + `ジェリーフィッシュ` | **Sea Moon** + Jellyfish | `005` |
| `騎士` + `ナイト` | **Cavalier** + Knight | `022`, `032` |
| `呪` + `カースド` | **Accursed** + Cursed | `026` |
| `影絵` + `シャドー` | **Silhouette** + Shadow | `026` |
| `守護` + `ガーディアン` | **Protector** + Guardian | `028` |
| `世界` + `ワールド` | **Realm** + World | `032`, `045` |
| `混沌` + `カオス` | **Turmoil** + Chaos | `032` |
| `時の機械` + `タイム・マシン`/`エンジン` | **Chrono Contraption** + Time Machine/Engine | `034` |
| `零` + `ゼロ` | **Null** + Zero | `035` |
| `傀儡` + `パペット` | **Marionette** + Puppet | `036` |
| `儀式` + `リチューアル` | **Rite** + Ritual | `036` |
| `雷` + `サンダー` | **Lightning** + Thunder | `040`, `066`, `070` |
| `鮫` + `シャーク` | **Selachian** + Shark | `042` |
| `蛇眼` + `スネークアイ` | **Serpent Gaze** + Snake-Eye | `043` |
| `戦士` + `ウォリアー` | **Combatant** + Warrior | `046` |
| `融合` + `フュージョン` | **Synthesis / Coalescence** + Fusion | `047` |
| `王` + `キング` | **Monarch** + King | `048`, `058` |
| `地獄` + `ヘル` | **Underworld** + Hell | `050` |
| `仮面` + `マスクド` | **Visored** + Masked | `050` |
| `忍犬` + `ドッグ` | **Nin-Ken** + Dog | `051` |
| `鍵` + `キー` | **Clavis** + Key | `054` |
| `ウニ` + `アーチン` | **Echinoid** + Urchin | `054` |
| `鉄` + `アイアン` | **Steel** + Iron | `054` |
| `姫` + `プリンセス` | **Damsel** + Princess | `055` |
| `番犬` + `ウォッチ・ドッグ` | **Sentry Canine** + Watch Dog | `055` |
| `炎` + `フレイム` | **Blazing** + Flame | `058` |
| `女王` + `クイーン` | **Regina** + Queen | `059` |
| `胞` + `スポーア` | **Seed** + Spore | `059` |
| `亀` + `タートル` | **Tortoise** + Turtle | `067` |
| `拳` + `フィスト` | **Blow** + Fist | `068` |
| `洗脳` + `ブレインコントロール` | **Mindwash** + Brain Control | `069` |

*(Also kept: `Masterful Spellcrafter` avoiding `Master…Master` [`033`], `Kindred Gravitation - Attribute Gravity` [`048`], `Seer of the Time Flower - Fleur de Sage` [`058`].)*

---

## 6. Collision-Avoidance & Standard Lexical Mappings

* **General Rules:** Keep Yugipedia's sentence structure and swap **only** the colliding word (`DEC-042`, `049`, `056`). Prefer a verbatim Yugipedia redirect over a custom avoider (`DEC-025`, `033`, `054`). **For katakana loanwords**, avoiders must remain katakana-faithful via variant/archaic respelling (`Skraper`, `Warriour`, `Syber`, `Spiritial`), never unrelated synonyms (`DEC-035`, `048`).

| Japanese / Source Word | Avoids / Context | Settled Rendering | Precedent |
|---|---|---|---|
| `スクレイパー` / `ウォーリアー` / `サイバー` | `sukurappu` / `woriaa` / `cyber` | **Skraper** / **Warriour** / **Syber** | `029`, `035`, `048` |
| `戦士` / `武者`・`武士` / `剣士` / `闘士` | `woriaa` & distinctions | **Combatant** / **Samurai** / **Swordsman** / **Fighter** | `019`, `030`, `032`, `042`, `046` |
| `蛮` | `baabarian` | **Savage** | `023` |
| `心` / `Heartfelt` / `Heartless` | `haato` / `heart` | **Mind** / **Regretful** / **Ruthless** | `024`, `054`, `056` |
| `変更` / `交換` | `change` | **Modification** / **Swap** | `025`, `064` |
| `幻` / `幻の` / `幻影` (no `ファントム`) | `fantomu` (`幻竜` stays `Phantom Dragon`; race `幻神獣` → `Mythic God Beast`, `070`) | **Illusory** / **Illusion** / **Fantasy** | `026`, `058`, `064`, `066` |
| `霊` / `Spiritual` / `聖` (no `セイクリッド`) | `ritua` / `seikuriddo` | **Spirit** (`Spiritial`) / **Holy** | `042`, `048`, `064`, `068` |
| `傀儡` / `魔弾の射手` | `papetto` / `juushi` | **Marionette** / **Magibullet Shooter** | `022`, `033`, `036` |
| `鮫`・`サメ` / `月影` / `電脳` | `shaaku` / `muunraito` / `cyber` | **Selachian** (or `Samegalon`) / **Moonlit** / **Electronic Mind** | `042`, `048`, `049`, `066` |
| `深淵`・`奈落` / `茨` / `翻弄` | `abisu` / `roozu` / `toi` | **Depths** (both; `深淵` `Chasm` retired, `074`) / **Briar** / **Elusive** | `027`, `049`, `055`, `074` |
| `珠`・`宝玉` / `宝石` / `生贄` | `hougyoku` / `jemu` / `sakurifaisu` | **Orb** / **Crystal** / **Sacrificial** or **Offering** | `035`, `050`, `057` |
| `カウンター` / `エンカウンター` / `スマイル` / `陽炎` | `kauntaa` / `sumairu` / `heizu` | **Resilience**, **Retaliatory**, **Encount**, **Meeting** / **Smiling** / **Heat Shimmer** | `054`, `057`, `059`, `066` |
| `彼岸`・`カクリヨ` / `電磁` / `正義の味方` | `higan` / `Magnet` / `aarii_obu_jasutisu` | **Netherworld** / **Electromagnetic** (closed) / **Champion of Justice** | `051`, `057`, `061` |
| `穴` / bare `融` / `創争` | `Hole` / `fusion` / `Chaos` | **Pit** / **Fusing** / **Creation Strife** | `067`, `068` |
| **`鬼` readings:** `おに` / `き` / `鬼神` (`きしん`) | Reading-dependent | **Oni** / **Ghost** / **Fierce God** | `028`, `035`, `054`, `060` |
| `死霊` / `死神` / `物の怪` / `影武者` | Standard DB lexical locks | **Ghost** / per-card Yugipedia (`Grim Reaper`/`Reaper`/`Death God`) / **Wretched Ghost** / **Body Double** | `038`, `050`, `060`, `061` |
| `混沌` (non-`kaosu`) | Context-dependent | **Chaotic** (adjectival `Name the Title`) / **Turmoil** (comma titles & `1C.4`) | `028`, `032`, `066` |
| `帝` (even unlinked) vs. `王` | Monarch/Emperor split | **Emperor** (`帝`) vs. **Monarch** / **King** (`王`) | `056`, `066` |
| `守護神` / `キマイラ` (unlinked) / `封魔` | Context-dependent | **Defender God** (Exodia/Exxod) vs. **Tutelary Deity** / **Chimera** / **Sealing Magic** (`Magic-Sealing`) | `028`, `030`, `052` |
| **Shared-prefix locks** | Uniform across families | `琰魔竜` **Enma Dragon** (`022`), `電磁石` **Electric Lodestone** (`032`), `海咬龍` **Marine Biting Dragon** (`032`), `雷神` **Thunder God** (`035`), `閃術兵器` **Flash-Tactical Weapon** (`041`), `神鳥` **Divine Bird** (`042`), `一族` **Tribe** (`050`), `木人` **Wooden Man** (`050`), `超戦士` **Super Combatant** (`055`), `機動要塞` **Mobile Fortress** (`056`), `巨神竜` **Giant Divine Dragon(s)** (`056`), `超電導` **Superconductive** (`059`), `六武` **Six War** (`060`), `超魔` **Super Magical** (`063`), `暗黒の邪竜` **Wicked Dragon of Darkness** (`067`) | Various |

---

## 7. Locked Archetypes, Series & Family Templates

### Key Locked Archetypes & Series (Stage 0a/0b + Later Amendments)
* **Unified / Special Case:** `yuugou_fyuujon` → **`fusion`** (`tcg_name`: `"Fusion; Polymerization"`, `DEC-002`); `gaeru` → **`gaeru`**, `kaeru` → **`kaeru`** (all member puns romanized from kana in `DEC-006` Hepburn: `Desugaeru`, `Yomigaeru`, `Negaeru`, `Migaeru`, `Entermate Hikkurikaeru`, `DEC-052`); `reon` → **`-leon`** (`DEC-065`); `reddo_deemon` → lowercase **`red Daemon`** so `Scarred Daemon` keeps the substring (`DEC-074`).
* **Mythic Quartet (`DEC-019`, `020`, `021`):** `genma` → **`Mythic Demon`**, `sangenma` → **`Three Mythic Demons`**, `sangenshin` → **`Three Mythic Gods`**, `genjuu` → **`Mythic Beast`**, `genjuuki` → **`Mythic Beast Machine`**.
* **Gaia Reorder (`DEC-040`):** `ankokukishigaia` → **`Gaia the Dark Knight`**, `ryuukishigaia` → **`Gaia the Dragon Knight`**, `kishigaia` → **`Gaia the`**; pattern `[Suffix] Gaia the [Epithet] Knight`.
* **Walküre (`DEC-045`):** `warukyuure` → **`Walküre`** (`Walküren Ritt`).
* **Other Stage 0a Archetypes (`DEC-019`):** `genouryuu` `Phantasmagoric Dragon`, `genseki` `Primoredial`, `gensou` `Fantasia`, `gensounootohime` `Fantasia Princess`, `gouki` `Gouki`, `gunkan` `Suship`, `hakai`/`hakaishin` `Hakai`/`Hakaishin`, `harukeshou` `Vernalizer Fairy`, `houkai` `Houkai`, `ikai` `Ikai△`, `juunishishi` `Juunishishi`, `rokubushuu`/`kagerokubushuu`/`rokubushiki` `Six Warmen`/`Shadow Six Warmen`/`Six Warstyle`, `kenran` `Magnifistorm`, `kowakuma` `Mesmerizing Maneater`, `nekurosu` `Necloth`, `ninpou` `Ninpou`, `Rank-Up/Down-Magic`, `ryuuge` `Ryu-Ge`, `seireijuu` `Noble Spirit Beast`, `souten` `Souten`, `takemitsu` `Bamboo Sword`, `tenki` `Weathery`, `densetsunokishi` `Knight of Legend`, `ereki` `Elek`, `jishakunosenshi` `Lodestone Combatant`, `majutsushi` `Spellcaster`, `surasshubasutaa` `/Buster` (unspaced), `touki` `Battle Tool`, `keiyakusho` `Covenant`, `retsuou` `of Kings`; `jemu` kept `Gem`.
* **Other Stage 0b Series (`DEC-020`):** `True Six Warmen`, `Black Time Spellcaster`, `Cataclysmic Spirit Charmer`, `α Burn`, `Transcendrake`, `Delight Princess`, `Wicked Dog`, `:P`, `Atlantis, the Dragon City`, `Deep Sea`, `Sky Demon God`, `Yokai Girl`, `Blessed Lightning`, `Little Person`, `Signature Move`, `Match Kill`, plus Title-Case metadata series.

### Key Family Word-Order & Template Locks
* **Keep Japanese `[Archetype/Prefix] [Name]` order:** `DDD X King <Name>` (`025`), `Jack-Knights Orphegel <Name>` (`030`), `X Palladion` (`036`), `Holy Sword <Name>` (no ` - `, `041`), `Snow/Clear/Moon Weathery <Name>` & `[Adj] Weathery Condition` (`045`), `X Draco` (`手Xドラコ`, `062`), `Mythic Sword X` (`幻刃`, `062`), `X Emblema` (`026`), `Horus the Black Flame X` (`030`), `DDDD` (`025`), `[Era] Petrifaction Cavalier Skull [X]` (`032`), `The Heavens/Material/Spiritial Road` (`048`).
* **Keep `Name (,) the [Epithet]` / `[Title]` order:** `Bee Force` / `Black Feather` (`023`), `Mayakashi` (`034`), `[X]の忍者－[Name]` → `Name the X Ninja` (except `黄昏`/`機甲`/`ヴァリアンツ`, `036`), `Labrynth` singular `Name the Labrynth Servant/Butler` (`037`), `Rikka` `Name the Rikka X` (`038`), `Dragon Rulers` `Name, Dragon Ruler of X` (`041`), `True Dragon` / `Simorgh` / `Shinra` / `Voiceless Voice` / `White Forest` (`042`), `High Emperor` (`044`), `Emperor's Squire` (`056`), `Superconductive` `Name the Superconductive X` (`059`), `Shadow Flowerfang` (`063`), `Skysavior` `Name the Skysavior X` for every `蒼救(の)X Name` (`064`, `074`), Rush `Spirit X Art Master` (`068`).
* **Specific Templates:** `Spirit [Attr] Art - "<Translated Kanji>"` (`024`); `[Name] of the Four Heavenly Dragons` (`026`); `Branded in <Color>` (`037`); `Meteor/Star Sign/Super-Rebirth of the Sacred` (`041`); `Name of the Souten Fists/Feet` (`042`); `One Lurking in the X` (`051`, `055`); `Sword of Kusanagi` / `Magatama of Yasaka` / `Mirror of Yata` (`060`, `061`); `Early αccess Burn Drake` (`062`); `Spiral, the Phantasmagoric Dragon` vs. `Phantasmagoric Dragon Spiral X` S/Ts (`028`).

---

## 8. Retired / Superseded Precedents & Watchlist

* **Retired / Superseded:**
  * `DEC-013`/`014` → retired (replaced by strict `of`-comma rule in §4.4).
  * `DEC-006` → amended by `DEC-017` (TCG-romanized Japanese wins) and `DEC-059`/`060`/`063` (source-support rule).
  * `DEC-020` Gaia keep → superseded by `DEC-040` (`Gaia the …`).
  * `DEC-011` race term `Phantom God Beast` → amended by `DEC-070` (`Mythic God Beast`).
  * `DEC-069` Miracle Stone dash keep → amended by `DEC-070` (stripped on `14557`/`3628`).
  * `深淵` → `Chasm` (`027`/`049`) → superseded by `DEC-074` (`Depths`).
  * `DEC-028` `Sleep Gaeru` → superseded by `DEC-052` (`Negaeru`).
  * `DEC-030` `Shinigami` keep → superseded by `DEC-060` (per-card Yugipedia).
  * Unsupported romanization keeps in `DEC-048`, `052`–`058` → superseded by `DEC-060`/`061` (`Mallet of Luck`, `Wretched Ghost`, `Swallow Flip`, `Acorn/Pinecone Fairy`, `Great Wolf Thunderclap`, `Corner Squid`, `Thunder God of Everlasting Summer`, `Inaba White Rabbit`, `Crow Tengu`, `Evil Horizontally-Striped Zebra`, `Blood Blossoms from the Netherworld`).
* **Completion Status & Explicit Cross-Stage Follow-Ups to Double-Check:**
  * **Completed:** Stage 0a (`615/615` archetypes), Stage 0b (`369/369` series), Stage 1 (`8,225` archetype-linked Master cards), Stage 2 (Rounds 1–12 through id `900036` + romanized-name audit), and Stage 3b (Rush Batches 1–41 through id `24157`).
  * **Explicitly flagged follow-ups (verify applied if not already swept in later Bucket A passes):** `4206` (`プチリュウ` → `Pettyryu`, `DEC-030`); unlinked Master `10824`/`10825` (`…の騎士ガイア`) and Rush Gaia card names (`19309`, `19995`, `22233`, …, `DEC-040`).

---

# Part II — Full Decision Log

*Verbatim `DEC-001`…`DEC-069` entries. Grep `### DEC-###` for a single entry; Part I is the topical index.*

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
  - **`genouryuu` (`Phantasmagoric Dragon`) & `gaeru` family locks (`12942`, `12971`–`12973`, `13741`):** Monster uses redirect **`Spiral, the Phantasmagoric Dragon`** (`§4.1`), while Spells/Traps keep uniform **`Phantasmagoric Dragon Spiral Crash/Hold/Wave`**; `13741` keeps literal-kanji **`Sleep Gaeru`**. *(Superseded by `DEC-052`: `13741` → `Negaeru`.)*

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

### DEC-048 — Stage 2 Round 1 Bucket B Settlement Sweep (`#1`–`#17`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`), `dump/gba_cards.jsonl` (`ocg_text`)
- **Ruling:** Resolved all `17` Bucket B items from Stage 2 Round 1 (Batches 1–8, unlinked ids `3400`–`4239`). The owner approved the recommended option for every item except `#3` and `#7`–`#9` (option B, keep). Totals: `9` card renames, `8` keeps, `1` external `ocg_text` cascade row (`gba_cards` `666`), `0` collisions. Reusable precedents:
  - **Romanized Japanese treasure names stay romanized (owner ruling, `#3`, extends `DEC-028`/`DEC-029` folklore names):** keep `3578` **`Speed Spell - Uchide-no-Kozuchi`** (`打ち出の小槌`) over Yugipedia's `Strike Mallet`; base `6541` keeps `Uchide-no-Kozuchi`.
  - **`ザ・Xロード` keeps the `Road` reading (owner ruling, `#7`–`#9`):** keep `3730` **`The Heavens Road`**, `3731` **`The Material Road`**, `3732` **`The Spiritial Road`** over Yugipedia/TCG `Lord` (`Spiritial` stays as the `ritua` collision-avoider).
  - **Leading article dropped inside a Speed Spell subtitle, with the natural interior article (`§4.5`, `#1`):** `3407` **`Speed Spell - Wingbeat of a Giant Dragon`**; base `5343` follows as `Wingbeat of a Giant Dragon`.
  - **`ウォーリアー` collision-avoider uses the archaic spelling `Warriour` (`DEC-035` katakana-faithful avoider, `#12`/`#13`):** `4035` **`Mountain Warriour`**, `4036` **`Undead Warriour`** (Yugipedia `Warrior` hits `woriaa`).
  - **`1C.2` real-word spelling (`#5`, `#14`):** `3697` **`Labyrinth of Klein`** (verified redirect), `4049` **`Carbonara Combatant`**.
  - **`月影` avoiding `Moonlight` (`muunraito`) (`#4`):** `3649` **`Moonlit Dragon Quilla (Tag Force Special)`** (seed-only ` - ` stripped); base `8654` follows.
  - **French accents restored (`DEC-036`/`DEC-045`, `#6`):** `3712` **`École de Zone (Tag Force Special)`**; base `16415` follows.
  - **Tier 3b `好敵手` names (`#10`):** `3753` **`Rival's Name`** (Yugipedia primary with the leading `The` stripped).
  - **Yugipedia primary over a redirect when stripping a seed-only ` - ` (`#16`):** `4239` **`Nightmare the Dark Devil`**.
  - **Keeps:** `3442` `Speed Spell - Countdown to the End` (base `5788` stays), `3783` `Kindred Gravitation - Attribute Gravity` (`1C.4`), `4105` `Ghost Monarch —Pumpking—` (`王`+`キング` → `Monarch`+`King`; `22344` should follow), `4203` `Zombie Lump`.
  - **Round 1 Bucket A conventions (now settled):** Tag Force / Speed Spell variants align with their base card's settled name plus the suffix; Tokens follow their creator's name (`Doubleguy Token`, `Demon Balsam Token`); seed-only ` - ` stripped on `[Epithet] [Name]` cards using Yugipedia `Name the Epithet` / `Name, Epithet` order (`Djinn the Watcher of the Wind`, `Doma, Angel of the Silence of Death`).

### DEC-049 — Stage 2 Round 2 Bucket B Settlement Sweep (`#1`–`#13`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`)
- **Ruling:** Resolved all `13` Bucket B items from Stage 2 Round 2 (Batches 9–16, unlinked ids `4240`–`4901`). The owner approved the recommended option for every item. Totals: `12` card renames, `1` keep, `1` external `ocg_text` cascade row (`5238`), `0` collisions. Reusable precedents:
  - **`鮫`/`サメ` collision-avoider → `Selachian` (extends `DEC-042` #2, `#5`/`#7`):** `4443` **`Deep-Sea Selachian`**, `4571` **`Man-Eating Black Selachian`** (`Shark` hits `shaaku`).
  - **Yugipedia structure kept, only the colliding word swapped (`DEC-042` #4, `#6`/`#8`/`#9`/`#12`):** `4552` **`Fish Wow Combatant`** (`woriaa`), `4585` **`Flower Blooming in the Chasm`** (`abisu`), `4600` **`Evil Spirit That Lives in the Briar`** (`roozu`), `4637` **`Moonlit Maiden`** (`muunraito`, matching `DEC-048` #4 `Moonlit`).
  - **`闇の` → `of Darkness` when Yugipedia's `Dark X` is taken (`#1`):** `4247` **`Assassin of Darkness`** (`Dark Assassin` is `7727`).
  - **`電脳` → `Electronic Mind` when `Cyber` hits `cyber` (`#13`):** `4819` **`Electronic Mind Amplifier`** (matching `13166`).
  - **TCG romanization over Yugipedia short vowels when the TCG is already Japanese (`DEC-017`, `#3`):** `4344` **`Mooyan Curry`**.
  - **Common-word puns/kana translated (`DEC-021`, `#4`/`#11`):** `4360` **`Stuffed Animal`**, `4668` **`Insecticide of the Spiked God`**; but romanized proper-name TCG names stay (`#10` keep `4655` **`Hibikime`**, extends `DEC-046`/`DEC-048` #3).
  - **Yugipedia primary over redirect (`#2`):** `4385` **`La Jinn the Magical Genie of the Lamp`** (`4155` `Majin of the Lamp` to be aligned in its batch).
  - **Round 2 Bucket A conventions (now settled):** Yugipedia literal translations replace TCG romanizations of ordinary Japanese words (`Crab Helmet`, `Crab Spider`, `Dung Beetle`, `Cluck`); `[Epithet] [Name]` seed dashes become Yugipedia `Name the Epithet` order; linked-series wording is incorporated (`Invader from a Different Dimension`).

### DEC-050 — Stage 2 Round 3 Bucket B Settlement Sweep (`#1`–`#21`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `21` Bucket B items from Stage 2 Round 3 (Batches 17–24, unlinked ids `4902`–`5665`). The owner approved the recommended option for every item except `#15` (option C). Totals: `17` card renames, `4` keeps, `3` external `ocg_text` cascade rows (`3912`, `5103`, `5588`), `0` collisions. Reusable precedents:
  - **`死霊` → `Ghost` (Yugipedia, family ruling, `#1`/`#6`/`#7`/`#17`/`#18`):** `4961` **`Ghost's Invitation`**, `5229` **`Ghost Earl`**, `5264` **`Ghost's Nest`**, `5526` **`Soul-Shaving Ghost`**, `5528` **`Nightmare-Riding Ghost`** (matching `5482` `Ghost-Controlling Puppet Master`). Later unlinked `死霊` cards (`5935`, `6001`, `14056`, `18661`, `20389`–`20391`) follow Yugipedia `Ghost` where their own Yugipedia says so; `19920` `Zoma the Earthbound Dead Spirit` (Stage 1, Yugipedia `Dead Spirit`) stays.
  - **`1C.4` anti-doubling with a new pair (`地獄` + `ヘル`, owner ruling, `#15` C):** `5489` **`Underworld Poet Hellpoemer`** (seed-only ` - ` stripped; `地獄` → `Underworld` avoids `Hell … Hell`). `#4`: `5094` **`Masked Hellraiser the Visored Demon Beast`** keeps the established `Visored` avoider for `仮面` + `マスクド` in Yugipedia's `Name the Epithet` order.
  - **TCG spelling of romanized proper names in `Name the Epithet` order (`DEC-017`, `#9`/`#10`):** `5247` **`Jowgen the Spirit Purifier`**, `5248` **`Kycoo the Spirit Eradicator`** (over Yugipedia `Jōgen`/`Kaikū` macrons).
  - **Common-word kanji compounds translated (`DEC-021`/`DEC-049` #4, `#8`/`#13`):** `5237` **`Magical Drizzle`**, `5382` **`Immortal Bird`** (`7363` `Kyubi-no-Kitsune` should follow with Yugipedia `Nine-Tailed Fox`); but folklore proper names stay romanized (`#12` keep `5374` **`Inaba-no-Shirousagi`**).
  - **Printed capitals kept (`#3`):** `5035` **`XENO`** (verified redirect; `Ｘ・Ｅ・Ｎ・Ｏ`, like `XYZ`).
  - **Colliding word swapped, structure kept (`DEC-049` #6, `#5`):** `5106` **`Mask of Sacrificial Sealing`** (`Sacrifice` hits `sakurifaisu`). `#19` keep `5540` **`Royal Offering`** (`Tribute` is the TCG game term; `Sacrifice` collides).
  - **Broken literalism / article fixes (`1C.1`, `§4.5`, `#11`/`#14`):** `5332` **`Feint Plan`**, `5441` **`Curse of the Royal Family`** (matching `5231` `Temple of the Royal Family`).
  - **Series wording incorporated with Yugipedia literal (`DEC-015`, `#16`):** `5508` **`Large Wooden Man Inpachi`**; Inpachi siblings `5876`/`6172`/`6093` should follow (`Wooden Man` for `木人`).
  - **Katakana-faithful redirect (`§5.8`, `#21`):** `5589` **`Death Dendle`** (`デンドル`, matching TCG `Dendle`).
  - **Keeps:** `#2` `4952` `Law of the Tribe` (one rendering of `一族`, matching `8344`/`13703`), `#20` `5550` `Dragon's Blood Relative` (Yugipedia primary over redirect).
  - **Round 3 Bucket A conventions (now settled):** Egyptian Gods use Yugipedia literals with `The` (`4998` `The Giant Divine Soldier of Obelisk`, `4999` `The Sky Dragon of Osiris`, matching `5000`); Yugipedia's non-`of` comma is dropped when stripping a seed dash (`Masked Witch Doctor Cursed Gyura`, `Vise Devil Viser Death`, `§4.4`); `属性` Spirit cards use `Name the X Spirit` order (`Ifrit the Spirit of Flames`, `Aquaria the Water Spirit`).

### DEC-051 — Stage 2 Round 4 Bucket B Settlement Sweep (`#1`–`#6`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`)
- **Ruling:** Resolved all `6` Bucket B items from Stage 2 Round 4 (Batches 25–32, unlinked ids `5667`–`6544`). The owner approved the recommended option for every item except `#3` (option C). Totals: `4` card renames, `2` keeps, `0` external `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **`1C.4` anti-doubling with the TCG romanization as collision-avoider (`#1`):** `5704` **`Nin-Ken Wonder Dog`** (`忍犬` + `ドッグ`; Yugipedia `Ninja Dog` hits `ninja`; seed-only ` - ` stripped).
  - **`Xに潜む者` → `One Lurking in the X` (family lock with `5219`, `#2`):** `5878` **`One Lurking in the Crater`**.
  - **Proper names that are game/historical references stay romanized (`#3` C, `#4`, `#5`):** keep `5902` **`Ryukotsuki`** (`龍骨鬼` is the name of the final boss of the Famicom game *Getsu Fūma Den*, so it is a proper name, not a common compound; TCG `Ryu Kokki` misread `つ` as the sokuon `っ`; compare `5901` `Getsu Fuhma`); keep `6092` **`Watapon`** (coined creature name, TCG romanized, like `DEC-049` #10 `Hibikime`); `6222` **`Fuh-Rin-Ka-Zan`** (Takeda Shingen's motto; TCG romanization wins per `DEC-017`).
  - **Colliding archetype phrase swapped, Yugipedia order kept (`DEC-049` #6, `#6`):** `6298` **`Kaibaman the Champion of Justice`** (Yugipedia `Ally of Justice` hits `aarii_obu_jasutisu`); `21432` `Legend of Justice - Kaibaman` should follow in its batch.

### DEC-052 — Stage 2 Round 5 Bucket B Settlement Sweep (`#1`–`#15`) & `gaeru` / `kaeru` Romanization
- **Date:** 2026-11-29
- **Status:** Active (supersedes the `DEC-028` `13741` `Sleep Gaeru` keep)
- **Scope:** `dump/archetypes.jsonl`, `dump/series.jsonl`, `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `15` Bucket B items from Stage 2 Round 5 (Batches 33–40, unlinked ids `6545`–`7642`). The owner approved the recommended option for every item except `#5` and `#9` (option B, keep) and replaced `#15` with a family-wide frog ruling. Totals: `21` card renames, `1` archetype rename, `1` series rename, `5` external `ocg_text` cascade rows (`3786`, `6435`, `7601`, `7646`, `9504`), `0` collisions. Reusable precedents:
  - **Frog pun families are romanized from the kana, with lowercase locked strings (owner ruling, `#15`):** archetype `gaeru` (`ガエル`) → **`gaeru`** (`tcg_name` stays `Frog`) and series `kaeru` (`カエル`) → **`kaeru`** (`tcg_name` backfilled to `Toad`), so the lowercase-initial auditor rule matches both `Gaeru …` and `…gaeru`. Member names are the romanized Japanese reading (`DEC-006` Hepburn), not translations of the kanji puns: `6424` **`Desugaeru`**, `6426` **`Hikigaeru`**, `6603` **`Yomigaeru`**, `6604` **`Amagaeru`** (`悪魔ガエル` read `あまガエル`), `6614` **`Gaeru Sandesu`** (`・` → space), `7602` **`Kangaeru`**, `7788` **`Machigaeru`**, `7943` **`Uragaeru`**, `8145` **`Michigaeru`**, `8469` **`Kigaeru`**, `13741` **`Negaeru`**; `8809` **`Ikikaeru`**, `12642` **`Mochikaeru`**; keep `7601` **`Irekaeru`**, `9504` **`Sashikaeru`**. `3786` **`Amphibian Angel - Migaeru`** keeps its translated kanji prefix and closes `ミ・ガエル` into one word so the *Michael* pun reads clearly (owner follow-up). Owner follow-up: `11219` `ＥＭヒックリカエル` is linked to series `kaeru` and renamed **`Entermate Hikkurikaeru`** (`tcg_name` stays `Performapal Turn Toad`). Quoted `"Gaeru"` archetype references now read `"gaeru"`.
  - **A Yugipedia-documented intended reading beats a katakana-literal redirect (`#9` B):** keep `7187` **`Hero Arrive`** (Yugipedia trivia: `ヒーローアライブ` was presumably meant as *arrive*; the TCG `A Hero Lives` is the mistranslation).
  - **Custom seed wording kept when the Yugipedia literal would echo the English subtitle (`#5` B):** keep `6746` **`Trespassing Prohibited! No Entry!!`**.
  - **`守護神` on the Exodia/Exxod pair → `the Defender God` (`#2`):** `6640` **`Exxod, the Defender God`** (matching `14367`); other `守護神` cards keep `Tutelary Deity` (`#11` keep `7222` `Tutelary Deity Pike`).
  - **Other renames:** `6594` **`Disciple of Magic-Sealing`** (`封魔` family; `Sealed`/`Forbidden` collide), `6694` **`Layard the Liberator`** (TCG, Step 2), `6759` **`Mausoleum of the Dead Emperor`** (restores `死`), `7199` **`Valuable Armor`** (`1C.2`, redirect), `7357` **`Haunted Shrine of Mononoke`** (common noun `祠` translated, folklore `Mononoke` kept), `7374` **`Chimera, the King of Beasts`** (`DEC-043`, unlinked to series `kimaira`), `7477` **`Opening Shot of the Decisive Battle`** (`1C.1`, idiom `火蓋を切る`).
  - **Keeps:** `6705` `Transformation into a Light God`, `6916` `Accumulated Blessings`, `6937` `Abaki` (Yugipedia/TCG primaries or coined names).

### DEC-053 — Stage 2 Round 6 Bucket B Settlement Sweep (`#1`–`#12`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `12` Bucket B items from Stage 2 Round 6 (Batches 41–48, unlinked ids `7643`–`8851`). The owner approved the recommended option for every item except `#2` and `#4` (option B). Totals: `7` card renames, `5` keeps, `2` external `ocg_text` cascade rows (`3947`, `8491`), `0` collisions. Reusable precedents:
  - **Katakana-faithful coined name beats a Yugipedia respelling (`#1`, `#6`):** `7659` `光帝クライス` → **`Kreis the Light Emperor`** (`クライス` = German *Kreis*, as the verified redirects spell it; Yugipedia primary `Chris` would be `クリス`; series `tei` keeps `Emperor` in `Name the X Emperor` order); `8157` `ダーク・ヴァージャー` → **`Dark Verger`** (TCG; `Verdure` would be `ヴァーデュア`).
  - **TCG romanization of a kanji compound kept over a translation (`#4` B, `DEC-017`):** `7855` `邪神機－獄炎` → **`Darkness Gear - Goku En`** (TCG `Malevolent Mech - Goku En`; redirect `Imprisoning Flames` not adopted; real `－` kept).
  - **TCG-romanized creature names of ordinary words kept (`#2` B, extends `DEC-051` #4 `Watapon`):** keep `7661` **`Hanewata`** over Yugipedia `Winged Cotton`.
  - **Creator aligns with its settled Token (`#3`):** `7669` `ツクシー` → **`Horsetail`** (matching `3947` `Horsetail Token`; Yugipedia `Horse Tail` split not kept).
  - **`1C.1` idiomatic plural over a katakana-literal singular (`#9`):** `8377` `キング・オブ・ビースト` → **`King of the Beasts`** (TCG).
  - **`[Epithet][Name]` with no `－` → `Name, Epithet` (`#11`, `DEC-042` #1):** `8474` → **`Northwemko, Beautiful Goddess of Salvation`** (TCG/current spelling over redirect `Norsewemko`).
  - **Step 3 custom over an arbitrary TCG idiom when Yugipedia has nothing (`#12`, `DEC-021`):** `8504` `無抵抗の真相` → **`Truth Behind Non-Resistance`** (`tcg_name` backfilled to `Wolf in Sheep's Clothing`).
  - **Keeps:** `7930` `Bamboo Head Wood Chips` (Yugipedia literal over idiomatic redirect), `8231` `Tsubame Gaeshi` (historical technique name, `DEC-051` #3), `8363` `Core Reinforcement` (TCG; redirects `Re-Training`/`Refining of the Core` not adopted), `8433` `Featherizer` (redirect `Phoedelyzer` unverified etymology).

### DEC-054 — Stage 2 Round 7 Bucket B Settlement Sweep (`#1`–`#15`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `15` Bucket B items from Stage 2 Round 7 (Batches 49–56, unlinked ids `8853`–`10341`). The owner approved the recommended option for every item except `#9`, `#10` and `#13` (option B, keep). Totals: `12` card renames, `3` keeps, `1` external `ocg_text` cascade row (`9977`), `0` collisions. Reusable precedents:
  - **Katakana-faithful Yugipedia spelling over a TCG pun respelling (extends `DEC-053` #1, `#1`):** `8904` `灼熱工の巨匠カエン` → **`Kaen, the Scorching Engineering Master`** (not TCG `Kayenn`; the `DEC-050` `Jowgen`/`Kycoo` TCG-spelling rule applies only where Yugipedia's form needs macrons).
  - **`[Title of Noun][Name]` with no `－` → `§4.4` of-comma, keeping Yugipedia wording (`#2`):** `9012` **`King of Ashes, Ash Gash`**.
  - **One spelling per character name across a family (`DEC-046` #6, `#3`):** `9130` **`Roardrake's Mane`**, matching `8119` `Naturu Roardrake`.
  - **TCG-romanized coined creature names kept (`DEC-051` #4 / `DEC-053` #2, `#4`):** `9327` `マジオシャレオン` → **`Majioshaleon`** (TCG) over Yugipedia `Reallytrendyleon`.
  - **Colliding word swapped, existing anti-doubling kept (`DEC-049` #6, `1C.4`, `#5`):** `9567` `鍵戦士キーマン` → **`Key Man the Clavis Combatant`** (Yugipedia `Warrior` hits `woriaa`; `Clavis` avoids `Key … Key`).
  - **`鬼神` read `きしん` → `Fierce God` (extends `DEC-035`, `#6`):** `9677` **`Fierce God Barrage`**, matching `11635`/`14493`/`14662`; `Oni` stays reserved for the `おに` reading.
  - **Novel `1C.4` pair `ウニ` + `アーチン` → `Echinoid` + `Urchin` (`#7`):** `9682` **`Explosive Echinoid —Bomb Urchin—`**.
  - **Yugipedia/TCG pun translation over a custom romanized interjection (`DEC-021`, `#8`):** `9686` `ギョッ！` → **`Oh F!sh!`**.
  - **Verified redirects where the Yugipedia/TCG word collides (`DEC-025`/`DEC-033`, `#11`, `#12`):** `9781` **`Regretful Complaint`** (`Heartfelt` hits `haato`), `9938` **`Resilience`** (`Counterforce` hits `kauntaa`).
  - **Novel `1C.4` pair `鉄` + `アイアン` → `Steel` + `Iron` (`#14`):** `9976` **`Ironhammer the Steel Giant`** (`9977` text cascaded).
  - **German loanword umlaut restored without a verified redirect (`DEC-045`, `#15`):** `10275` **`Tannhäuser Gate`** (`tcg_name` backfilled to `Tannhauser Gate`).
  - **Keeps (owner chose option B):** `9724` **`Korobokkuri`** and `9725` **`Matsubokkuru`** (`#9`/`#10`; romanized coined names that pun on the Ainu folklore *Korobokkuru*, consistent with the `DEC-028`/`DEC-029` folklore-name keeps; Yugipedia `Acorn Fairy`/`Pinecone Fairy` not adopted); `9945` **`Variable Form`** (`#13`; kept over the katakana-literal `Valuable Form`).

### DEC-055 — Stage 2 Round 8 Bucket B Settlement Sweep (`#1`–`#16`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `16` Bucket B items from Stage 2 Round 8 (Batches 57–64, unlinked ids `10342`–`12091`). The owner approved the recommended option for every item except `#7` and `#14` (option B). Totals: `10` card renames, `6` keeps (`9` cards), `1` external `ocg_text` cascade row (`10710`), `0` collisions. Reusable precedents:
  - **`Xに潜む者` template extended (`DEC-051` #2, `#1`):** `10354` **`One Lurking in the Depths`** (`Abyss` hits `abyss`; `Depths` stays for `深淵`). `20061` `Jungle Dweller` should follow in its batch.
  - **Seed-only dash stripped even when Yugipedia itself carries it, if the JA has only a space (`§4.2`, `#2`):** `10410` **`Terror Fang Wolf Diawolf`**.
  - **`鳥獣` inside a card name takes the locked race term `Bird-Beast` (`DEC-011`, `#4`):** `10530` **`Zero Bird-Beast Sylphine`**.
  - **Japanese misspellings of real English words restored (`1C.2`, `#5`):** `10584` `ビビット騎士` → **`Vivid Knight`** (TCG).
  - **Katakana-faithful coined name over a Yugipedia respelling (`DEC-053` #1, `#6`, `#16`):** `10709` **`Mechquipped Angel Enginel`** (`エンジネル`; `10710` text cascaded); `12090` `天帝アイテール` → **`Aither the Heavenly Emperor`** (Greek *Aither*; series `tei` `Name the X Emperor` order).
  - **New `1C.4` pair `姫` + `プリンセス` inside a portmanteau → `Damsel` (owner ruling, `#7` B):** `10763` **`Ghost Damsel —Pumprincess—`** (parallels `4105` `Ghost Monarch —Pumpking—`).
  - **Locked term inside a kanji pun (`DEC-011`/`DEC-049` #4, `#8`):** `11024` `墓地墓地の恨み` → **`Grudge from the Cemetery`** (Yugipedia `Grave` → locked `Cemetery`).
  - **Ordinary katakana words translated (`DEC-021`, `#9`):** `11180` `ギャクタン` → **`Wiretap`** (TCG). Variant `3643` aligned as **`Wiretap (Tag Force 6)`** (owner-approved follow-up).
  - **Tier 3b ruby-only pun romanized with `DEC-006` Hepburn (owner ruling, `#14` B):** `11556` `大狼雷鳴` [`オオカミナリ`] → **`Ookaminari`** (Yugipedia `Great Wolf Thunderclap` not adopted; compare `DEC-054` `Korobokkuri`).
  - **Keeps:** `10464` **`Kamaitachi`** (folklore pun, romanized), `11166` **`Doble Passe`**, `11211` **`Foucault's Magical Stone`** (Yugipedia primary over redirect), `11372` **`Sentry Canine - Watch Dog`** (`1C.4` anti-doubling; `Guard Dog` is `6697`), `11373` **`Lightning —Sekka—`**, and the `超戦士` family **`Super Combatant …`** (`11965`, `12000`, `12014`, `12015`; one rendering per prefix, matching `11986`/`12797`).

### DEC-056 — Stage 2 Round 9 Bucket B Settlement Sweep (`#1`–`#19`)
- **Date:** 2026-11-29
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `19` Bucket B items from Stage 2 Round 9 (Batches 65–72, unlinked ids `12092`–`13803`). The owner approved the recommended option for every item except `#11` and `#17` (option B). Totals: `13` card renames, `6` keeps, `2` external `ocg_text` cascade rows (`3995`, `12396`), `0` collisions. Reusable precedents:
  - **`帝` Monarch family renders `Emperor` even when unlinked to `tei` (`#1`, `#6`):** Squires take `Name the X Emperor's Squire` (`12093` **`Idea the Heavenly Emperor's Squire`**, katakana-faithful Greek *idea* over Yugipedia/TCG `Edea`, pairing `12092` `Eidos`); `12310` **`Great Tenma Emperor`** (`Monarch` stays reserved for `王`).
  - **Verified redirect over an inaccurate Yugipedia primary (`#3`):** `12149` `刻印の調停者` → **`Arbiter of the Seal`**.
  - **Kana pun romanizations (`#4`, `#5`):** keep `12150` **`Yokoshimauma`**; `12309` `龍大神` (`りゅうおおかみ`, wolf pun) → TCG **`Ryu Okami`** (`DEC-017` short-vowel TCG romanization).
  - **Deliberately altered katakana followed over the real-world name (`§5.8`, `#7`):** `12395` `ヴェーヌ` → **`Vennu, Bright Bird of Divinity`** (`12396` text cascaded).
  - **One rendering per shared Japanese prefix (`DEC-041` #7, `#8`, `#9`):** `機動要塞` → `Mobile Fortress` (`12513` **`Metalhold the Mobile Fortress`**, matching `9520`); `巨神竜` → `Giant Divine Dragon(s)` (`12363` **`Ruins of the Giant Divine Dragons`**, matching `12360`; `3995` token text cascaded).
  - **Esprit family translated (`#10`):** `12759` **`Esprit Bird - Messenger Pigeon`** (`伝鳩` = message-carrying pigeon; Yugipedia `Legendary` rejected as `1C.1`), alongside Bucket A `Shinobi Crow` / `Diviner Crane` / `Princess Peahen` / `Prince Peacock`. Esprit Shade `19170`/`19171` should follow.
  - **Deity names romanized unhyphenated when the ruby is the name (owner ruling, `#11` B):** `12765` `河伯` [`カワノカミ`] → **`Kawanokami`** (verified redirect).
  - **Tier 3b kanji-layer Yugipedia primary over a custom ruby romanization (`#12`):** `12767` **`Glutton the Eater of Millions`**.
  - **Latin-capital words inside quoted names title-cased to match the family (`#13`):** `12824` **`"Resort" Staff - Charming`** (matching `12827` `SPYRAL Resort`).
  - **Ordinary-word creature puns translated (`DEC-049`, `#15`):** `13456` **`Disdainful Bird-of-Paradise`** (Yugipedia).
  - **Swap only the colliding word (`DEC-049` #6, `#16`):** `13632` **`Ruthless Drop Off`** (Yugipedia/TCG `Heartless` hits `haato`).
  - **Keeps:** `12145` **`Illumi'raj`**, `13252` **`Ama-no-Iwato`** (folklore proper noun, `-no-` hyphenation), `13633` **`Mamemaki`** (owner ruling `#17` B: TCG-romanized cultural custom kept, like `Tsubame Gaeshi`), `13665` **`Flying Dragon Boat - Fandora`**, `13783` **`Foreseeing Ledger`** (Yugipedia primary over redirects).

### DEC-057 — Stage 2 Round 10 Bucket B Settlement Sweep (`#1`–`#16`)
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `16` Bucket B items from Stage 2 Round 10 (Batches 73–80, unlinked ids `13804`–`15984`). The owner approved the recommended option for every item except `#1` B, `#4` B, `#15` B and `#12` (owner custom string). Totals: `12` card renames, `4` keeps, `1` external `ocg_text` cascade row (`13999`), `0` collisions. Reusable precedents:
  - **Romanized Japanese kept for `雷`/kaminari puns and katakana Japanese words (owner rulings `#1`, `#15`, extends `DEC-055` #14 `Ookaminari`):** keep `13936` **`Kaminari-sama of the Everlasting Summer`** (folk thunder-god name inside the summer pun) and `15723` **`Daikaminari Giclops`** (katakana `ダイカミナリ`), over Yugipedia's `Thunder God` / `Gigathunder`.
  - **Tier 3b ruby-reading pun on an ordinary Japanese word keeps the ruby romanization (owner ruling `#4`, settles `DEC-055` #14 vs `DEC-056` #12):** keep `14106` `隅烏賊` [`スミイカ`] **`Sumiika`** over Yugipedia's kanji-layer `Corner Squid`. `DEC-056` #12 (kanji-layer Yugipedia primary) still applies where the ruby is not itself the spoken everyday word.
  - **Ateji for an everyday Japanese object → word-spaced Hepburn (owner custom, `#12`):** `15508` `禰須三破鳴比` [`ネズミハナビ`] → **`Nezumi Hanabi`** (not Yugipedia `Mouse Firework`, not the unspaced redirect `Nezumihanabi`).
  - **Katakana-faithful mythological names (`DEC-053` #1, `#2`, `#6`):** `14000` **`Goddess Verdandi's Guidance`** (`13999` text cascaded), `14362` **`Freia's Apple`** (Wagner's `フライア`, verified redirect).
  - **Coined romanizations translated when Yugipedia translates both parts (`DEC-021`, `#3`):** `14048` **`Norito Master in Black Raiment`**.
  - **Verified redirect over a broken-literal primary (`1C.1`, `#5`) or a custom avoider (`#11`):** `14155` **`Dark Factory of Increased Production`**; `15058` **`Smiling Prosperity`** (Yugipedia `Smile` hits `sumairu`).
  - **Family `the` added to a Yugipedia `Name, Epithet` string (`DEC-041` #2, `#8`):** `14484` **`A-vida, the Twin Star God`** (matching `9997`/`12762`).
  - **Onomatopoeia puns translated by a verified redirect without added TCG punctuation (`DEC-054` #8, `#9`):** `14707` **`Bangpoline`**.
  - **Step 3 katakana-English over an arbitrary TCG pun rename (`DEC-053` #12, `#10`):** `14840` **`Tune Knight`** (TCG `Squeaknight` backfilled to `tcg_name`).
  - **Swap only the colliding word (`DEC-056` #16, `#13`):** `15529` **`Coordineral the Crystal Transferer`** (`Gem` hits `jemu`).
  - **Seed dash → of-comma on `[Title of Noun][Name]` (`DEC-054` #2, `#14`):** `15720` **`Heavenly Wings of Wind, Miradora`**.
  - **Closed standard spelling as a collision-avoider (`#16`):** `15769` `Ｅ．Ｍ．Ｒ．` → **`Electromagnetic Railgun`** (`Electro-Magnetic` hits case-sensitive `Magnet`).
  - **Keep:** `14606` **`Kakuriyo-no-Chizakura`** (`#7`; Yugipedia `Afterlife` hits `higan`). `19534` `カクリヨ` rendering is left to its own batch.

### DEC-058 — Stage 2 Round 11 Bucket B Settlement Sweep (`#1`–`#26`)
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all `26` Bucket B items from Stage 2 Round 11 (Batches 81–88, unlinked ids `15986`–`19744`). The owner approved the recommended option for every item except `#8` B, `#18` B and `#21` B. Totals: `19` card renames, `7` keeps, `0` external `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Verified redirect over an empty Yugipedia translation (baseline = TCG page title) when it is katakana-faithful (`DEC-053` #1, `#1`, `#2`):** `16009` **`Benghalances of the Samsaric Cycle`**, `16231` **`Exoskeletal Dragon Gaiarm`**.
  - **Deity names spelled out in the ruby → unhyphenated romanization (`DEC-056` #11, `#7`, `#10`):** `16936` **`Yatonokami`**, `17267` **`Yakusaikazuchinokami`** (supersedes the older `-no-` hyphenation for deity names; place/ritual names such as `Ama-no-Iwato` are unaffected).
  - **Romanized pun names with a real `－` keep the dash and take `DEC-006` long vowels (owner `#8` B):** `17158` `席取－六双丸` → **`Sekitori - Musoumaru`** over the descriptive Yugipedia = TCG `Musical Sumo Dice Games` (TCG backfilled to `tcg_name`).
  - **TCG romanization adopted for a Shinto-treasure name (owner `#18` B, `DEC-017`):** `18851` **`Tokusano Shinkyojin`** (TCG; `tcg_name` now null). Compare the `13252` `Ama-no-Iwato` keep.
  - **Ruby romanization of a kanji/ruby `かみがみ` pun (owner `#21` B):** `19169` `折々の紙神` → **`Oriori no Kamigami`** (verified redirect, word-spaced) over the kanji-layer Yugipedia primary; narrows `DEC-056` #12 when the ruby is a spoken Japanese phrase.
  - **`[Epithet] [Name]` with no `－` → `Name, Epithet` even when Yugipedia carries a dash (`DEC-053` #11 / `DEC-055` #2, `#12`, `#13`):** `17737` **`Johan and Ruby, Unleasher of the Legend`**, `17806` **`Death Caster, Correspondent from the Demon World`**.
  - **Tier 3b spoken-ruby default (`DEC-001`, `#14`):** `17799` **`Samsara Calico Cat`**.
  - **Ordinary-word puns translated by Yugipedia (`DEC-021`, `#15`, `#24`):** `18491` **`Yurara, the Giddy and Curious Fox-o'-Wisps`**, `19527` **`White-Eye Pressure`**; `#17` `18815` **`Magic Star Ulka`**.
  - **`王` + `キング` anti-doubling (`1C.4`, `#16`):** `18795` **`Dragon Monarch King Rex`** (matching `18794` `Double-Headed Dragon King Rex`).
  - **`炎` + `フレイム` anti-doubling via verified redirect (`#19`):** `19076` **`Flametongue the Blazing Magical Blade`**; sibling `21819` `炎魔刃レーヴァテイン` follows `Blazing` in its batch.
  - **TCG-romanized coined creature names (`DEC-054` #4, `#20`):** `19079` **`Zuttomozaurus`**.
  - **Altered katakana followed with `DEC-006` long vowels (`DEC-056` §5.8, `#22`):** `19164` **`Snack-Nibbling Ooyatsuhime & Tsumamuhime`**.
  - **Series lock beats an anti-doubling custom (`DEC-015` Priority 1, `#26`):** `19726` **`Illusory Flame Swordsman —Mirage Swordsman—`** (`Phantom` hits `fantomu`; `DEC-026` `Illusory`); `21430` follows in its batch.
  - **Keep:** `16184` `Ms. Amabie` (`#3`), `16383` `Seer of the Time Flower - Fleur de Sage` (`#4`, `1C.4`), `16834` `Kareiha Leaplaice` (`#5`), `16847` `Irohamomiji` (`#6`), `17259` `Kahyoreigetsu` (`#9`), `19488` `Mokomokko` (`#23`, katakana-faithful over TCG `Mokomoko`), `19534` `Detachment from the Netherworld` (`#25`, parallel with `16275`/`17480`).

### DEC-059 — Stage 2 Round 12 Bucket B Settlement Sweep (`#1`–`#17`) & Romanized-Katakana Support Rule
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved `16` of the `17` Bucket B items from Stage 2 Round 12 (Batches 89–96, unlinked ids `19746`–`900036`). The owner approved the recommended option for every item except `#7` B, `#9` (owner custom) and `#11` B. `#2` (`20210` `Gogatsubyo`) is held and re-queued under the new rule below. Totals: `16` card renames, `3` external `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Romanized katakana needs source support (owner rule, `#3`):** a name that keeps an ordinary katakana word as romanized Japanese is kept only when the TCG name, the Yugipedia primary or a Yugipedia redirect also keeps it romanized; otherwise it is translated. Earlier keeps that fail this test are re-queued for owner choice (`Korobokkuri`, `Ookaminari`, `Yokoshimauma`, `Sumiika`, `Kaminari-sama`, `Kakuriyo-no-Chizakura`, `Kareiha`, `Tsubame Gaeshi`, the Three Sacred Treasures). Narrows `DEC-054` #9/#10, `DEC-055` #14, `DEC-056`, `DEC-057` #1/#4/#7 and `DEC-058` #5. Series locks (`kaeru`) still win (Priority 1).
  - **Ordinary katakana words translated (`#3`):** `20426` **`Electromagnetic Shrimp`** (Yugipedia).
  - **TCG romanization of a festival game adopted (owner `#7` B, compare `DEC-056` #17 `Mamemaki`):** `21241` **`Shateki`**.
  - **Verified redirect romanizing a homophone pun (owner `#11` B):** `22182` **`Shichigosan Shugo`**.
  - **`超電導` prefix → `Superconductive`, with `Name the X` family order (owner `#9`, `#10`; matching `12581` `Imperion Magnum the Superconductive Battle Machine`):** `21751` **`Linear Magnum ± the Superconductive Combatant`**, `22137` **`Plasma Magnum the Superconductive Battle Knight`**.
  - **Series string inserted into the family template (`DEC-015`, `#4`):** `20604` **`Prayers with Eyes of Blue`**.
  - **New `1C.4` pairs:** `女王` + `クイーン` → `Regina` (`#1`, `20203` **`Cosmo Queen the Regina of Prayers`**); `胞` + `スポーア` → TCG `Seed` (`#6`, `21144` **`Spore the Fairy Seed`**).
  - **Faithful TCG over an empty Yugipedia translation (`DEC-021`, `#5`):** `20700` **`Dragon of Illumination, Sanctuary's Shield`**.
  - **Swap only the colliding word (`#8`):** `21746` **`Monarch of the Heat Shimmer Palace`** (`Haze` hits `heizu`).
  - **Tier 3b spoken-ruby default (`DEC-001`, `#12`):** `22332` **`Suspicious Rain`**.
  - **Verified redirect over a custom avoider or broken-literal primary (`#13`, `#14`):** `22532` **`Transient Masquerader of Illusion`**, `22534` **`Diabrocken of the Ghost Light`**.
  - **Norse diacritic restored (`#15`):** `22710` **`Rainbow Bridge Bifröst`**.
  - **Non-`of` comma dropped (`§4.4`, `#16`):** `22999` **`Citadel in the Sky Coulomb`**.
  - **Ordinary-word pun translated (`#17`):** `23834` **`Secret Crane Princess Who Returns a Favor`**.

### DEC-060 — Romanized-Name Audit Rulings (`DEC-059` rule; queue `#6`, `#15`, `#17`, `#20`–`#27`)
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Owner rulings on the first audit items under the `DEC-059` romanized-name rule (TCG / Yugipedia primary / Yugipedia redirect support). Totals: `13` card renames, `1` external `ocg_text` cascade row (`11155`), `0` collisions. The other audit items (`#1`–`#5`, `#7`–`#14`, `#16`, `#18`, `#19`) stay queued.
  - **Renames:** `7681` **`Magatama of Yasaka`** (`#6` B; the Three Sacred Treasures template, keeping both romanized words). The `死神` family takes each card's own Yugipedia primary (`#17` C): `4090` **`Card-Hunting Grim Reaper`**, `4159` **`Dokuroizo the Grim Reaper`**, `7641` **`Tour of the Grim Reaper`**, `17252` **`Return of the Reaper`**, `5150` **`Death God Boomerang`**, `8681` **`Call of the Death God`**, `11157` **`Great Scythe of the Death God - Deathscythe`** (supersedes the `Shinigami` keep in `DEC-018`/Round 6). The `六武` family (owner custom, `#21`): `Rokubu` → **`Six War`**, matching the `六武式` → `Six Warstyle` siblings (`Warrior` hits `woriaa`): `8054` **`Documents of the Six War`**, `8602` **`Gate of the Six War`**, `9342` **`Temple of the Six War`**, `9544` **`Six War School Dual Wield`**, `13314` **`Stealthy Six War`**.
  - **Further grounds for keeping a romanization (exceptions to the `DEC-059` support test):**
    - **The official Korean name keeps it:** `16834` `Kareiha Leaplaice` (`#15`), `10464` `Kamaitachi` (`#22`), `16936` `Yatonokami` (`#24`).
    - **Series-wide romanized family:** the Yokai Girls stay romanized (`12312` `Fuyu Sakura`, `#23`; with `Haru Urara` and `Yashiki Warashi`).
    - **Reference to a real game character:** `5902` `Ryukotsuki` is kept, and the TCG's `Ryu Kokki` is treated as a romanization error rather than a DEC-017 spelling to follow (`#20`).
    - **Consistency with established cards:** `7804` `Red Oni` (with the other `Oni` cards, `#25`) and `22708` `Yomi Heavenly Circle` (with `5521` `Ship to Yomi`, `#26`).
  - **A null `tcg_name` counts as TCG support:** `17259` `Kahyoreigetsu` is the official TCG name itself (`tcg_name` null under `DEC-016`), so it already passes (`#27`, queued in error).

### DEC-061 — Romanized-Name Audit Completion (`DEC-059` rule; queue `#1`–`#5`, `#7`–`#14`, `#16`, `#18`, `#19`)
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** The owner approved the recommended option on all remaining audit items. Totals: `17` card renames, `0` external `ocg_text` cascade rows, `0` collisions. These supersede the earlier romanization keeps in `DEC-048`, `DEC-052`, `DEC-053`, `DEC-054` #9/#10, `DEC-055` #14, `DEC-056`, and `DEC-057` #1/#4/#7.
  - **Translated (Yugipedia unless noted):** `20210` **`Depresspard`** (TCG; the Round 12 `#2` hold), `4583` **`Crow Tengu`**, `5374` **`Inaba White Rabbit`**, `7680` **`Sword of Kusanagi`**, `7682` **`Mirror of Yata`** (with `7681` `Magatama of Yasaka`, `DEC-060`), `8231` **`Swallow Flip`**, `9724` **`Acorn Fairy`**, `9725` **`Pinecone Fairy`**, `11556` **`Great Wolf Thunderclap`**, `12150` **`Evil Horizontally-Striped Zebra`**, `13936` **`Thunder God of Everlasting Summer`**, `14106` **`Corner Squid`**.
  - **Swap only the colliding word (`Afterlife` hits `higan`):** `14606` **`Blood Blossoms from the Netherworld`** (custom), matching `19534` `Detachment from the Netherworld`.
  - **`物の怪`/`もののけ` → `Wretched Ghost` on both cards:** `4569` **`Wretched Ghost of the Attic`** (TCG; `tcg_name` now null), `7357` **`Haunted Shrine of Wretched Ghosts`**.
  - **`打ち出の小槌` → verified redirect `Mallet of Luck`:** `6541` **`Mallet of Luck`**, `3578` **`Speed Spell - Mallet of Luck`**.
  - **Keep (`#16`):** `17267` `Yakusaikazuchinokami`; the TCG's partly romanized `Yakusa` counts as support for a deity name.

### DEC-062 — Stage 3b Round 1 Bucket B Settlement Sweep (`#1`–`#10`) & Coined-Compound Series Case
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`), `DEC-015`
- **Ruling:** Resolved all ten Bucket B items from Stage 3b Round 1 (Rush Batches 1–8). The owner approved the recommended option for every item except `#1` (owner custom), `#4` (owner custom) and `#5` C. Totals: `7` Rush card renames, `6` Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Coined-compound series match is case-insensitive (`DEC-015` amendment, `#5` C):** when a series name is fused into a coined lowercase portmanteau, the series counts as incorporated regardless of case. `Dwellchair X` and `Darkness Ri-chair-al` satisfy series `chea` `Chair`; `Multistrike`/`Nullstrike`/`Hyperstrike Dragon` satisfy `Strike Dragon`; `Infimythic Sword` satisfies `Mythic Sword`. All `7` `chea` cards keep their Yugipedia names.
  - **Printed-glyph series kept inside a ruby expansion (owner custom, `#1`):** `24126` `Ｅαバーン・ドレイク` (`アーリーアクセス…`) → **`Early αccess Burn Drake`**, keeping the printed `α` of series `α Burn` inside the ruby reading `Early Access`.
  - **Romanized pun pair kept together (owner, `#4`):** `23094` keeps **`Akutsuki Brassdes`** (verified redirect `Brassdes the Akutsuki` supports it, `DEC-059`), and its sibling `23230` returns to **`Akunori Brassdes`** (reverting the Round 1 Bucket A `Evil-Riding Brassdes`) so the `アクX` pun pair stays romanized.
  - **Series string inserted into Rush puns (`DEC-015`, `#2`, `#3`):** `15455` **`Revival of the Bubble Era —Mirror Ball—`**, `16360` **`All for Naught —Collapse of the Bubble Era—`** (series `baburu` `Bubble Era`; `for` lowercase per §4.6).
  - **Yugipedia translation over TCG romanization (`#6`, `#7`):** `23914` **`Japanese-Style Crimson Lady Riletta`**, `23915` **`Japanese-Style Blue Lady Linker`** (not `Wako Gozen` / `Waso Gozen`).
  - **Family lock beats a lone Yugipedia order (`#8`, `#9`, `#10`):** keep `19767` `Skull Daemon of the Final Battle` (with `21274`); keep the `手Xドラコ` `X Draco` order on `19560`, `22409`–`22411`, `22415` (their Yugipedia baseline is only the TCG page title); `16186` → **`Mythic Sword Fairy Pickelon`** (custom, matching the `幻刃` family order).

### DEC-063 — Stage 3b Round 2 Bucket B Settlement Sweep (`#1`–`#12`) & Rush Master-Archetype Flexibility
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all twelve Bucket B items from Stage 3b Round 2 (Rush Batches 9–16). The owner approved the recommended option for every item except `#2`/`#3` (B, with owner spelling), `#4` (owner custom) and `#8` (owner custom). Totals: `17` Rush card renames, `11` Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Rush cards need not carry a Master archetype string when a series pun fuses it (owner, `#2`, `#3`):** `カオス・ソルジャージ` (archetype `カオス・ソルジャー` + series `ジャージ`) → **`Chaos Soljersey`** (`18238`) and **`Chaos Soljersey —Envoy of the Drying—`** (`18249`), following Yugipedia and the `Soljersey` family, although the name drops the contiguous Master `Chaos Soldier`. The Rush checker's archetype-drop rule is advisory for Rush puns like this one; `audit_archetypes.py` covers Master only.
  - **Ritual-pun blend (owner custom, `#4`):** `18278` `カオスのジャージ式` → **`Chaos Rijersey`** (`儀式` + `ジャージ`; avoids `ritua`, keeps the series as a case-insensitive coined compound per `DEC-062`).
  - **Korean romanization supports a romanized Japanese name (owner, `#8`, `DEC-059` amendment):** `17910` `へのかっぱ` → **`Heno Kappa`**, since the official Korean card name keeps the romanized Japanese.
  - **Series string inserted into a romanized pun (`DEC-015`, `#1`):** `16989` **`Kataomoi Dolphin`** (series `iruka` `Dolphin`).
  - **Seed dash stripped when the Japanese has only a space (`DEC-055` #2, `#5`):** `16183` **`Beast Machine World Secret Art Fist of the Beast`**.
  - **Loanword spelled as its real word, matching Master (`1C.2`, `#6`):** `エトランゼ` → **`Étranger`** / closed blend **`Étrangeyes`** on `16335`, `17313`, `17525`, `19779`, `21656`, `21684` (matching `12746` `Cipher Étranger`), in the family's `Name the Shadow Flowerfang X` order; `19790` → **`Clematis the Shadow Flowerfang Armor`** (family lock, `#7`).
  - **Kanji fidelity over Yugipedia (`#9`):** `21304` **`Evasive Chaos Ninpou - Indigo Hidden Insect`** (`隠` = hidden).
  - **One rendering per shared prefix (`DEC-041` #7, `#10`, `#11`):** `超魔` → `Super Magical`: `17008` **`Super Magical Base Magnum Overbase`**, `20142` **`Super Magical Machine Man Burning Overlord`**.
  - **Real-word title over an altered TCG spelling (`1C.2`, `#12`):** `20044` **`Jundi of the Monumenthes`** (Arabic *jundi*, like sibling `Qadi`); old `Gunde of the Monumenthes` kept in `tcg_name`.

### DEC-064 — Stage 3b Round 3 Bucket B Settlement Sweep (`#1`–`#18`) & Unsupported Master Strings in Rush Names
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all eighteen Bucket B items from Stage 3b Round 3 (Rush Batches 17–24). The owner approved the recommended option for every item except `#9` (B, keep current). Totals: `24` Rush card renames, `21` external Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **A Master archetype string the Japanese does not contain is replaced, even when the current name or Yugipedia uses it (`#1`–`#4`, `#10`, `#14`, `#15`, `#17`):** `陰陽士` → **`Yin-Yang Combatant`** (`16159` `Sakakaze`, `17222` `Karatake`, `17515` `Shitotsu`, `17885` `Miginagi`, in Yugipedia's `Name the Yin-Yang X` order; `Warrior` needs `ウォリアー`); `聖` without `セイクリッド` → **`Holy`** (`21114` **`Pliage the Holy Shooting Star`**, `21301` **`Pliage the Stylish Holy Shooting Star`**, `18285` **`Holy Arms - Strabishop`**); `交換` → **`Swap`** (`16702` **`Deadly Business Card Swap`**, matching Master `11661` `Present Swap`; `Exchange` contains `change`); `幻影` (げんえい) → **`Illusion`** (`18623` **`Dulkmua, the Illusion of Skysavior`**). Apply the same swaps to remaining Rush cards with the pattern (`Sacred`: `17551`, `19669`, `21287`, `22040`, `23267`, `23743`–`23745`, `23770`, `23778`; `Warrior`: `16982`, `19780`) in their batches.
  - **Coined katakana containing a Master archetype's sound keeps its Yugipedia/TCG spelling (owner, `#9`):** `19950` `プライム・ファントマイト` keeps **`Praime Phantomite`** although `ファントマイト` is not `ファントム`; the Rush checker's unsupported-string rule is advisory for such coinages.
  - **Master archetype string restored inside a Rush pun (`#6`, extends `15684` `Elekic Ampoule`):** `15412` `エレキッス` → **`Elekiss`** (`エレキ` → locked `Elek`).
  - **Series string inserted (`DEC-015`, `#5`):** `20363` `夢中の誘い` → **`Delirium Invitation`** (`Delirium X` family).
  - **Family order over a lone Yugipedia order (`DEC-062`, `#7`, `#10`, `#16`):** `15676` **`Folder Blitz of the Infinite Dream Strings`**; `23445` **`Pliage the Star Sanctuary`**; Skysavior base monsters in redirect order `Name the Skysavior Angel/Knight` (`18602` **`Soleil`**, `18603` **`Lua`**, `18604` **`Langa`**, `18605` **`Sael`**, `18606` **`Ciela`**, `18607` **`Dankus`**; TCG spellings where the redirects respell), matching `23071`/`23072`/`23073`.
  - **Unsupported romanization translated (`DEC-059`, `#8`):** `19694` `オトモダチ！` → **`Friends!`** (Yugipedia).
  - **Katakana-faithful redirect over a mis-heard Yugipedia primary (`#11`):** `16695` **`Road Magic - Raisealter`** (`レイズオルター`).
  - **Article-less Yugipedia clause (`#12`):** `24134` **`Millennium Primitive Man Pushing Through`**.
  - **Clipped katakana kept (`§5`, `#13`):** `15924` **`Thunderbeat Bassdru`**.
  - **Unneeded disambiguator dropped (`#18`):** `23086` **`Speed Turn`** (no collision; `tcg_name` stays null since the official name is `Speed Turn`).

### DEC-065 — Series `reon` Locked as Suffix `-leon` (Round 3 Stop-and-Ask)
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/series.jsonl` (`reon`)
- **Ruling:** Owner renamed series `reon` (`レオン`) from `Chameleon` to the suffix-style lock **`-leon`** (old `Chameleon` kept in `tcg_name` per `DEC-016`), following the `-cler` (`kuraa`) / `-Eyes Dragon` (`aizu_doragon`) precedent. Its members keep Yugipedia's `-leon` coinages (`17293` `Sickleon`, `17294` `Clawmeleon`, `17295` `Hot Infernleon`, `17296` `Metal Megaleon`, `17297` `Predator Gunleon`, `17298` `Ecdysis Caliguleon`, `17346` `Unknown Flyleon`, `18650` `Princessleon`), which now satisfy `DEC-015`. A suffix-style series lock is matched without its leading dash and case-insensitively (`DEC-062`). No card renames or `ocg_text` cascades were needed.

### DEC-066 — Stage 3b Round 4 Bucket B Settlement Sweep (`#1`–`#30`) & Name-Initial `The` Comma
- **Date:** 2026-11-30
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all thirty Bucket B items from Stage 3b Round 4 (Rush Batches 25–32). The owner approved every recommended option; `#10` received an owner comma. Totals: `27` Rush card renames, `9` Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Comma after a name that begins with `The` (owner, `#10`):** when a `Name the Epithet` name itself starts with `The` (from `ザ`/`ジ`), separate it with a comma so the name stays legible: `23055` `絶望狂魔神ジ・エンド` → **`The End, the Divine Mad Demon of Despair`** (`神` → `Divine` keeps the series `Mad Demon of Despair` contiguous, `DEC-015`).
  - **Coincidental lowercase Master strings inside English words are replaced (extends `DEC-064` `Swap`, `#11`, `#15`, `#16`):** `23066` **`Meeting with Despair`**, `15176` **`Dragon Encount`** (matching Master `23887` `Reindsurm Encount`), `15177` **`Retaliatory Dragon Strike`** (`counter`).
  - **Bare `幻` without `ファントム` is not `Phantom` (`DEC-064`, `#17`, `#20`, `#24`, `#25`):** `16166` **`Roar of the First Fantasy`**, `16340` **`Night Vision the Illusory Pigeon Knight`**, `15460` **`Ghost's Binding`** (`死霊` → `Ghost`, `DEC-050`); `サメ` is not `Shark` → `15198` **`Battle Fish Samegalon`** (TCG romanization). `幻竜` keeps the locked race term `Phantom Dragon` (`22093`).
  - **Non-`kaosu` `混沌` in a comma-family title → `Turmoil` (`#29`):** `17000` **`Raidacross Ash, Hero of Turmoil`** (siblings `Raidacross, Hero of the Dawn/Dusk`; Master `15477` `Valkyria of Turmoil`). `DEC-028` `Chaotic` stays for adjectival `Name the Title` cases.
  - **Heart puns may drop Master `heart` (`DEC-063`, `#22`, `#26`, `#27`):** keep `15823` `Counter Pigeons`, `16339` `Blasting Pigeon`, `16364` `Pigeon Clown Clock`.
  - **`帝` family (`DEC-056`, `#1`–`#4`):** `18947` **`Wilhel the Genius Wisdom Emperor`**; real-word **`Lindorm`** (`22093` **`Lindorm the Phantom Dragon Emperor`**, `22094` **`Lindorm the Dragon Emperor`**); `22465` **`By Order of the High Emperor`**.
  - **Real-word / katakana-faithful redirects (`1C.2`):** `17862` **`Alien Count of the White Dwarf, St. Germain`**, `18590` **`Voidvelg Kataphraktos`**, `15162` **`Dark Liberation`**, `15152` **`Answerer the Magical Swordsman`**, `15151` **`Windcaster Torna`**, `21847` **`Tamatamagachance`** (family closed form).
  - **Anti-doubling / unsupported romanization:** `15202` **`Thunder the Lightning`** (`DEC-059`), `16672` **`Thunderbold the Lightningfire Deity`** (sibling `19544` to follow), `15432` **`Piercing Impact Dragon Bunker Strike`**; family wording over `1C.4` on `15449` **`Post-Apocalyptic Beast Machine World Beast Gear World`**.
  - **Other:** `16141` **`Tama the Death Reverser`** (`DEC-059`, Yugipedia), `16682` **`Plate Cut Kushiro the Shichirin Samurai`**, `22222` **`Royal Princess of the Baahnderworld, Meeeg-chan`** (`§4.4`), `16721` **`Beast Fooler`** (`DEC-053` #12).

### DEC-067 — Stage 3b Round 5 Bucket B Settlement Sweep (`#1`–`#16`)
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all sixteen Bucket B items from Stage 3b Round 5 (Rush Batches 33–40, unlinked ids `17006`–`22872`). The owner approved every recommended option. Totals: `17` Rush card renames, `4` Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Kanji + katakana `Turtle` anti-doubling (`1C.4`, `#1`, `#2`):** `亀` fused with `タートル` → **`Tortoise`** for the kanji: `17281` **`Boosturtle the Accelerated Tortoise`**, `17299` **`Spyturtle the Observational Tortoise`** (Yugipedia `Name the Epithet` order, seed dash dropped).
  - **Unsupported Master strings replaced (`DEC-064`, `#10`, `#14`, `#15`):** `穴` → **`Pit`** (`18708` **`Goblin Pitdigging Captain`**, avoids `Hole`); bare `融` (no `融合`) → **`Fusing`** (`20662` **`Mythic Destructor Fusing Portal Scrap Gate`**, matching Master `13831` `Kaiki the Sky Fusing Star`; seed dash dropped); `邪心` → `22439` **`Fadronir the Wicked`** (Yugipedia = TCG; drops `heart`).
  - **One spelling per character (`DEC-054` #3, `#12`, `#15`):** `ファドロニール` → **`Fadronir`** (`20334` **`Fadronir the Pure`**, verified redirect; `22439` above).
  - **Unsupported romanization translated (`DEC-059`, `#3`–`#5`):** `17283` **`Footballcoilfish`** (Yugipedia), `17301` **`Zap Zap Octospark`** (TCG = Yugipedia page; `tcg_name` null), `17510` **`Nibblesqueak`** (Yugipedia).
  - **Verified redirect when Yugipedia has no translation of its own (`DEC-058` #1, `#6`–`#9`, `#13`):** `17533` **`Shuhari Sword`** (`守破離`, romanized concept), `17903` **`Mysterious Sea`**, `17953` **`Dragon Surpassing the Heavenly Heights`**, `17970` **`Dimension Others`** (English *others*), `20305` **`Releaslayer`** (locked `Release` + `スレイヤー`).
  - **Katakana-faithful spelling (`#11`):** `18942` **`Gearpard the Magically Armored Beast`** (`パルド`, verified redirect spelling `Magiarms Beast Gearpard`).
  - **DB-settled renderings over Yugipedia primaries (`#16`):** `暗黒の邪竜` / `暗黒の邪竜騎士` → **`Wicked Dragon of Darkness`** (`21514`) / **`Wicked Dragon Knight of Darkness`** (`21679`), verified redirects matching `15167` `Dragon Knight of Darkness` and `邪竜` → `Wicked Dragon`.

### DEC-068 — Stage 3b Round 6 Bucket B Settlement Sweep (`#1`–`#5`)
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Resolved all five Bucket B items from Stage 3b Round 6 (Rush Batch 41, unlinked ids `22873`–`24157`, final Stage 3b batch). The owner approved every recommended option. Totals: `11` Rush card renames, `6` Rush `ocg_text` cascade rows, `0` collisions. Reusable precedents:
  - **Rush `X霊術師` carries the Master `X霊術` locked string (`#1`, `#2`):** `地/水/火/風霊術師` → **`Spirit Earth/Water/Fire/Wind Art Master`** in Yugipedia `Name the Epithet` order (`師` → `Master`, as Master `6343` `Elemental Master`): `23042` **`Aus the Spirit Earth Art Master`**, `23043` **`Eria the Spirit Water Art Master`**, `23044` **`Hiita the Spirit Fire Art Master`**, `23045` **`Wynn the Spirit Wind Art Master`**, familiars `23046`–`23049` **`Familiar of the Spirit X Art Master`**. Yugipedia/TCG `Spiritualist` / `Spiritual` embed `ritua` and stay unusable; bare `霊術` stays `Spirit Art(s)` (`23050`–`23052`).
  - **Coincidental `ritua` replaced (`DEC-066`, `#3`):** `23053` `霊体化の鍛錬` → **`Spirit Form Training`**.
  - **Real-word `Chaoskampf` replaced (`DEC-064`, `#4`):** `23530` `創争獣レヴィアトリトン` → **`Creation Strife Beast Leviatriton`** (`創争` literal; `Chaos` needs `カオス`).
  - **`拳` + `フィスト` anti-doubling (`1C.4`, `#5`):** `23723` `救惺の轟拳 フィスト` → **`Fist the Wise Salvation Roaring Blow`** (family `救惺` → `Wise Salvation`, sibling `23722`).
  - **DEC-064 `Sacred` leftovers fixed (owner, after the sweep):** series `arutene` cards whose `聖` has no `セイクリッド` → **`Holy`** (`23743` **`Holy Spear of Arthenée`**, `23744` **`Holy Shield of Arthenée`**, `23745` **`Arthenée the Defender of Holy Silence`**, `23770` **`Holy War of Arthenée`**, `23778` **`Disciple of Holy Silence`**). No Rush name now carries `Sacred` without `セイクリッド`.

### DEC-069 — `洗脳` Anti-Doubling (`Mindwash`) & Tag Force / Speed Spell Variant Cleanup
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Owner-made standalone fixes after Stage 3 (`batch/mindwash-decisions-index`). Totals: `2` card renames, `1` `tcg_name` backfill, `8` `ocg_text` rows, `0` collisions.
  - **`洗脳` + `ブレインコントロール` anti-doubling (`1C.4`):** `4803` `洗脳－ブレインコントロール` → **`Mindwash - Brain Control`** and Speed Spell variant `3531` → **`Speed Spell - Mindwash - Brain Control`** (over Yugipedia `Brainwashing - Brain Control`, which repeats `Brain`; `overriden_check = 1`; `tcg_name` `Brain Control` / `Speed Spell - Brain Control` unchanged). Cascaded into `21170` `Brain Controller` text.
  - **Variants keep their base card's dash (`DEC-048`):** `3628` stays **`Better Fortune - Miracle Stone (Tag Force Special)`**, matching base `14557` and Yugipedia, although `開運ミラクルストーン` has no `－` (a proposed strip on the variant alone was reverted).
  - **`tcg_name` backfill (`DEC-016`):** `3731` `The Material Road` (verified Yugipedia redirect) gets `tcg_name` **`The Material Lord`** (Yugipedia page / official name).
  - **Variant `ocg_text` term & name alignment (`DEC-011`):** legacy `remove(d)` → **`exclude(d)`** on `3424`, `3574`, `3586`, `3762`; `3705` `Jester's Panic` `of the same Race` → **`of the same type`** (card type, not monster Race); `3747` `Time Stream (Tag Force Special)` quotes the family names **`Cenozoic` / `Mesozoic` / `Paleozoic Petrifaction Cavalier`** (matching `7253`, `15366`, `15367`); `3417` self-reference `Instantaneous Fusion` (a different card, `11161` `瞬間融合`) → **`Instant Fusion`**.

### DEC-070 — Review Queue Sweep: `幻神獣族` → `Mythic God Beast`, Numbers Dash Family Keep, Miracle Stone Strip, DoomZ Link, Thunderbold
- **Date:** 2026-12-01
- **Status:** Active (amends `DEC-011` term `divine_beast` and `DEC-069` Miracle Stone keep)
- **Scope:** `dump/terms.jsonl`, `dump/cards.jsonl`, `dump/rush_cards.jsonl`, `dump/card_archetypes.jsonl`, `apply_text_mod.py`
- **Ruling:** Owner answers to `REVIEW_QUEUE.md` #1–#5 (`batch/review-queue-sweep-1`). Totals: `5` card renames, `1` term rename, `1` archetype link, `7` `ocg_text` rows, `0` collisions.
  - **#5 Race term (owner choice, over the queued keep):** `terms.jsonl` `divine_beast` (`幻神獣族`) `Phantom God Beast` → **`Mythic God Beast`**, aligning `幻` with the Mythic quartet (`幻魔` `Mythic Demon`, `幻獣` `Mythic Beast`, `三幻神` `Three Mythic Gods`, `DEC-019`). This also clears the `fantomu` (`Phantom`) collision with no auditor exception. Cascaded `Mythic God Beast-Race` into `6451`, `15330`, `15335`, `15838`, `15839`, `17741`; `apply_text_mod.py` maps `Divine-Beast` → `Mythic God Beast`. `15839` `絶対なる幻神獣` `Absolute Mirage God Beast` → **`Absolute Mythic God Beast`** (`overriden_check = 1`; Yugipedia `Absolute Phantom God Beast`). `幻竜族` stays `Phantom Dragon` (unchanged).
  - **#1 Numbers family dash (A):** `11072` / `10935` keep ` - ` between title and name; the Numbers family keeps its Yugipedia-majority ` - ` (`28` of `34`) even where JA has no `－` (family lock beats the seed-dash strip).
  - **#2 Miracle Stone (A, amends `DEC-069`):** `開運ミラクルストーン` has no `－`, so `14557` → **`Better Fortune Miracle Stone`** and variant `3628` → **`Better Fortune Miracle Stone (Tag Force Special)`** (`overriden_check = 1`; self-reference cascaded in `14557`).
  - **#3 DoomZ (A):** `21777` `獄神機Ｄｏｏｍ－Ｚ` (`ごくしんきドゥームズ`) linked to `duumuzu` (`is_rule_override = 0`) and renamed `Imprisoned God Machine Doom-Z` → **`Imprisoned God Machine DoomZ`** (locked archetype string; self-reference cascaded).
  - **#4 Thunderbold (A):** Rush `19544` `雷鳴のサンダーボールド` → **`Thunderbold of Resonant Lightning`** (`1C.4` `雷` + `サンダー` → Lightning + Thunder, `DEC-040`/`066`; sibling `16672`).

### DEC-071 — `ocg_text` Pass 1: Self-References, Printed-Quote Names, Token & Family Quotes
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/cards.jsonl` (`ocg_text`)
- **Ruling:** Standalone `batch/ocg-text-pass-1` over the `STATUS.md` `ocg_text` backlog. Totals: `3` `ocg_text` rows, `0` renames.
  - **Speed Spell vs. Tag Force self-references:** `Speed Spell - ` is part of the printed name, so Speed Spell cards quote their full name (`3417` → **`"Speed Spell - Instant Fusion"`**, matching `3455`). ` (Tag Force Special)` is a DB disambiguator, so those variants keep quoting the base name (`3479`, `3600`, `3721`, `3739`, `3774`).
  - **Printed-quote names keep doubled quotes:** all `67` `""…""` rows are correct: `61` wrap names with embedded quotes (skill §2), and the `6` fully-quoted names (`15287`–`15289`, `18843`, `19196`, `21385`) follow the official TCG printing (`""Infernoble Arms - Durendal""`). No change.
  - **Family / token quotes follow OCG names:** `5174` `"Dizzy"` (TCG) → **`"Drunken"`** (`酔いどれ`, `5171`/`5172`); `20204` `"Paralyzing Token"` (TCG) → **`"Tingling Token"`** (official OCG text 「シビレルトークン」, matching `Tingling Mushroom`).
  - **Rush race `魔導騎士族` (owner choice):** keeps **`Magical Knight`** (TCG race name; `8` Rush texts incl. `20342`), distinct from Master `魔導騎士` card names (`Spellcraft Knight`, `4395`).
  - **Already correct:** `19521` quotes the current names `Saffira, Princess Deity of Dragons` (`11259`) and `Sauravis, the Ancient Holy Crowned One` (`12627`).

### DEC-072 — Data Fixes 1: Official Ruby for `ja_kana`, Unsourceable JA Left Null, Metadata Series
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/rush_cards.jsonl` (`ja_kana`), `dump/series.jsonl` (no change)
- **Ruling:** Standalone `batch/data-fixes-1` over the `STATUS.md` data-fix backlog. Totals: `2` `ja_kana` rows.
  - **Source:** card `id` equals the Konami `cid`, so the official card database (`db.yugioh-card.com`, `yugiohdb` / `rushdb`, `ope=2&cid=<id>`) is the source for `ja_base`/`ja_kana`. Rush `16994` `せばんご９９` → **`せばんごう９９`**, `17013` `けっけつ` → **`ねっけつ`** (official ruby).
  - **No official JA → stay null:** the `13` null-JA rows are tokens/game-only cards absent from the Konami database (`3751`, `3970`, `5936`, `13298`, `13797`–`13799`, `13968`) or TCG-first cards with no OCG release yet (`23297`–`23300`, `23303`, `23419`). Pure-katakana tokens with null `ja_base` already satisfy the invariant. Never invent JA (AGENTS provenance rule).
  - **Metadata series keep null JA:** `duel_winner`, `cosmic_synchro_monster`, `gun_dragon`, `baboon_of_the_forest`, `token_celebration`, `martial_art_spirit`, `mythical_dragon`, `attribute_booster`, `field_searcher`, `psychic_musician` are Yugipedia groupings with no contiguous JA name shared by their cards, so `DEC-015` does not apply by design.

### DEC-073 — Link Questions: Reading Rule for Membership, Thematic Series Links Kept
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/card_series.jsonl`, `dump/rush_card_series.jsonl`
- **Ruling:** Owner approved every recommended option for `REVIEW_QUEUE.md` link items #1–#5 (`batch/link-queue-sweep`). Totals: `13` series links added, `0` renames, `0` archetype-link changes, `0` collisions.
  - **#1 Added (JA contains the series string with the same reading; name already complies):** Master `18841`/`18857`/`18858` → `sekai`, `12092`/`12093`/`12310` → `tei`, `8986` → `unicorn`, `8491` → `gishiki` (singular `Rite` tolerated like `7188`/`12021`/`21627`); Rush `15449` → `juukikai`, `16147`/`16986` → `genba`, `21270` → `tei_rush`, `22233` → `gaia` (keeps `kaosu_sorujaa_rush`).
  - **#2/#3 Reading rule:** archetype and series membership follows the card's reading, not just its kanji (precedent `4744` `磁石の戦士α` / `8505` `地縛波`). Kept unlinked: `20753` (`メタルフレイム・ソードマン`), `9581` (`レイジ・オブ・ディープシー`), `14335` (`けっとうりゅう` vs `デュエル・ドラゴン`), `8940` (`一角獣`), `16867` (ruby-only `ニュー・クリア・ワールド`); archetypes `5226` `地縛霊` (`Earth Bound Spirit` stays), `12573`–`12575` `電磁石の戦士` (keep `woriaa`), `12744` (`フュージョナー` ≠ `フュージョン`).
  - **#4 No rename-forcing links:** `7374` stays `Chimera, the King of Beasts` (unlinked `キマイラ`, DEC-043) and `11631` stays `Mischief of the Gnomes` (`kobito` remains Rush-only).
  - **#5 Thematic series links kept:** links whose JA lacks the series string (`~40%` of all series links, e.g. `poddo`, `saikuron`, `9195` `baku`, `17126` `andetto`) are Yugipedia thematic membership; DEC-015 does not apply to them.

### DEC-074 — Optional Consistency Rulings: One Rendering per Word (Owner Choices)
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/archetypes.jsonl` (`reddo_deemon`), `dump/cards.jsonl`, `dump/rush_cards.jsonl` (`ocg_name`, `tcg_name`, `ocg_text`, `overriden_check`)
- **Ruling:** Owner settled the STATUS "optional consistency rulings" list (`batch/consistency-rulings`). Totals: `1` archetype case change, `26` renames (`17` Master, `9` Rush), `15` quoted `ocg_text` cascade rows, `0` collisions. Owner-supplied names (Step 3 custom; `overriden_check = 1`, old names backfilled per `DEC-016`):
  - **`スカーレッド` → `Scarred` everywhere:** `12066` **`Scarred Cocoon`**, `15002` **`Scarred Familiar`**, `15060` **`Scarred Reign`**, `19021` **`Scarred Daemon`** (Yugipedia). To keep `スカーレッド・デーモン` ⊃ `レッド・デーモン` matched, archetype `reddo_deemon` becomes lowercase-initial **`red Daemon`** (matches `Scarred Daemon` and `Red Daemon's Dragon`); quoted archetype references in `ocg_text` follow the lowercase (`"red Daemon" monster`: `12079`, `12272`, `12414`, `12469`, `22511`).
  - **`絶海` → `Distant-Seas`:** `17141` **`Distant-Seas Mare`** (matches `10254`).
  - **`深淵` → `Depths` everywhere (retires `Chasm`):** `4175` **`Depths King of the Underworld`**, `4585` **`Flower Blooming in the Depths`**, `6132` **`Depths Designator`**, `14204` **`DDD Depths King Bilgameš`**, `17146` **`Alba-Renatus the Depths Dragon`**.
  - **`超電導` → `Superconductive`:** `15836` **`Superconductive Wave Thunder Force`** (`DEC-059` lock).
  - **`天帝` → `Heavenly Emperor` in Rush too:** `15905` **`Yggdrago the Heavenly Emperor Dragon Tree`** with its `[L]`/`[R]` pieces `15904`/`15906`, and `16350` **`Mighty Gaze of the Heavenly Emperor`**.
  - **`守護獣` → `Protector Beast`:** `10944` **`Protector Beast of the Divine Tree - Gaou`** (matches `21036`).
  - **`魔法陣` → `Magic Circle`:** `12851` **`Runaway Magic Circle`** (matches `6224`).
  - **`混沌` adjectival → `Chaotic` (`DEC-028`):** `15477` **`Chaotic Valkyria`**.
  - **Skysavior order `Name the Skysavior X` for all:** `18620` **`Solciere the Skysavior Radiance`**, `18622` **`Degrace the Skysavior Flash`**, `18623` **`Dulkmua the Skysavior Illusion`**, `19684` **`Gulflare the Skysavior Shine`**.
  - **`大悪魔` hyphenated like `大天使`:** `19961` **`Arch-Demon of Dice`** (matches `19960` `Arch-Angel of Dice`).
  - **`・` as a space (§4.6):** `4073` **`Ultimate Perfect Form Great Moth`** (matches `23566`).
  - **Doubled words removed:** `13959` **`Hyakurai Thunder Dragon`** (`百雷` romanized, `DEC-006`); `23498` **`Holy Spirit Barrier —Mind Force—`**.
  - **Kept:** Rush `Jounin` vs Master `12124` `Chunin` (`DEC-017`).

### DEC-075 — Kept Series Mismatches Resolved: `Rite` Lock, `Creator Star God`, Cycliptron Flavor
- **Date:** 2026-12-01
- **Status:** Active
- **Scope:** `dump/series.jsonl` (`gishiki`), `dump/cards.jsonl` (`ocg_name`, `overriden_check`), `dump/rush_cards.jsonl` (`ocg_text`)
- **Ruling:** Owner settled the last STATUS "kept" items (`batch/kept-mismatches`). `0` collisions, `0` quoted `ocg_text` cascades.
  - **Series `gishiki` (`儀式`) lock → singular `Rite`** (old `Rites` kept in `tcg_name` per `DEC-016`). `Rites` contains `Rite`, so all members now satisfy `DEC-015` (`7188`, `8491`, `12021`, `21627` singular; `8492`, `12337` plural). `21629` `供物の下ごしらえ` stays linked as a thematic link (`DEC-073`).
  - **`創星神` → `Creator Star God`** (`創` + series `星神`, like `双星神` → `Twin Star God`): `9997` **`Sophia, the Creator Star God`**, `12762` **`Tierra, the Creator Star God`** (Step 3 custom over Yugipedia `Star-Creator God`, which lacks the series string; `overriden_check = 1`; TCG names already in `tcg_name`).
  - **`18436` `Cattycorn` vs series `Corn`:** no change; a coined lowercase compound matches case-insensitively (`DEC-062`).
  - **Rush `16590` Cycliptron flavor text:** `The keystone of the Sky Emperor` → **`The keystone of the Dragon Tree`** — the official JA reads `龍樹の礎` (Konami Rush DB, `DEC-072`), the `龍樹` of `15905` `Yggdrago the Heavenly Emperor Dragon Tree`, not `天帝`. Rest of the prose unchanged.

### DEC-076 — Paired `aliases` Field on `characters.jsonl` & 24 `Game` Persona Merges
- **Date:** 2026-12-02
- **Status:** Active
- **Scope:** `dump/schema.sql`, `dump/characters.jsonl`, `sync_db.py`, Studio (`app/`)
- **Ruling:** Adopted the paired `aliases` rework for `characters.jsonl` (`batch/character-aliases`), replacing the earlier naming-convention field idea:
  - **Storage & round-trip:** Normalized SQLite child table `character_aliases(character_id, alias_order, type, ocg_name, tcg_name)` (`ON DELETE CASCADE`) aggregates deterministically into an embedded `"aliases": [{"type", "ocg", "tcg"}, ...]` array on every row of `dump/characters.jsonl` (always `"aliases": []` when empty; no standalone `character_aliases.jsonl`).
  - **Allowed `type` values:** `"short"`, `"persona"`, `"title"`, `"nickname"`.
  - **Semantics & invariants (`sync_db.py check`):** Unlike top-level `tcg_dub_name` (`DEC-016`), alias `"tcg": null` marks an **OCG-only** alias (excluded from TCG→OCG lookup), whereas `"tcg" == "ocg"` (e.g. `"Nash"` / `"Nash"`, `"Playmaker"` / `"Playmaker"`) is valid and intentional for shared aliases. Within any `(series, tcg)` pair, a non-null `tcg` alias must map uniquely across the series.
  - **`series: "Game"` persona merges (`24` rows):** Merged 24 1-to-1 `Game` persona/title rows into their main character rows (`amnael` → `daitokuji`, `antinomy` → `bruno`, `blood_shepherd` → `kengo_dojun`, `blue_angel`/`blue_maiden` → `aoi_zaizen`, `brainwashed_jonouchi` → `katsuya_jonouchi`, `brave_max` → `naoki_shima`, `dark_kuroda` → `yami_kuroda`, `ds_carly_nagisa` → `carly_nagisa`, `ds_kyosuke_kiryu` → `kyosuke_kiryu`, `ds_rex_goodwin` → `rex_goodwin`, `ghost_girl` → `ema_bessho`, `hell_kaiser`/`kaiser_ryo` → `ryo_marufuji`, `light_tsukiko` → `tsukiko_kuroda`, `masked_fubuki` → `fubuki_tenjoin`, `merag` → `rio_kamishiro`, `mirror_macho` → `takeo_kagami`, `nash` → `ryoga_kamishiro`, `playmaker` → `yusaku_fujiki`, `psychic_tendo` → `saiko_tendo`, `soulburner` → `takeru_homura`, `strong_jukyu` → `jukyu_goriki`, `supreme_king_judai` → `judai_yuki`). Existing canonical `ocg_name`/`tcg_dub_name` values were left untouched; `characters.jsonl` now holds `1,450` rows with `24` embedded aliases.

### DEC-077 — Separate `lore_terms` Table for Anime/Manga/Media Terminology
- **Date:** 2026-12-03
- **Status:** Active
- **Scope:** `dump/schema.sql`, `dump/lore_terms.jsonl`, `sync_db.py`, Studio (`app/`)
- **Ruling:** Added a dedicated `lore_terms` table (`dump/lore_terms.jsonl`) instead of mixing anime/media terminology into `dump/terms.jsonl`:
  - **Schema:** `term_id` (PK), `series` (`"Shared"` for cross-series terms, otherwise matching `characters.series`), `category`, `ja_base` (`null` when identical to `ja_kana`), `ja_kana`, `ocg_name`, `tcg_dub_name` (`null` when identical to `ocg_name`; enforced in `TCG_BACKFILL_COLUMNS`), `en_legacy_terms` (nullable `; `-separated alternate/legacy English names).
  - **Isolation:** `dump/terms.jsonl` stays strictly scoped to locked OCG card-rule terminology (`DEC-011`) consumed by `lint_ocg_text` (`app/curation.py`) and `batch_packet.py`. `lore_terms` is wired into `sync_db.py`, Studio backend/UI (`Lore Terms` tab), and tests; initialized empty for owner curation.

### DEC-078 — Canonical Line Breaks for Pre-`①` Conditions & HOPT Clauses in Master `ocg_text`
- **Date:** 2026-12-04
- **Status:** Active
- **Scope:** `sync_db.py`, `dump/cards.jsonl`, `app/db_manager.py`, `apply_text_mod.py`, `tests/test_sync_db.py`
- **Ruling:** Adopted deterministic, strictly idempotent LF (`\n`) line-break normalization (`sync_db.format_ocg_card_text()`) in the DB export/normalization pipeline for Master `cards.jsonl` (`6,107` cards updated; `0` Rush/GBA changes):
  - **Rules:** (1) Place pre-`①` non-effect conditions onto their own line (`([.)]) +①` → `\1\n①`, guarding mid-sentence `; ①`); (2) place mid-box `"following effects"` HOPT headers onto their own line between numbered effects; (3) place trailing `per turn` / `per Duel` HOPT restriction clauses onto their own line below the last effect while keeping `① ② ③` inline; (4) split Pendulum cards on `\n[Pendulum Effect]\n` and format each box independently; (5) skip `[Requirement]`/`[REQUIREMENT]` Rush Duel text and normalize `\r\n` → `\n`.
  - **Idempotency & Option A layout:** Disallowing `. You can ` inside the pre-`per (?:turn|Duel)` body prevents over-matching in-effect `"for the rest of this turn."` restrictions (*Trap Trick*, *Tri-Brigade Kerass*, *Tri-Brigade Fraktall*, *Virtual World Rabbit - Tutu*, *Trap Track*), while keeping periods inside quoted card names (*Ms. Judge*, *Ukiyoe-P.U.N.K.*). Consecutive trailing HOPT sentences (*Fallen Angel Ixtab*, *Flame Dance - "Domei"*, *Pair Bear Scare!!*) stay together on a single trailing line (Option A), guarded by a line-start check for strict idempotency across all `15,083` Master cards.
  - **Pipeline enforcement:** Applied in `sync_db.write_jsonl()`, `sync_db.export_db()` (syncing SQLite in-place so DB and dump remain hash-identical), `sync_db.check_invariants()`, Studio `app/db_manager.py` (`normalize_row` and `export_to_dump`), and `apply_text_mod.py`.
