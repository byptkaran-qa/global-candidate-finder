# Global Candidate Finder: API Source Matrix

Checked 15 Dec 2026. CORS was tested from a `file://` page (origin `null`). Limits were read from the response headers and each API's documentation.

## Sources used

| | GitHub REST | Stack Exchange 2.3 | OpenAlex | ORCID Public API |
|---|---|---|---|---|
| Docs | https://docs.github.com/en/rest | https://api.stackexchange.com/docs | https://docs.openalex.org/ | https://info.orcid.org/documentation/integration-guide/ |
| Genuinely free | Yes | Yes | Yes (keyless daily budget) | Yes |
| Credit card | No | No | No | No |
| Registration / API key | No. Optional personal token pasted by the recruiter (memory only) | No (used without a key) | No (used without a key) | No (anonymous read) |
| Browser CORS | `Access-Control-Allow-Origin: *` | `*` | `*` | `*` |
| Rate limit (no key) | Search: 10/min. Other calls: 60/hour per IP. **With a personal token: 30/min and 5,000/hour** | 300/day per IP. Burst throttling (HTTP 400, error 502). Must honour `backoff` | $0.10/day per network, shared (≈100 searches in this app). 10 requests/s | Not published. ToS forbids heavy polling |
| Country search | Free-text `location:` qualifier | None. The app matches the profile's location text | `last_known_institutions.country_code` | None. The app matches address or employer country |
| Candidate names | Yes (name or login) | Display name | Yes | Yes |
| Role information | Bio (free text), company | "About me" (free text) | Research topics, institution | Employment role title and organisation |
| Experience | No | No | No | **Yes**: employment start/end dates (self-asserted unless added by an organisation) |
| Public contact | Email only if made public; website; X/Twitter | Website; links in "about me" | None (ORCID link) | Email only if made public; researcher URLs |
| Phone | No | No | No | No |
| Licence / reuse | GitHub ToS. Public profile data. No bulk scraping | Content CC BY-SA, with attribution | Data CC0 | Public data CC0. **API: non-commercial only** ("may not use … in connection with any revenue-generating product or service") |
| Used in | IT. Non-IT for Business Analyst and Project Manager only | IT: Stack Overflow top answerers per tag. Non-IT: PM, Workplace, Money and Operations Research communities | IT and Non-IT | IT and Non-IT. **Off by default** (opt-in checkbox with the ToS warning) |

## How each source is queried

- **GitHub**
  - Calls `search/users?q=<role word> OR <synonym> OR <synonym> in:bio language:"<lang>" location:"<country>" location:"<alias>" location:"<city>" …`. It returns 10 per page, or 20 with a token.
  - GitHub combines several `location:` filters, and words joined with `OR`, as "any of". So one search covers the country, its other names and its major cities. For example, India also covers Bengaluru, Mumbai, Delhi, Hyderabad, Chennai and Pune.
  - The query stays within GitHub's limits: at most 5 operators and 256 characters.
  - Measured on 15 Dec 2026: India + Java went from 5,245 to 12,192 matches.
  - **Non-IT roles (since 17 Dec 2026):** GitHub is also searched for HR, recruiting, finance, sales, marketing, operations, support, admin, supply chain and procurement roles. Only exact job phrases are used (for example `"talent acquisition"`, `"finance manager"`), never broad words such as "logistics" or "sourcer" that match developers. No programming-language filter is added.
  - It then makes one `/users/{login}` call per hit, while the hourly quota lasts. Hits it cannot load are still listed, with only the facts the search guaranteed, each marked *Inferred*.
  - "Load full profile" and "Load repos & links" on a card fetch more on demand: `/users/{login}`, `/repos` and `/social_accounts`.
- **Stack Exchange**
  - **IT:** calls `/tags/{tag}/top-answerers/all_time` for up to 2 skill tags, then one batched `/users/{ids}` call. A public filter, `!SyjNqbwGU2NWZ1y5pj`, adds `about_me`. It is not a key.
  - **Non-IT:** calls `/users?sort=reputation` on the role's community. A user is kept **only** if their own profile text mentions the role or a skill.
  - The app waits at least 350 ms between calls and honours `backoff`.
- **OpenAlex**
  - `/topics?search=<role research area>` returns the top 3 topics.
  - `/authors?filter=topics.id:…,last_known_institutions.country_code:XX&sort=cited_by_count:desc` returns 15 per page.
  - Every result is a *published researcher*, labelled that way.
- **ORCID**
  - `expanded-search?q=text:"<role>" OR keyword:"<skill>"` returns 10 per page.
  - Each record then needs `/{id}/person` and `/{id}/activities`.
  - Experience is the total of employment periods, with overlaps counted once. It includes all roles in the record.

## Evaluated and not used

| Source | Reason |
|---|---|
| Crossref | Free, with CORS. But it only has author *names* on publications: no person profiles, location or contact. It cannot identify a candidate reliably. |
| LinkedIn, Indeed, Naukri, Glassdoor | No free public people-search API. Scraping breaks their terms. |
| People-data APIs (Apollo, PDL, Hunter, Proxycurl, etc.) | Paid or credit-based, need secret keys, and some guess emails. All excluded. |
| GitHub token built into the file | It would be exposed to everyone who receives the file. Instead, each recruiter can paste their **own** token at run time. It stays in memory only and is sent only to api.github.com. |
| OpenAlex free key | Free, but it needs an account per user and would be stored in the file. Keyless budget used instead. |

## Known limitations

- No free source publishes phone numbers. Phone is always "Not publicly available".
- Experience comes only from ORCID, and only when ORCID is switched on. Everyone else appears under "Experience not publicly available". These candidates earn no experience points and are never counted as in range.
- Country matching on GitHub and Stack Exchange relies on free-text locations:
  - "Pune, India" and "Bengaluru" are recognised. A city list maps common cities to countries; those matches are marked *Inferred*.
  - "Remote", "Earth" or an empty location can't be placed. These profiles are hidden when a country is selected.
  - GitHub's `location:` filter matches text only. The app adds major cities and regions to reduce misses, but smaller towns not on the list can still be missed.
- Non-IT coverage is still thinner than IT. Results come from GitHub members whose bio names the job (often tech recruiters, finance and sales people at tech companies), community members, and researchers in the field.
- OpenAlex results are academics, not necessarily practitioners. Candidates found only through OpenAlex carry a **Researcher** tag.
- Without keys, everyone on the same network shares the limits (an office NAT, for example). If several recruiters search at once, they hit the limits sooner.
