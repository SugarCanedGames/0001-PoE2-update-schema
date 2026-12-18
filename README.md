Title: [PoE2] Update schema and exporter for PoE2 1.0

Abstract

The PoE2 dat spec was last generated for 0.5 (June 2026), so the poe2wiki exporter breaks on PoE2 1.0 data. This regenerates poe2.py from the current dat-schema and fixes the exporter code for the columns 1.0 removed or renamed.

Action Taken

Regenerated the PoE2 spec

PyPoE/poe/file/specification/data/poe2.py was regenerated from the latest poe-tool-dev/dat-schema release with pypoe_schema_import --poe2 -a poe2, run against the committed file so existing virtual fields carry forward. Tables go from 1251 to 1393. 1.0 changed 134 tables, and these ones matter for poe2wiki:

GrantedEffectStatSetsPerLevel: 1.0 removed a bool and an i32 mid-row (dat-schema 8f1e2cb). The old spec expects 185 bytes per row against 180 real, so the skill exporter stops with RUNTIME_ROWSIZE_MISMATCH.
WorldAreas: same kind of row size mismatch, which stops the area exporter.
GrantedEffects, Mods, PassiveSkills: columns were inserted or removed mid-row but the rows got longer, so the old spec reads them with no error and the exported values are shifted.
14 other tables the exporter uses only had columns appended, so they read correctly either way.

Seven tables were removed in 1.0 (EndgameRegionActionButtons, EndgameRegionActionButtonsRequiredQuestFlags, EndgameRegionActionCurrencyItems, MercenaryRenownLevels, PassiveSkillFilterGroups, TrapTools, UltimatumLifescalingPerLevel). None of them is used by poe2wiki.

Mods: 8 stat slots (generation/virtual_fields.py)

Since 8639f7f set poe2constants.MOD_MAX_STATS = 8, parser._get_stats and mods.py read mod["StatsKey7"], which the PoE2 spec never had, so every mod raises KeyError: No column StatsKey7. The schema names these keys Stat7/Stat8, so I added aliases StatsKey7/StatsKey8, Stat7Zip/Stat8Zip, and widened StatsKeys and Stats to 8.

PassiveSkills: 7 stat values (virtual_fields.py, parsers/passives.py)

Added a StatValues virtual field over Stat1Value..Stat7Value and raised PassiveSkillParser._MAX_STAT_ID from 5 to 7. The alternate passives parser is unchanged.

Removed columns (parsers/item.py, parsers/passives.py)

Flasks.BuffDefinition is gone in 1.0 (replaced by a GrantedEffect key), so flasks no longer export buff_id. _apply_flask_buffs still works because it uses UtilityFlaskBuffs.BuffDefinition.
PassiveSkills.ReminderStrings is gone, so passives no longer export reminder_text.

No other removed or retyped column is read by poe2wiki.

Skill exporter: GemEffects columns (parsers/skill.py)

SkillParser._GEM_EFFECT_COLUMNS listed PoE1's GrantedEffect2, GrantedEffectHardmode and GrantedEffect2Hardmode. PoE2's GemEffects has never had them (it has GrantedEffect plus a list, AdditionalGrantedEffects), so every skill export raised KeyError: 'GrantedEffect2' while building its index. The list is now GrantedEffect and AdditionalGrantedEffects, and _effects_from_gems walks the list column.

skill by_gem also only matched the internal GemEffects.Id, so by_gem "Soul Extraction" found nothing even though the help text asks for the in-game name. It now matches the GemEffects Id or Name, or the gem item's name (SkillGems -> BaseItemType -> Name).

SkillParser.export also never passed the skill gem to _skill, so every skill failed with 'NoneType' object is not subscriptable at the level requirement lookup (and the page was written without its level data). It now passes skill_gem, and skills with no gem (monster and item skills) skip level and attribute requirements.

Monster mod text (parser.py)

_get_stats indexed format_string(...) with [0], but it returns a TranslationStringFormatResult now, so mods rowid stopped with a TypeError at the first monster-domain mod. It uses .string, as the PoE1 wiki parser already does.

Testing

pyflakes is clean and black (-l 100) leaves the changed files unchanged.
All poe2wiki parser modules import and the new spec loads.
I built one-row .datc64 files shaped like 1.0 and read them with DatReader. On GrantedEffectStatSetsPerLevel the old spec raises the row size error and the new spec reads it. On Mods, the old spec raises the StatsKey7 KeyError and the new spec reads all 8 stats.
tests/PyPoE/poe/file/test_dat.py has the same 18 failures on unmodified dev as with this change. With this change, test_dat, shared and test_formula give 18 failed and 249 passed.
Caveats
I ran the exporters against the live 1.0 files in a GitHub Actions test workflow (files written with --write, nothing posted to the wiki). Before this change 2 of 11 core tables could be read; with it all 11 read and every export finished with exit code 0 and no Python errors: the gem item page and skill by_gem (Soul Extraction, levels 1-20 with requirements and stats), 32 flasks/charms, 28 essences, 964 skills, 18,698 mods (67 with a 7th stat), 9,493 passives and 526 areas. Remaining output is warnings only: new enum values (MOD_DOMAIN 30/38/39/40, WORDLISTS 57-62) and stats with no translation.
Flask buff_id and passive reminder_text stop being exported. If the wiki still wants them, they need a new source in 1.0.
I haven't checked that the poe2wiki templates accept passive stat6/stat7.
Four carried-over aliases now point at columns that no longer exist (Flasks.BuffDefinitionsKey, Mods.Heist_StatsKey0/1, PassiveSkills.ReminderTextKeys). Nothing in poe2wiki reads them, so I left them alone.
Spec validation (validate=True) fails on both the old and new spec over the AchievementItemRewards BaseItemTypesKey alias. That's older than this change, and the default load doesn't validate.
FAO

[Add the people to tag here, or delete this section.]
