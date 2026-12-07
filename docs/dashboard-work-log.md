# DSO 576 dashboard work log

December 5–6, 2026

[Live Medi-Cal Language Access Dashboard](https://dso576-medi-cal-language-access.streamlit.app/) · Release branch `codex/interactive-county-dashboard`

The dashboard helps county health planners choose where to investigate language
access. This round addressed Professor Yeganeh’s feedback while retaining the
original filters, map, county metrics and trend, sortable table, CSV download,
and countywide demographics.

| Date | Work completed | Evidence |
| --- | --- | --- |
| Dec. 5 | Reworked the coverage card. It shows a complete statewide share when the data supports one, or a weighted share for the counties with usable counts and denominators. Added side-by-side language counts, county shares, and monthly trends. Replaced codes such as `ai_an` and `age_00_18` with American Indian / Alaska Native and 0–18. | `33646c5` |
| Dec. 5 | Made the county map clickable. Selecting a county updates the dropdown, outline, county metrics, and trend together. Verified Orange County and the missing-count case in Alpine. | `3b12526` |
| Dec. 5 | Deployed the revised dashboard as a separate Streamlit app using Shawn’s public GitHub fork. Verified the revised controls and values at the new URL. | [Live dashboard](https://dso576-medi-cal-language-access.streamlit.app/) |
| Dec. 6 | Added and ran the PORTS skill. Recalculated the reporting-county share from the bundled CSV and added **Coverage details** to name excluded counties and explain why. Retained the weighted share because averaging county percentages would give each county equal weight. | `40bd3e8`, [skill](../.agents/skills/verify-medi-cal-coverage/SKILL.md), [evidence](ports-verification.md), [response-letter section](ports-response-letter.md) |
| Dec. 6 | Applied browser feedback. County ranks display as integers, the three county metric cards match in size, the comparison field names the selected primary language, the trend caption explains how to change it, and both demographic charts match in width and height. Verified the changes on the public app. | `2e387d2`, `af8d32a` |
| Dec. 6 | Brought the fork’s dashboard work and Dev Container configuration together with the original branch’s data notebook and manual test reports. | `fb8234e`, `fe5dde5`, `dfe6434`, `922978f` |

## Verification

- September 2026, Spanish: **26.7%** across **56 of 58 counties**
  (3,505,796 ÷ 13,130,544). The app names Alpine and Mono as excluded.
- September 2026, Unknown: **0 of 58 counties** contribute, so the share
  is unavailable.
- May 2022, Spanish, Alpine: the count remains **12** while the county share is
  unavailable because the county total is incomplete.
- The automated suite passed all **37 tests**. The team also recorded
  [manual dashboard checks](../Phase_5_testing.md),
  [functional tests](../phase5_hsin_functional_testing.md), and
  [data verification](../final_data_verification.ipynb).

To reproduce the PORTS calculation and run the automated tests from the repo
root:

```bash
python .agents/skills/verify-medi-cal-coverage/scripts/check_coverage.py
python -m unittest discover -s tests -v
```
