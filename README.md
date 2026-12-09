# Tredecadia

**Read in:** English · [Русский](README.ru.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Türkçe](README.tr.md) · [Polski](README.pl.md) · [Українська](README.uk.md) · [ქართული](README.ka.md) · [Հայերեն](README.hy.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [فارسی](README.fa.md) · [हिन्दी](README.hi.md) · [বাংলা](README.bn.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [All languages](README.languages.md)

Tredecadia is an open 13 × 28 perennial calendar standard with equal months, stable weekdays, a continuous mathematical year coordinate, and internationally neutral month and weekday names.

> **Status: stable `v1.1.0`, with nine stable month-display localization profiles.**

[Official project page](https://stanleyll0yd.github.io/en/research/tredecadia/)

Stable release: [`v1.1.0`](https://github.com/StanleyLl0yd/tredecadia/releases/tag/v1.1.0)  
Previous stable: [`v1.0.0`](https://github.com/StanleyLl0yd/tredecadia/releases/tag/v1.0.0)  
Historical RCs: [`v1.1.0-rc.1`](https://github.com/StanleyLl0yd/tredecadia/releases/tag/v1.1.0-rc.1) · [`v1.0.0-rc.2`](https://github.com/StanleyLl0yd/tredecadia/releases/tag/v1.0.0-rc.2) · [`v1.0.0-rc.1`](https://github.com/StanleyLl0yd/tredecadia/releases/tag/v1.0.0-rc.1)

## Core model

- 13 months × 28 days = 364 regular in-month days.
- Every month has exactly four complete weeks.
- Day `01` of every month is `W1` / **Mene**; day `28` is `W7` / **Toze**.
- **Equinox / New Year Day (`EQ`) opens each Tredecadia year** and is outside the month/week cycle.
- A leap year has one additional intercalary **Earth Day (`ED`)** after month 13 day 28 and immediately before the next year's `EQ`.
- The canonical month and weekday names are designed for international neutrality and high mutual distinguishability.

Ordinary-year boundary:

`Y-EQ → Y-01-01 → … → Y-13-28 → (Y+1)-EQ`

Leap-year boundary:

`Y-EQ → Y-01-01 → … → Y-13-28 → Y-ED → (Y+1)-EQ`

## Canonical weekdays

Tredecadia weekday identity is structural and independent of Gregorian weekday labels.

| Position | ID | Canonical name | Syllables | Citation IPA |
|---:|---|---|---|---|
| 1 | `W1` | Mene | `ME NE` | `/ˈme.ne/` |
| 2 | `W2` | Noko | `NO KO` | `/ˈno.ko/` |
| 3 | `W3` | Kese | `KE SE` | `/ˈke.se/` |
| 4 | `W4` | Zoyo | `ZO YO` | `/ˈzo.jo/` |
| 5 | `W5` | Sote | `SO TE` | `/ˈso.te/` |
| 6 | `W6` | Yemo | `YE MO` | `/ˈje.mo/` |
| 7 | `W7` | Toze | `TO ZE` | `/ˈto.ze/` |

Every regular month repeats that order exactly four times. Machine IDs `W1..W7`, their order, the canonical ASCII names, and their ordered two-syllable identities are part of the intended stable v1 identity. Stress is not identity-critical; citation pronunciation uses weak initial prominence.

RC1 used `Monday` through `Sunday` directly in the calendar registry. RC2 intentionally replaces that prerelease-only surface before stable v1.0.0. The published RC1 tag and assets remain immutable historical records.

## Tredecadia Era

Tredecadia uses the **Tredecadia Era (TE)**, a single integer year coordinate with a real year `0`.

The mathematical origin is:

`TE 00000-EQ ↔ proleptic Gregorian astronomical year -9999, March 20`

Astronomical Gregorian year `-9999` is conventionally described as **10000 BCE**. The epoch is not claimed to be the beginning of humanity, civilization, agriculture, the Holocene, or any historical process. It is only the mathematical origin of the Tredecadia year coordinate.

Tredecadia does not use BCE/CE internally:

```text
…  -2  -1   0   1   2  …  9999  10000  …  12025 …
```

For the civil conversion profile, if `G` is the astronomical Gregorian year containing a Tredecadia year's `EQ` and `01-01`:

`TE year = G + 9999`

Examples:

| External year | Astronomical G | Tredecadia year |
|---|---:|---:|
| 10000 BCE | -9999 | 0 |
| 1 BCE | 0 | 9999 |
| 1 CE | 1 | 10000 |
| 2026 CE | 2026 | 12025 |

The March-20 anchor is a deterministic **civil convention associated with the March equinox**. It is not a claim that the astronomical equinox instant occurs on March 20 in every year, location, or time scale.

## Date presentation

Canonical interchange uses a strict ASCII form with a minimum five-digit year field, for example `12025-07-11`, `00000-EQ`, and `-00001-01-01`.

Human-facing presentation may suppress leading zeroes and may use a typographic minus sign, for example `1 TE` or `−1 TE`. These are display forms, not alternate canonical identifiers.

Accessible interfaces should expose the era, signed integer year, month/day identity, weekday identity where relevant, and named intercalary day semantically. `EQ` should be presented accessibly as **Equinox / New Year Day** and `ED` as **Earth Day**, rather than relying on the two-letter machine tokens alone.

## Month pronunciation

Month identity is the ordered sequence of five canonical CV syllables. Stress is not identity-critical.

Tredecadia's reference/citation pronunciation uses **weak initial prominence on the first syllable**. Full, Short-6, and Short-4 forms keep that same reference-prominence location, so shortening never moves the citation stress.

Short-4 is the preferred conversational compact form when the month context is already clear; Short-6 remains the safer written/display abbreviation where more redundancy helps. Fuzzy or low-confidence recognition must not silently turn one valid Short-4 month into another.

Localized speech may adapt stress, rhythm, and predictable allophony to the target language while preserving the recognizable canonical segmental sequence.

## Localization profiles

Canonical identities and localized aliases are intentionally separate. `registry/months.json` contains language-neutral canonical month identity; `registry/localizations.json` contains independently reviewed and accepted stable month display aliases.

Localization profiles progress through `candidate` → `reviewed` → `stable`; generated mappings cannot skip independent review.

Stable `v1.0.0` introduced three **stable** month display profiles:

- Russian Cyrillic (`ru-Cyrl`);
- Japanese Katakana (`ja-Kana`);
- Korean Hangul (`ko-Hang`).

Stable `v1.1.0` promotes six additional independently reviewed **month-only** display profiles to `stable` maturity:

- Georgian Mkhedruli (`ka-Geor`);
- Eastern Armenian (`hy-Armn`);
- fully vocalized Arabic (`ar-Arab`);
- Hindi-oriented Devanagari (`hi-Deva`);
- Bengali (`bn-Beng`);
- Iranian Persian (`fa-Arab`).

Their aliases are presentation/localization data only: canonical month numbers, Latin names, syllable identities, Short-6 and Short-4 remain unchanged. All six profiles passed explicit stable acceptance and clean RC observation; their reviewed mappings are unchanged. Weekday aliases remain out of scope because the weekday `E/O` syllables require a separate evidence and review surface.

## Specification

- [`specification/calendar-standard.md`](specification/calendar-standard.md) — calendar structure, canonical weekdays, and Tredecadia Era.
- [`specification/conversion-standard.md`](specification/conversion-standard.md) — proleptic-Gregorian civil conversion and structural weekday indexing.
- [`specification/month-naming-standard.md`](specification/month-naming-standard.md) — canonical month names, pronunciation, abbreviations, and Short-4 recognition.
- [`specification/date-notation.md`](specification/date-notation.md) — canonical date representation and accessible human presentation.
- [`specification/localization.md`](specification/localization.md) — localization semantics.
- [`specification/localization-profiles.md`](specification/localization-profiles.md) — profile methods, maturity, evidence, and promotion.
- [`specification/compatibility.md`](specification/compatibility.md) — v1 compatibility boundary and versioning rules.

Machine-readable data lives in [`registry/`](registry/); verification vectors and executable checks live in [`tests/`](tests/). Design rationale is intentionally separated from normative text in [`rationale/`](rationale/).

## Canonical months

| # | Full name | Short-6 | Short-4 |
|---:|---|---|---|
| 01 | Masanumika | Masanu | Masa |
| 02 | Tasuzunumu | Tasuzu | Tasu |
| 03 | Nazumasanu | Nazuma | Nazu |
| 04 | Mikasumani | Mikasu | Mika |
| 05 | Yanimuzunu | Yanimu | Yani |
| 06 | Zumitanasu | Zumita | Zumi |
| 07 | Muyasanumi | Muyasa | Muya |
| 08 | Sunizusaka | Sunizu | Suni |
| 09 | Numanamuta | Numana | Numa |
| 10 | Kazunusuya | Kazunu | Kazu |
| 11 | Yanazumasa | Yanazu | Yana |
| 12 | Sanumikazu | Sanumi | Sanu |
| 13 | Nimutazuna | Nimuta | Nimu |

## Example

Proleptic Gregorian `2026-09-15` maps to:

`TE 12025-07-11`

Regular day 11 has weekday index `(11 - 1) mod 7 = 3`, therefore `W4` / **Zoyo**. This Tredecadia weekday is structural and does not inherit the Gregorian weekday label of the corresponding civil date.

## Python reference implementation

A dependency-free reference converter is available at [`reference/python/tredecadia.py`](reference/python/tredecadia.py). It is executable documentation and a conformance aid; the specification and registries remain normative.

```console
$ python reference/python/tredecadia.py from-gregorian 2026-09-15
12025-07-11

$ python reference/python/tredecadia.py to-gregorian 00000-EQ
-9999-03-20
```

The reference code supports negative and zero astronomical Gregorian years, negative and zero Tredecadia years, `EQ`, conditional `ED`, strict canonical ASCII Tredecadia parsing, human display-year formatting, and both conversion directions. CI cross-checks it against the published vectors and the independent calendar-arithmetic oracle. See [`reference/python/README.md`](reference/python/README.md).

## Release-candidate verification

RC CI validates the published JSON Schemas with a Draft 2020-12 implementation, checks local links and duplicated canonical tables, freezes compatibility-critical constants, exhaustively cross-checks calendar conversion windows, proves the RC1→RC2 difference is limited to the declared weekday/schema surface, and proves release bundles are byte-for-byte deterministic for a fixed source tree.

The historical `v1.0.0-rc.1` prerelease points to commit `937d8d681fcce6095d6a4d196783136b908c1be5`; its published archive SHA-256 remains:

`018a804f518b3cbff402e91f5aba7d7aba05361f6bf4b01de593c8ac17a0abdf`

To reproduce that historical archive, check out `v1.0.0-rc.1` and run the release builder from that exact source tree.

Published RC2 identity:

- source commit: `b816d613618d51515d910e0d3bdb9d2f211b6d22`;
- published at: `2026-09-16T09:44:59Z`;
- archive: `tredecadia-1.0.0-rc.2.tar.gz`;
- archive SHA-256: `23e40180098c656c88aa4ba27c6989ac053d9ce8b8029c9ce2e3b16946bf32ec`.

The guarded RC2 publication workflow reran the complete release conformance suite, built deterministic assets, refused pre-existing tags/releases, verified that the remote tag targets the exact source commit, downloaded the published archive and `SHA256SUMS` again, and byte-compared both with the locally generated assets. `release/published-releases.json` and `release/rc2-identity.json` now lock that source/archive identity.

The RC2 observation completed after its required one-full-day interval with no compatibility-critical findings or open reports. Stable `v1.0.0` was subsequently published from source commit `8c272bf6a48b1b84a4b2ca8c1db43c6ffb9f5ce3`; its deterministic archive SHA-256 is `2f14cc4fb2bcac2cfcce280ddbe948d4c65cab098ce23c1d385d220709f5c392`.

Published v1.1.0-rc.1 identity:

- source commit: `8d1b5a0c05eab8875e95b9896fd1c386edfe1220`;
- published at: `2026-09-18T08:01:59Z`;
- archive: `tredecadia-1.1.0-rc.1.tar.gz`;
- archive SHA-256: `5b32dad3438572b67381ef5af05bf6fd915a2393fc69c8c132b7bef125ff876e`;
- earliest observation completion: `2026-09-19T08:01:59Z`.

The guarded v1.1 RC publication workflow reran the complete conformance suite, verified the exact remote tag target, downloaded the published archive and checksum, and byte-compared both with the deterministic local build. The v1.1 RC observation completed on 2026-11-03 after the required minimum interval, with zero recorded compatibility-critical findings and zero open RC feedback reports. All six additional profiles were explicitly accepted for stable maturity; the stable release uses the same canonical calendar identity.

Published stable v1.1.0 identity:

- source commit: `d6f64bdf7a0fadee8335a327532d2e0d51ab301c`;
- published at: `2026-11-03T12:38:01Z`;
- archive: `tredecadia-1.1.0.tar.gz`;
- archive SHA-256: `2d83f2b777ae0a711bb27a0c38830aa9fa6c91ad516bcacbe980213450f189da`.

The guarded stable publication workflow passed its release conformance gates, tagged the exact protected-main commit, and re-downloaded and byte-compared the published archive and checksum with the deterministic local build. The release registry locks this version, source commit, and archive digest from reuse.

## Licensing

Documentation, specifications, machine-readable registries, and test vectors are licensed under **CC BY 4.0**. Source code, scripts, and CI/workflow code are licensed under the **MIT License** unless a file states otherwise. See [`LICENSE.md`](LICENSE.md).

The licenses do not grant trademark rights in the Tredecadia name or branding.

## Versioning

The current stable release is **`1.1.0`**, a compatible minor localization expansion from **`1.0.0`**. Published tags and artifacts remain immutable; incompatible changes to the canonical v1 identity require an explicitly versioned compatibility process rather than rewriting an existing release.
