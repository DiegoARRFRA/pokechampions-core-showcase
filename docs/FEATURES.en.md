<p align="right"><a href="FEATURES.md">Español</a> · <strong>English</strong></p>

# Features

[← Overview](../README.en.md) · [Gallery](GALLERY.en.md) · [Index](README.en.md)

**User guide · Local 1.0.5 build.** See the [version history](PROGRESS.en.md) to relate these features to the 1.0.1 screenshots. SP are the points distributed across stats.

## MegaTeams

In **My Teams → MegaTeams**, choose Singles or Doubles and search for the target Mega. Compare the strategies in each A/B pair, inspect the lineup, expand the guide and open the six member profiles. Search distinguishes X, Y and Z forms where applicable. Each profile explains how to use all four moves on that team.

| Entry point | M-D teams | Use |
| --- | ---: | --- |
| My Teams | 348 | Browse a team and save an editable copy. |
| Battle and Lead Trainer | 176 | Load Doubles teams and choose members. |
| Versus and 1HITKO | 348 | Select a member for a calculation. |

Switching languages with a profile open keeps the same team, variant and member. Catalogue updates preserve personal teams.

## Battle

Prepare a doubles scenario with up to two members per side and analyse speed, entry abilities, weather and effects. **Simulate the start of turn 1** sits immediately above **Configure effects**. Analysis distinguishes certainty, ties and unknown information; it does not resolve a complete battle, subsequent turns or an opponent's decisions.

Load members from saved teams, tournament teams or notes. Select one or two members: an explicitly chosen slot takes priority, the only free slot is used directly, and alternative destinations or replacements require a destination choice. Loading a configuration does not replace the remaining team.

Temporarily adjust SP and nature to compare scenarios without rewriting the saved source.

In the stat editor, save a new note or explicitly select one to update. Loading a note asks for confirmation before replacing an edited draft. Applying a temporary change keeps the slot, current HP and manual weather. Cancelling leaves the battle scenario intact.

## Versus

Configure attacker, defender and move; inspect damage ranges, remaining HP and uses required for a possible or guaranteed KO. Battle conditions, stats, ability and item contribute to the calculation. **Master Mode** explores scenario effects and compares their influence.

Load notes into attacker or defender. Saved compatible fields are restored; a missing ability is not invented. Where a choice is needed, the editor requires a legal ability before saving.

## EV Lab

Still available within Versus to explore HP and defensive investment and search for a spread that survives the configured attack. Its historical name remains, although training controls display **SP**. Results depend on the chosen attack, nature, effects and constraints; they are not universal builds.

## 1HITKO

Search for one-hit KO candidates against the configured defender. Progress, cancellation, sorting and result filters are available; **defensive Master Mode** configures the relevant defensive scenario. Cancelled or superseded jobs must not publish another search's results.

**Guaranteed** means the minimum damage across the modelled rolls reaches the target HP under those conditions, **assuming the move lands**. It does not guarantee accuracy, absence of protection, an unconfigured critical hit or an unchanged opponent build. The search excludes multi-hit moves and extra ability-driven hits; those interactions can be analysed in Versus within its supported coverage.

## Teams and coverage

Create teams, configure members and save ability, item, nature, SP and moves. Add a Pokémon from a note and inspect defensive coverage, including weaknesses, resistances, immunities and supported ability effects.

## Tournaments and builds

Filter the team library by regulation, tournament and date, select multiple tournaments and sort results. Regulation belongs to the historical event: an older competition is not assigned today's regulation because of its viewing date. Unconfirmed regulation is shown as unknown.

The local build includes **343 teams from 33 tournaments**. See [selection criteria and missing data](DATA_AND_ACCURACY.en.md) for M-B, M-C and M-D.

Choose Smogon or Showdown when importing builds. Both cards use the recommended builds icon. The selector respects the current Pokémon and form, even when a previous search returns late. If there are no compatible sets, the list stays empty. Search by name, sort in either direction and filter by Singles or Doubles. An information icon explains why sets with an unconfirmed format appear under both filters.

## What's new

The Updates screen has seven pages. Browsing them all leaves the badge in place. Marking the news as read clears it, even after restarting or switching languages. The pulse pauses outside Home or in the background. Reduced motion keeps the indicator still. The information tab retains the calendar, regulation and Google Play link.

## Pokémon Notes

Configurations are grouped by Pokémon and form. The library supports localised alphabetical order and recent-update order; users choose a specific configuration within a group, even when only one exists.

Notes save nature, SP and ability; full configurations may also retain item and moves. They can be reused in Battle, Versus, 1HITKO and teams for compatible fields. Older notes without an ability remain readable without attributing a choice that was never recorded.

An incomplete published spread displays **—** for unknown SP. Loading uses zero as an editable starting point for those fields and shows a notice; this does not claim that the author published zero. Explicit confirmation of reviewed fields allows a complete personal configuration to be saved.

## Library

**STATS** provides statistics and each Pokémon's learnset. **Moves and users** lets users inspect a move and the Pokémon that can learn it.

Both move views share type, power and attack-category filters: **Physical, Special and Status**. Multiple categories are alternatives to each other and combine with other filters and search. Selecting none or all three leaves category unrestricted. Selections can be applied or cancelled, and lists can be sorted.

## Lead Trainer and History

**Lead Trainer** practises opening pairs against saved or catalogue teams: choose before revealing the opponent's lead, then manually record the practice outcome.

**History** stores matches, opponents, notes and team summaries. It does not automatically read results from the game. Draft confirmation uses identity and revision checks to prevent duplicates or silent overwrites. [Persistence](DATABASE.en.md).

## Appearance, languages and audio

Light, dark and system themes; current icons and a transparent in-app logo. Eight languages: Spanish, English, French, German, Italian, Portuguese, Japanese and Korean. Main tools and catalogues work offline; opening a source or the web privacy policy requires connectivity.

Audio is optional, with playback and volume controls. The catalogue includes **Tribute to Anime** and **Jojo´s rute** (exact displayed name). Public demos contain no audio and do not distribute complete tracks.

[Validation](VALIDATION.en.md) · [Outstanding work](ROADMAP.en.md)
