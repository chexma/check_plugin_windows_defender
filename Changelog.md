# Changelog

All notable changes to this plugin. Versions match `version` in `package`
and the release tags `v<version>`.

## [Unreleased]

- Development environment migrated to
  [checkmk-plugin-template](https://github.com/chexma/checkmk-plugin-template);
  agent plugin source moved to `agents/windows/plugins/` (no functional change)

## [2.5.2] - 2026-09-29

- Agent Bakery rule now has a "Deployment type" option: deploy synchronously, deploy asynchronously
  with an execution interval, or do not deploy (previously the rule had no parameters)
- Bakery plugin validates the rule with a pydantic model instead of `no_op_parser`

## [2.5.1] - 2026-09-29

- Fixed: scan age set to "No levels" no longer raises CRIT when a scan has never been executed
- A scan that has never been executed no longer emits a misleading age metric of 0
- Documentation: Bakery API v2 is unstable in 2.5, edition names updated (Pro, Ultimate, Cloud)

## [2.5.0]

- Ported to Checkmk 2.5 (requires 2.5.0 or later)
- Bakery plugin migrated from Bakery API v1 to Bakery API v2 (`cmk.bakery.v2_unstable`, unstable in 2.5)
  in the plugin family layout (`cmk_addons/plugins/windows_defender/bakery/`, agent source in `.../agents/`)
- Check API v2, Rulesets API v1 and Graphing API v1 are unchanged in 2.5 - no functional changes to the check

## [2.4.9]

- Code refactoring for better maintainability
- Added TypedDict for type-safe check parameters
- Factory functions in ruleset to reduce code duplication
- Added combined graphs for signature and scan ages
- Removed unused code and imports

## [2.4.8]

- Fixed `check_levels()` parameter format for Checkmk 2.4 API v2

## [2.4.6]

- Removed auto-detect date format option
- Simplified date parsing logic

## [2.4.5]

- Added configurable date format parameter (eu/us/iso)
- European date format as default

## [2.4.3]

- Added graphing support (metrics, perfometer)

## [2.4.2]

- Migrated to Checkmk 2.4 Check API v2

## [2.4.1]

- First working version for Checkmk 2.4
