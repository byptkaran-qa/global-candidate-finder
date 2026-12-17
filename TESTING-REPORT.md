# Global Candidate Finder: Testing Report

- **Build tested:** `global-candidate-finder.html`, as delivered
- **Date:** 15 Dec 2026, against the **live** public APIs (no mocks, except where a failure was deliberately simulated)
- **How:** an automated browser (Playwright with Chrome) opened the file from `file://` with no server, filled in the forms, clicked through the UI and read the results.
- **Final run:** 42 of 43 checks passed. The one failure is explained at the end.

Counts below are real API results at test time and will change as the public data changes. Candidate names are not listed in this report.

## 1. Live search combinations from the brief

"Shown" = candidates displayed after merging, relevance and country filtering. "Exp. unknown" = listed in the separate *Experience not publicly available* group.

| # | Tab | Country + Role + Skills + Experience | GitHub | Stack Exchange | OpenAlex | Shown (in range + exp. unknown) |
|---|---|---|---|---|---|---|
| 1 | IT | India + Java Developer + Java, Spring Boot + 3–5 | 10 (5,244 matched) | 40 read | 15 | 0 + 10 |
| 2 | IT | USA + Python Developer + Python, Django + Any | 10 (794 matched) | 37 read | 15 | 19 (no experience filter) |
| 3 | IT | Germany + QA Engineer + Selenium, Java + 1–2 | 10 (81 matched) | 40 read | 15 | 0 + 13 |
| 4 | IT | UK + Data Engineer + SQL, Python + 6–10 | 10 (98 matched; 1 hit GitHub's hourly limit) | 40 read | 15 | 0 + 22 |
| 5 | Non-IT | India + HR Manager + Recruitment + 6–10 | skipped (not relevant) | 100 read, 6 mention role/skill | 15 | 0 + 12 |
| 6 | Non-IT | USA + Business Analyst + SQL, Excel + 3–5 | 10 (155 matched) | 100 read, 12 mention role/skill | 15 | 0 + 22 |
| 7 | Non-IT | UK + Accountant + Finance + Any | skipped (not relevant) | 100 read, 7 mention role/skill | 15 | 14 |
| 8 | Non-IT | Australia + Project Manager + Agile + 10+ | 10 (90 matched; 2 hit the hourly limit) | 100 read, 47 mention role/skill | 15 | 0 + 19 |
| 9 | Non-IT | #5 again with **ORCID on** | skipped | 6 | 15 | ORCID read 10 records: 0 in range + 12 unknown |
| 10 | IT | All Countries + Software Engineer + Java + 3–5, **ORCID only** | – | – | – | ORCID read 10 records: **4 in range** + 0 unknown |

What this shows:
- With ORCID off, no source publishes experience. Every candidate in an experience-filtered search goes to the "Experience not publicly available" group, and none is counted as a match (rows 1, 3–6, 8).
- With ORCID on, experience comes from real employment dates. 4 candidates were in range in row 10; candidates outside the range were hidden, with a notice saying how many.
- Candidates whose country is not shown publicly are hidden when a country is selected, with a notice giving the count. Unknown is never treated as a match.
- Many raw Stack Overflow top answerers are dropped for a country search because their public location is elsewhere or empty.
- Non-IT coverage is honest but thin. It comes mainly from researchers in the field and community members whose own profile names the role.

## 2. Functional and edge-case checks

| Check | Result |
|---|---|
| Opens from `file://` with no server; title correct | Pass |
| Country list complete (249 ISO countries + All Countries) | Pass |
| Missing criteria (no role and no skills) → clear error | Pass |
| Unknown country ("Narnia") → error, "USA" / "UK" aliases accepted | Pass |
| Invalid input (`<script>` in role) rejected | Pass |
| Comma-separated skills become chips; × removes a chip | Pass (bug found and fixed during testing: the × click was lost on blur) |
| ORCID toggle shows the non-commercial warning; Clear resets it | Pass |
| IT role typed in the Non-IT tab → hint to use the IT tab | Pass |
| Contact details expand/collapse; "Why this score" lists factors | Pass |
| View Profile opens the original source URL | Pass |
| Load more → next page from each source (62 → 87 raw results) | Pass |
| IT and Non-IT tabs keep separate results | Pass |
| Clear empties results and disables Export | Pass |
| No-results search → clear message | Pass |
| Every card shows its source; phone is never filled in | Pass |
| Duplicate profiles merged when they share a GitHub login, ORCID iD, SE account or website | Pass (unit check) |
| Country read from free text: "Pune, India", "Bengaluru", "Reading, United Kingdom", "Papua New Guinea", "New Jersey" (not Jersey), "Indiana" (not India), "Berlin", "SF, USA", "London, UK" | Pass |
| `javascript:` and relative links rejected; bare domains get https:// | Pass |
| ORCID experience: overlapping jobs counted once (2010–15 + 2013–18 = 8 years) | Pass |

## 3. Failures, limits and resilience

| Scenario | How tested | Result |
|---|---|---|
| One API unavailable | OpenAlex blocked in the browser | OpenAlex shown as **failed** with the reason; Stack Exchange results still displayed |
| Request timeout | Stack Exchange made to never answer | Shown as "Timed out after 15s"; page stays usable |
| GitHub rate limit | Real 403 limit response simulated | "GitHub rate limit reached… Try again after <time>" |
| GitHub hourly limit during real use | Occurred naturally in the live runs | Profiles GitHub could not load still appear, with only facts its search confirmed (marked Inferred) and a "Load full profile" button |
| GitHub 10 searches/minute | Occurred naturally | The app pauses itself and shows the seconds to wait |
| Stack Exchange throttling | Occurred naturally after repeated full test runs | The API's own reason is shown. Requests are now spaced at least 350 ms apart. It recovered within about 10 minutes |

## 4. CSV export

- The 17 columns are in the order the brief specifies.
- The file starts with a UTF-8 BOM and opens correctly in Excel.
- Every displayed row is exported: 19 of 19 in the test.
- Quoting is correct for commas, quotes and line breaks. Empty fields stay empty. Accented and Chinese characters are kept.
- Formula injection is blocked: cells starting with `= + - @` get a leading apostrophe.
- The file name describes the search, e.g. `candidates_IT_Python-Developer_United-States_20261215-0802.csv`.

## 5. Mobile, security and static checks

- **375 px wide (phone):** no horizontal scrolling. Filters stack in one column and stats show two per row.
- **Keys:** the file contains no API keys or tokens.
- **No HTML injection:**
  - API data is never inserted with `innerHTML`; all text is set with `textContent`.
  - "About me" HTML is converted to text with `DOMParser`, which never runs scripts.
- **Network lock-down:** a Content-Security-Policy allows calls only to the four APIs.
- **No storage:** nothing goes to localStorage or cookies; results are kept in memory only.

## 5a. Optional GitHub token (16/16 passed)

| Check | Result |
|---|---|
| Panel shows instructions; input is a password field | Pass |
| Badly formatted value rejected before any network call | Pass |
| **Live:** GitHub rejects a well-formed fake token (401) and it is not activated | Pass |
| Accepted token (GitHub's check simulated, since no real token was used in testing) shows "Active: 5,000 profile reads/hour"; input box emptied | Pass |
| Token sent as `Authorization` **only** to api.github.com: never to Stack Exchange, OpenAlex or ORCID | Pass |
| Token rejected during a search → clear GitHub message; other sources still return results | Pass |
| Token not found in page HTML, localStorage, sessionStorage or cookies | Pass |
| Remove token → status reset; next search sends no Authorization header; GitHub works without it | Pass |
| No JavaScript errors; no horizontal overflow at 375 px | Pass |

Not tested: a real, valid token. None was available, and we did not use anyone's credentials. GitHub's real check is the same `/rate_limit` call that correctly rejected the fake token.

## 5b. Version 2 features (15 Dec 2026)

**Feature suite: 43 of 43 passed.** It uses fixed sample profiles inside the test only, never in the app. The samples include commas, quotes, line breaks, Chinese and German names, and a value starting with `=`.

| Area | Checks | Result |
|---|---|---|
| Wider GitHub search | Synonyms joined with OR; country, aliases and cities as locations; query ≤ 256 chars; city-only locations (Bengaluru, Mumbai) recognised; "Remote" excluded; status lists locations and bio words | Pass |
| Free usage left | GitHub profile reads, GitHub searches, Stack Exchange and OpenAlex figures shown from the real response headers | Pass |
| Sort | Name A–Z, most public contacts, source, relevance | Pass |
| Filters | Has email (2), Has LinkedIn (1), Has website (2), Source (3/1/1); hidden-count notice; "no match" message; dashboard follows the filters | Pass |
| Copy | Email and profile link copied; confirmation shown | Pass |
| Shortlist | Add and remove; count; notes on cards and in the table; survives a new search and Clear; "Load more" hidden and "Clear shortlist" shown only in shortlist view; Clear shortlist asks first | Pass |
| Table layout | Rows, star, Note column; scrolls inside its box on a 375 px phone | Pass |
| Exports | Shortlist CSV with Recruiter Note and Shortlisted At; Excel for shortlist and results | Pass |
| Unload warning | Browser warns before reload or close when a shortlist exists | Pass |
| Remember token | Password box appears; short password refused; ciphertext only in storage (no token, no password); input emptied; locked after reload; wrong password refused; right password unlocks; token sent to GitHub only; 20 per page with token; Remove keeps saved copy; Forget deletes it | Pass |

**Excel check with openpyxl, a real spreadsheet library:**
- The file is a valid ZIP.
- Sheet name is "Candidates" or "Shortlist", the header row is navy and bold, and the first row is frozen with filters on.
- Scores are stored as numbers, and Unicode names are kept.
- **0 cells are formulas:** the `=1+1…` sample value is stored as text.

**Bug found and fixed:** "Clear shortlist" and "Load more" could appear when they should be hidden. This also explained "Load more" appearing with no results earlier. A global `[hidden]` rule fixes it, and tests now check what is actually visible.

**Live regression with the new search:** the 8 brief combinations were re-run against the live APIs, and GitHub matches rose sharply.

| Search | Before | Now |
|---|---|---|
| India · Java Developer | 5,244 | 12,192 |
| USA · Python Developer | 794 | 3,815 |
| Germany · QA Engineer | 81 | 137 |
| UK · Data Engineer | 98 | 443 |
| USA · Business Analyst | 155 | 675 |
| Australia · Project Manager | 90 | 167 |

The live suite passed 41 of 43. Its "no keys in file" check flagged the token-handling code (`"Bearer " + githubToken`) and the "ghp_…" hint text, not a token. A strict scan for real token values found 0. The other failure is the console message from the OpenAlex outage the test causes on purpose. The token suite passed 16 of 16.

## 6. The one failing check

"No console errors" failed because the browser logged three **network** messages:
- One came from the OpenAlex outage that the test triggers on purpose.
- Two came from GitHub's *secondary* rate limit. It sends its refusal without CORS headers, so the browser reports it as a CORS error. The app handled it: those profiles appeared as minimal records.

There were no JavaScript errors. Browsers always log these network messages, and a page cannot suppress them.

## 7. Not covered by automated tests

- Real Excel opening the CSV was not automated. The bytes were checked: BOM, quoting and column count.
- Safari and Firefox were not run. Only standard APIs are used: fetch, AbortController, structuredClone, DOMParser, Blob.
- Results quality depends on live public data, which changes over time.

## 7. Version 3 (17 Dec 2026): Non-IT GitHub search, Researcher tag, allowance label

**Live Non-IT searches, before and after** (same searches, live APIs, no token):

| Search | Before: candidates | After: candidates | GitHub matches now |
|---|---|---|---|
| India + HR Manager | 12 | 22 | 93 |
| USA + Accountant | 15 | 25 | 165 |
| UK + Sales Manager | 10 | 20 | 36 |

- **Relevance check (India + Recruiter):** 8 of the 10 GitHub results name a recruiter or talent acquisition job in their bio; the other 2 have no bio text loaded. An earlier draft used the word "sourcer", which matched "open sourcer" developers; it was replaced with "talent acquisition".
- **Researcher tag:** shown only on candidates found solely through OpenAlex (live: 12, 15 and 10 tagged in the three searches above).
- **OpenAlex usage:** shown as a percentage of the free daily allowance, with no dollar sign.

**Automated suites:** feature tests 47/47 pass (4 new: no dollar sign, Researcher tag, Non-IT GitHub phrases, no language filter for Non-IT). Token security tests 16/16 pass. No JavaScript errors; no overflow at 375 px.

**Research topic fix (found during the final live check):** OpenAlex was given the word "recruitment" for Recruiter and Talent Acquisition, which matched clinical-trial and muscle research. Five Non-IT roles now use topic words that were each checked against OpenAlex: Recruiter and Talent Acquisition use "employee recruitment", Business Development uses "entrepreneurship", Administration uses "workplace management" and Business Analyst uses "business process modeling". Live India + Talent Acquisition Specialist went from 12 to 20 candidates, with HR research topics. Feature tests still 47/47.
