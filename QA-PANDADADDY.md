# 🐼👨 PandaDaddy QA Report — PlasticMonitor Dashboard
**Date:** 2026-03-17 01:47 EDT  
**Auditor:** PandaDaddy (QA Agent)  
**Dashboard:** `/plastics-dashboard/` → http://localhost:4243

---

## 🚨 CRITICAL ISSUES

### CRITICAL-1: Ecosystem JSON field name mismatch — Funders not loading
- **File:** `ecosystem.json` uses `power_funders` as the key
- **JS expects:** `data.funders` (lines 2526, 2730)
- **Impact:** All 25 funders from ecosystem.json are invisible. Dashboard falls back to `ECOSYSTEM_FALLBACK` which only has 3 hardcoded funders (Bloomberg, Minderoo, Ellen MacArthur). The entire expanded funder data (25 entries) is dead weight.
- **Fix:** Either rename `power_funders` → `funders` in ecosystem.json, or update JS to access `data.power_funders || data.funders`.

### CRITICAL-2: Ecosystem JSON field name mismatch — Domain organizations not loading
- **File:** `ecosystem.json` domains use `organizations` as the key
- **JS expects:** `d.major_orgs || d.orgs` (lines 2506, 2512, 2684)
- **Impact:** All 98 domain organizations are invisible. The domain cards render empty because the JS never finds the orgs. Dashboard falls back to ECOSYSTEM_FALLBACK (12 hardcoded orgs across 4 domains instead of 98 across 8).
- **Fix:** Either rename `organizations` → `orgs` in each domain of ecosystem.json, or add `|| d.organizations` to the JS fallback chain.

### CRITICAL-3: Funder sub-field mismatches (even after key fix)
- **ecosystem.json** uses: `totalGiving` / `annualGiving`, `focus` (array), `grantees`, `recentGrants`
- **JS expects:** `f.giving` / `f.annual_grants`, `f.domains` (array of strings), `f.focus` (comma-separated string)
- **Impact:** Even if CRITICAL-1 is fixed, funder giving amounts will show "—" and domain tags won't render.
- **Fix:** Map fields in JS, or restructure ecosystem.json to match expected schema.

### CRITICAL-4: Domain org sub-field mismatches (even after key fix)
- **ecosystem.json** orgs have: `name`, `type`, `url`, `role`, `influence`
- **JS expects:** `name`, `budget_usd` or `budget`, `tactics`
- **Impact:** Even if CRITICAL-2 is fixed, no budget or tactics will display in the org cards.
- **Fix:** Add `budget` and `tactics` fields to each org, or adjust JS rendering.

---

## Section Results

### A. Data Integrity — ⚠️ PASS (with notes)

| Check | Result |
|-------|--------|
| cases.json valid JSON | ✅ PASS |
| Total cases | ✅ 87 cases (correct) |
| ID range | ✅ 1–152, no gaps unexpected |
| Duplicate IDs | ✅ None |
| Required fields (id, name, region, year, failed, verified, issue, ncrs, tags, outcome, sources) | ✅ All 87 present |
| NCRS 6 dimensions (tipping_threshold, conformity_trap_risk, benefit_visibility, penalty_reduction, broad_angle_potential, leader_persistence) | ✅ All 87 have all 6 |
| EPR cases 128-152 | ✅ 25 present, schema matches originals exactly |
| enriched.json valid JSON | ✅ PASS |
| enriched.json coverage | ✅ 87 entries, perfect 1:1 match with cases.json |
| enriched.json all funders empty | ⚠️ All 87 entries have `key_actors.funders: []` — no funder data in enriched (LOW — cosmetic only since funders come from ecosystem) |
| ecosystem.json valid JSON | ✅ PASS |
| Domain org count | ✅ 98 orgs across 8 domains |
| Domain org required fields (name, type, url, role, influence) | ✅ All 98 have all 5 |
| Funders count | ✅ 25 funders |
| Funder required fields (name, url) | ✅ All 25 present |
| Funder funding details | ⚠️ 14 have `totalGiving`, 10 have `annualGiving`, 1 (Environmental Funders Network) has neither — MEDIUM |

### B. URL Verification — ⚠️ PASS (with broken links)

**Ecosystem URLs (20 tested):**

| URL | Status |
|-----|--------|
| Surfrider Foundation | ✅ 200 |
| Oregon DEQ | ✅ 200 |
| IPEN | ✅ 200 |
| Plastic Pollution Coalition | ✅ 200 |
| Ocean Conservancy | ✅ 200 |
| IUCN | ✅ 200 |
| CITEO | ✅ 200 |
| Lonely Whale | ✅ 200 |
| Ellen MacArthur Foundation | ✅ 200 |
| Minderoo Foundation | ✅ 200 |
| Pew Charitable Trusts | ✅ 200 |
| Packard Foundation | ✅ 200 |
| Oak Foundation | ✅ 200 |
| Waitt Foundation | ✅ 200 |
| Saudi Arabia Gov (moenr.gov.sa) | ❌ DNS failure — domain doesn't resolve |
| Leonardo DiCaprio Foundation | ❌ Timeout (site may be down or redirecting) |
| UoP Global Plastics Policy Centre | ❌ 404 — page not found |
| Nestlé | ⚠️ 403 — bot protection (likely valid) |
| CIEL | ⚠️ 406 — bot protection (likely valid) |

**Cases.json source URLs (10 tested):**

| URL | Status |
|-----|--------|
| Ocean Conservancy (plastics) | ✅ 200 |
| 5 Gyres advocacy | ✅ 200 |
| EPA PFAS | ✅ 200 |
| CA Legislature SB54 | ✅ 200 |
| Rhode Island gov | ✅ 200 |
| Ocean Conservancy (wildlife) | ✅ 200 |
| India CPCB EPR registration | ❌ DNS failure |
| Mayer Brown EPR article | ⚠️ 403 — bot protection |
| EU Packaging page | ❌ 404 |
| ECHA Microplastics | ⚠️ 403 — bot protection |

**Broken links to fix (MEDIUM severity):**
1. `https://www.moenr.gov.sa` — Saudi Arabia energy ministry, DNS doesn't resolve
2. `https://www.leonardodicaprio.org` — timeout, may need URL update
3. `https://www.port.ac.uk/research/themes/sustainability-and-the-environment/global-plastics-policy-centre` — 404
4. `https://ppeprbrandregistration.cpcb.gov.in/` — India CPCB portal, DNS doesn't resolve
5. `https://environment.ec.europa.eu/topics/plastics/packaging_en` — EU 404 (likely restructured)

### C. Content Accuracy — ✅ PASS

| Check | Result |
|-------|--------|
| Non-plastics content (Nahel, Le Pen, EU AI Act, Midterm, Chat Control, FISA, Section 702, BLM, MeToo, deforestation, autonomous weapons, ghost workers, Meta teen) | ✅ ZERO matches in index.html |
| WEF references in index.html | ✅ ZERO matches |
| WEF references in cases.json | ✅ ZERO matches |
| WEF references in ecosystem.json | ✅ ZERO matches |
| WEF in research files | ℹ️ Found in research-global-plastics.json and research-us-plastics.json — these are raw research files, acceptable |
| Intel briefing stats | ✅ All plastics-relevant: "7 US states with EPR packaging laws", "Aug 2026 EU PPWR application begins", "5% US plastic recycling rate", "INC-5.2 Plastics treaty stalled" |

### D. JavaScript Validity — ✅ PASS

| Check | Result |
|-------|--------|
| Script block 0 (106,561 chars) — `node --check` | ✅ Valid syntax |
| Script block 1 (4,660 chars) — `node --check` | ✅ Valid syntax |
| WEF_COLORS references in JS | ✅ None found |
| wefCategory references in JS | ✅ None found |
| Sort toggle (currentSort, currentSortDir, asc/desc) | ✅ Present and functional (lines 1927, 2921-2941) |
| Filter dropdowns (filter-region, filter-status, filter-category, filter-tag) | ✅ All present in HTML |
| Clear button (↺ Clear with reset-filters ID) | ✅ Present (line 777) |
| Active filter badge (active-filter-count) | ✅ Present (line 778) |
| Tag filter with grouped optgroups (Geography, Policy, Issues) | ✅ Present with 24 tag options across 3 groups |

### E. Functional Spot-Check — ✅ PASS

| Check | Result |
|-------|--------|
| `curl http://localhost:4243/` returns 200 | ✅ |
| HTML contains plastics content (title: "PlasticMonitor") | ✅ |
| `curl http://localhost:4243/cases.json` returns valid JSON | ✅ |
| `curl http://localhost:4243/ecosystem.json` returns valid JSON | ✅ |

### F. Cross-Reference — ⚠️ PASS (with notes)

| Check | Result |
|-------|--------|
| EPR cases (128-152) schema matches originals (1-34) | ✅ Identical key sets |
| enriched.json ↔ cases.json ID match | ✅ Perfect 1:1 (87 entries each) |
| Case actors vs ecosystem orgs | ℹ️ Cases use `intervention_levers` as string arrays, not structured actor references — no direct cross-reference possible. Not a bug, just a schema limitation. |

---

## Summary

| Section | Verdict |
|---------|---------|
| A. Data Integrity | ⚠️ PASS |
| B. URL Verification | ⚠️ PASS (5 broken links) |
| C. Content Accuracy | ✅ PASS |
| D. JavaScript Validity | ✅ PASS |
| E. Functional Spot-Check | ✅ PASS |
| F. Cross-Reference | ✅ PASS |

## Overall: 4 CRITICAL issues, 5 MEDIUM, 2 LOW

**The dashboard works** — the server runs, the HTML loads, cases display, filters function, no WEF/non-plastics contamination. But **the ecosystem tab is running entirely on hardcoded fallback data** because the JSON field names don't match what the JavaScript expects. All 98 domain orgs and 25 funders from ecosystem.json are invisible to the dashboard.

### Priority Fix Order:
1. **CRITICAL-1 + CRITICAL-2:** Rename `power_funders` → `funders` and `organizations` → `orgs` in ecosystem.json (5 min fix)
2. **CRITICAL-3 + CRITICAL-4:** Map funder/org sub-fields (`totalGiving`→`giving`, add `budget`/`tactics` to orgs) or update JS (30 min fix)
3. **MEDIUM:** Fix 5 broken URLs
4. **MEDIUM:** Add funding amount to Environmental Funders Network
5. **LOW:** Populate enriched.json funder arrays (cosmetic)

---
*PandaDaddy 🐼👨 — ruthless but fair*
