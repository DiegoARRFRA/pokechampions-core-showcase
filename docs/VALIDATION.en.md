<p align="right"><a href="VALIDATION.md">Español</a> · <strong>English</strong></p>

# Validation and QA

[← Overview](../README.en.md) · [Technical overview](TECHNICAL_OVERVIEW.en.md) · [Documentation](README.en.md)

**Documentation review, 17 December 2026.** Each campaign retains its version and environment. Focused tests may overlap, so figures from separate runs are reported independently.

## 1.0.5+59 · Local integration

| Check | Observed result |
| --- | --- |
| Final catalogue | The reader recovered 348 IDs in each of eight languages. Across languages this gives 2,784 guides, 16,704 profiles and 66,816 move explanations. |
| Meaning | The first combined review examined 464 passages directly, resolving 45 Spanish issues and synchronising one Japanese passage. Subsequent team changes received a separate review. |
| Interface in eight languages | Checks covered 23,280 UI messages in total and 1,293 glossary entries per language. Reviewing 111 keys per language led to 33 corrections. |
| Presentation | 19 test captures covering both themes, narrow windows and text scaling up to 130%. The public gallery retains the earlier images. |
| Windows Release persistence | Three sessions with two actual process restarts using one synthetic profile. The read status, a note and a personal copy were recovered. |
| Flutter tests | 165 distinct tests passed during patch review. After team changes, the final check passed 20 focused tests. Targeted Dart analysis was clean. |

### Three checks with observable outcomes

1. **Battle notes.** Save a Modest Venusaur with 12 SP in HP and 20 in Special Attack. After restarting and loading the note, Special Attack again read 154 with that configuration.
2. **Language and identity.** Switch languages with a profile open and let an older request finish out of order. Testing caught a mismatch between the UI and glossary, which was fixed. The final review included both Curly Form Tatsugiri variants and Japanese text.
3. **Selection and copying.** Tests loaded Doubles Charizard X B into Lead Trainer and Battle and checked independent persistence of a personal copy. They also confirmed that base Abomasnow showed the correct icon when holding Abomasite.

Structural checks covered every edition. Visual and semantic review used samples. The general audit retained warnings about canonical data, inventories and historical categories. Specific message, terminology and screen checks passed. Windows tests do not establish how this build performs on an Android phone.

[Product tour](PROGRESS.en.md) · [Windows measurements](PERFORMANCE.en.md)

## Multilingual review, 14 November

[Cases and full matrix](SCENARIOS.en.md). Eight languages including pt-PT, 64 screenshots of 1.0.1 (24 Android and 40 HOST), 16 extra visual variants, 88 interaction/storage passes across eight separate runs and 10 focused text-fix regressions. Both fixes were under review at the time of this campaign. Analysis of lib/test passed after completing the review checkout dependencies; earlier attempts remain archived. These figures are not added to the 5 November global suite.

Focused shared regression run on the published revision: **207 passes, 0 failures, exit 0; 8 min 36 s**, 12 files. Covers independent Versus audits, 1HITKO minimum/lifecycle contracts, Battle destinations/selectors, notes, filters, turn entry, Openings, History SQLite and EV Lab/Master clarity. Not a global suite or an eight-language repetition of every case. Proposed wording fixes do not change formulas.

## 1.0.1 evidence from 5 November

| Check | Environment and result | Limit |
| --- | --- | --- |
| Final global suite, 2026-11-05 | Windows HOST, copy of release 1.0.1/46, serial unfiltered execution: **13,706 passes, 0 failures, 17 omissions, exit 0; 92 min 48 s**. | Omissions are optional captures; the count is not a coverage percentage. |
| Analysis and localisation, 2026-11-05 | Static analysis and i18n checks passed during final preparation. | Does not prove behaviour on physical hardware. |
| Focused checks, 2026-11-05 | 21 initial passes and 13 final passes on the delivery copy. | Separate runs; not added to 13,706. |
| Update 1.0.0/31 → 1.0.1/46 | Android API 36 emulator, x86_64, 4 KiB pages, release installation. Retained the fixture's team, ability/SP note, match and preferences. | Synthetic data in a dedicated store. Does not certify every historical store. |
| Native flows in 1.0.1/46 | Same emulator: notes in Battle/Versus, missing-ability selection, 1HITKO, Lead Trainer, Library filters and audio play/pause/resume. | Not a physical test, Bluetooth test or benchmark. |
| 16 KiB compatibility | Static ELF alignment and ZIP packaging checks on the artifact. | Actual execution with 16 KiB pages remains outstanding. |

Updating a fresh fixture does not resolve an older incompatible store: that case remains open and its data was preserved. Universal recovery or compatibility with every previous state is not claimed.

The [gallery's](GALLERY.en.md) HOST captures render real widgets with fictional data; they check presentation, not Android backend execution. Their capture tests are not added to the earlier global total.

## Historical evidence

| Campaign | Retained result and scope |
| --- | --- |
| HOST suite, 2026-09-20 | **5,058 passes, 0 failures, 0 omissions, exit 0**. Serial and unfiltered; started on the 19th and accepted at 00:44 Europe/Madrid on the 20th. No longer the current total. |
| September focused repairs | 373 focused passes with traceability for 79 earlier failures. Not another global suite. |
| HOST suite, 2026-09-14 | 4,849 passes, 0 failures and 0 omissions after an import correction. |
| Historical Versus comparison | 104,091 scenarios within that campaign's catalogue and scope. |
| Historical 1HITKO validation | 361 forms and 12,987 attacker/defender pairs from that campaign. |
| Historical physical QA | POCO F5, Android 15: installation, identity, navigation, persistence, appearance and updates of early releases, including 1.0.0+2. Does not certify 1.0.1/46. |

The last three campaigns already appeared in the September showcase. Their exact dates and full revisions are not identified in the public summary: they remain background evidence, not recent measurements or guarantees for the current catalogue. Failed attempts and later revalidation remain in private records.

## Outstanding checks

Physical Android testing of the final build falls outside this campaign. Long audio sessions, 16 KiB pages and the incompatible historical store retain their earlier review status. The [performance study](PERFORMANCE.en.md) separates the Android emulator from Windows Release.

Play Console has not been inspected: the effective track, tester access, used codes and registered upload certificate need evidence there. This concerns delivery details; the public listing was independently checked on 2026-11-14 as recorded below.

## Public links

On 2026-11-05, anonymous HTTP requests returned **200** for the [privacy policy](https://pokechampions-core-privacidad.pages.dev/) and [contact profile](https://github.com/DiegoARRFRA). The public policy still identifies version **1.0.0**: it is accessible, but an external editorial update remains outstanding. Its displayed email address has not been tested by sending a message.

During the **2026-11-05** review, an anonymous Google Play request returned HTTP **404**. That historical result no longer describes current availability.

On **2026-11-14**, the [public Google Play listing](https://play.google.com/store/apps/details?id=com.pokechampionscore.external) was retrieved without signing in. It showed **POKECHAMPIONS CORE**, developer **Rakull Dev**, a download action and the first public release description: free, with no ads, in-app purchases or registration. The overview now links to this listing. This verifies the published listing; it does not install the app or certify every device, territory or later release.

The privacy policy was also checked again on 2026-11-14 and still identifies version 1.0.0. Its external editorial update remains outstanding.

## Showcase checks

The [validator](../CONTRIBUTING.en.md#showcase-validation) checks links, anchors, path case, ES/EN technical pairs, overviews and galleries in eight languages, inventory, hashes and media decoding. Visual and private-information review are separate. [Media documentation](../media/README.en.md) distinguishes provenance and transformations. These checks do not rebuild or certify the application.
