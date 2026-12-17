<p align="right">
  <a href="DATA_AND_ACCURACY.md">Español</a> · <strong>English</strong>
</p>

# Data & Accuracy

[← Overview](../README.en.md) · [Documentation index](README.en.md)

PokeChampions Core separates **data provenance** from **authority over runtime behaviour**. No source is assumed correct for every kind of question.

## Three catalogues with different counting rules · Local build 1.0.5

**MegaTeams** contains 348 teams designed for practice. **Tournaments** records teams documented at events. **Builds** imports individual sets. A single set can appear in more than one source.

| Tournaments | Events | Teams | Selection rule |
| --- | ---: | ---: | --- |
| M-B | 2 | 10 | Existing archive preserved. |
| M-C | 24 | 120 | “Hall of the fame”, up to five per event, giving Masters priority. |
| M-D | 7 | 213 | Six events with 32 places and one with 21. |
| **Total** | **33** | **343** | Each event keeps its original regulation. |

Limiting the M-C archive to top finishes reduced it from 892 to 120 teams. An edited copy of the sixth-place team from Stuttgart remained accessible after the original left the catalogue. M-D selection requires a link between the finishing position and the team sheet. All 213 sheets identify the six Pokémon. None establishes a complete SP spread. Missing values remain unknown.

**Smogon and Showdown** provide two ways to browse sets. There are 320 Smogon publications and 265 Showdown selections that also appear in Smogon. Matching equivalent sets yields **314 unique configurations**. The catalogue excludes 86 entries derived from usage statistics. [Reference calculator](https://calc.pokemonshowdown.com/champions.html) · [Set importer](https://github.com/smogon/damage-calc/blob/759b07a0d040c3ab1fd6564ba6129efe899be42c/import/src/set-import.ts).

| Filter test | Smogon | Showdown |
| --- | ---: | ---: |
| Base Charizard | 11 | 9 |
| Charizard X | 5 | 5 |
| Charizard Y | 6 | 4 |

Results depend on the form used to open the selector. These figures come from the 1.0.5 test catalogue.

## Authority model

The data process distinguishes official Pokémon Champions information for regulation, legal availability and published rules; pinned technical references for master data, identifiers, learnsets and reproducible behaviour; Champions-specific overrides of generic rules; and declarative project overrides only when independently justified and not safely derivable elsewhere.

Human-readable descriptions are documentation: they never govern a mechanic on their own.

## Offline catalogues

Data is packaged with the application. Research, import and generation happen during development, not on each execution. Every release retains a stable snapshot: a mutable external website or repository cannot silently change an already-installed build.

## Revisions and integrity

Internal tools record immutable revisions and hashes where practical. Generated artefacts can then be compared with the exact inputs they came from. Hashes check integrity and traceability; they do not independently prove a rule is correct.

## Conflicts and uncertainty

A Champions-specific official rule takes precedence over a generic interpretation. A Champions-specific technical override takes precedence over a general rule where that override applies.

Insufficient evidence leads to explicit insufficient context, a documented unsupported interaction or a scoped, evidence-backed override. Gaps are not filled simply because another Pokémon format behaves similarly.

## Regulation changes

A new regulation is a data change requiring its own acceptance. Participants, mechanics or entries introduced later do not automatically inherit historical validation campaigns.

An earlier passing campaign is not proof of a state that did not yet exist when it ran.

[How the data is used](TECHNICAL_OVERVIEW.en.md) · [Validation](VALIDATION.en.md)

## Snapshot reviewed for 1.0.1

The 4 November 2026 packaged tournament snapshot contains **730 teams from 19 tournaments**, verified against release 1.0.1/46. Selection uses places 1–32 per event and official category, retaining source ranks and accepting rank ranges only when their upper bound is at most 32. Regulation follows the historical event; unconfirmed values remain unknown.

Smogon Strategies supplies attributed build references; tournament sources may publish only species or incomplete spreads. Such entries are not evidence of an item, ability or SP value. Notes preserve unknown SP and warn before using editable zero defaults. These snapshots are updated during development, not synchronised from the network at runtime. [User-facing details](FEATURES.en.md).
