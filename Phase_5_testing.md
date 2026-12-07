# Phase 5 Manual Dashboard Testing

**Tester:** Jonathan Guo

## Test 1: Race and Ethnicity Labels

**Testing steps:**

1. Scroll to the **Race and ethnicity** section of the dashboard.
2. Review the displayed race and ethnicity categories.

**Expected result:**  
All race and ethnicity categories are consistent with the dataset and use clear, recognizable names rather than raw dataset codes.

**Actual result:**  
The dashboard correctly displays **American Indian / Alaska Native** instead of the raw code `ai_an`. Other categories, including Asian and White, are also displayed correctly.

**Status:** Pass

## Test 2: Filter Consistency During County Navigation

**Testing steps:**

1. Select **September 2026** as the eligibility month.
2. Select **Spanish** as the primary language.
3. Select **Los Angeles County**.
4. Click **Orange County** on the interactive map.
5. Review the selected county, month, language, tables, and charts.

**Expected result:**  
The tables and charts update to show Orange County's information, and Orange County becomes the selected county. The selected month and language remain unchanged.

**Actual result:**  
The tables and charts automatically updated to reflect Orange County's data. The selected month remained September 2026, and the selected language remained Spanish.

**Status:** Pass

## Test 3: Interactive Map Hover Functionality

**Testing steps:**

1. Select **September 2026** as the eligibility month.
2. Select **Spanish** as the primary language.
3. Select **Los Angeles County**.
4. Hover over other California counties on the interactive map without clicking them.

**Expected result:**  
Hovering over a county displays its relevant information in a tooltip, allowing users to preview county-level information without changing the selected county, month, or language.

**Actual result:**  
Hovering over counties displayed a tooltip containing the county name, language count, county total, and language share. The selected county, month, and language remained unchanged, allowing county comparisons without interrupting the current analysis.

**Status:** Pass

## Usability Observation

The updated race and ethnicity labels improve readability by replacing raw dataset codes with recognizable demographic names. The interactive map provides a more coherent workflow by allowing users to switch between counties without reselecting their preferred month and language. The hover functionality also allows users to preview county-level statistics without interrupting their current analysis or changing existing selections. No major usability issues were identified during these three manual tests.

## Verification Scope

These manual tests cover:

- Readability of race and ethnicity labels
- Filter consistency during county navigation
- Interactive map hover functionality

All tests within this assigned scope passed and behaved as expected on the live dashboard. Independent verification of the underlying numerical calculations and exhaustive testing of every county, month, and language combination were outside the scope of these manual tests.
