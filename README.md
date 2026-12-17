# Global Candidate Finder: Recruiter Guide

Find public professional profiles worldwide using free public APIs: GitHub, Stack Exchange, OpenAlex and, optionally, ORCID.

- **Open the app:** https://byptkaran-qa.github.io/global-candidate-finder/
- **User manual (Word, with screenshots):** [Global-Candidate-Finder-User-Manual.docx](https://github.com/byptkaran-qa/global-candidate-finder/raw/main/Global-Candidate-Finder-User-Manual.docx)

## Open it

1. Open https://byptkaran-qa.github.io/global-candidate-finder/ in your browser. This always gives you the latest version.
2. Or copy `global-candidate-finder.html` to your computer (email, Teams or a shared drive) and double-click it to open it in Chrome, Edge or Firefox. There's nothing to install, no login and no server.
3. You need internet access. Searches go directly from your browser to the public APIs.

## Search

1. Choose **IT Candidates** or **Non-IT Candidates**. Each tab keeps its own search and results.
2. Fill in the filters:
   - **Country:** start typing and pick from the list. Leave it empty for *All Countries*. "USA" and "UK" work too. On GitHub, the search also covers the country's other names and its major cities (e.g. India also covers Bengaluru, Pune and Mumbai).
   - **Job role:** pick a suggestion or type any title. Synonyms are matched automatically (e.g. Java Developer also finds "Spring Boot" and "J2EE" profiles).
   - **Skills:** type a skill and press Enter or a comma. Click × to remove one.
   - **Experience:** see "About experience" below.
3. **Sources:** GitHub, Stack Exchange and OpenAlex are on by default. ORCID is off (see below).
4. Click **Search**. Results appear as each source answers, and the status bar shows each source as OK, failed (with the reason) or skipped.
5. **Load more results** fetches the next page from every source that has more.
6. **Export CSV** or **Export Excel** downloads exactly what is on screen, after your sort and filters. Both have 17 columns. The Excel file has a navy header row that stays in place and filter arrows on every column.
7. **Clear** resets the search. Your shortlist is kept.

## Work with the results

- **Sort by:** Relevance, Name A–Z, Most public contacts, or Source.
- **Source / Has email / Has LinkedIn / Has website:** show only the candidates you can act on. A notice says how many are hidden.
- **Cards / Table:** the table is a compact list for scanning many candidates. On a phone it scrolls sideways.
- **Copy:** copies an email address or profile link with one click.
- **★ Shortlist:**
  - Click ☆ on any candidate to shortlist them, and type a note on the card or in the table.
  - **★ Shortlist (n)** shows only your shortlist. It is kept when you run new searches, so you can build one list from several searches.
  - Exporting from the shortlist view includes **Recruiter Note** and **Shortlisted At** columns.
  - The shortlist lives only in the open page. The browser warns you before you close or reload with a shortlist, so export it to keep it.
- **Free usage left:** under the source status, shows what is left of each free limit. Examples: "GitHub profile reads 41 / 60 (resets 15:30)", "Stack Exchange 250 / 300 today". The number turns orange when low and red at zero.

## Read a candidate card

- **Badges** show where each value came from:
  - **Verified:** confirmed by the source, e.g. the GitHub account itself.
  - **Public:** the person published it.
  - **Inferred:** worked out from their public activity, e.g. a skill from repository languages or answer tags.
  - **N/A:** not publicly available.
- **Skills:** a solid chip is publicly listed; a dashed chip is inferred. A bold outline means it matches your search.
- **Relevance score:** how well the public data matches *your search terms*. Open "Why this score" to see each factor. It does **not** measure quality, suitability, or whether someone is looking for a job. Unknown information earns no points.
- **Contact details:** only what the person published. Nothing is guessed. No free source provides phone numbers.
- **View Profile:** opens the original public profile, which is the source of truth.
- **Researcher tag:** the person was found only through academic publications (OpenAlex). They are a researcher in the field and may not work in an industry role.
- **Load full profile / Load repos & links (GitHub):** fetches more public details for that one person when needed. This saves GitHub's hourly limit.

## Optional: GitHub token (more GitHub results)

Without a token, GitHub allows 60 profile reads per hour and 10 searches per minute, shared by your whole network. With your own token: **5,000 reads per hour and 30 searches per minute**. A token only shows public data.

1. Open the **GitHub token (optional)** panel at the top and follow the link to GitHub.
2. Create a **fine-grained token**: short expiry (e.g. 30 days), *Public repositories*, and **no permissions**.
3. Paste it and select **Use token**. GitHub checks it, and the panel shows "Active: 5,000 profile reads/hour".
4. *Optional:* tick **Remember on this computer** and choose a password of 8 or more characters. Next time, open the panel and select **Unlock saved token** with that password. **Forget saved token** deletes it.

How your token is protected:
- **Not saved by default:** it is kept only in this tab's memory, never in the HTML file, cookies or any export. Closing or reloading the tab forgets it.
- **If you choose Remember:**
  - It is saved **encrypted (AES-256)** with a key made from your password (PBKDF2, 600,000 rounds). The password itself is never stored.
  - Anyone who copies the saved data gets only unreadable text. A wrong password is refused.
  - It stays locked after every reload until you unlock it again.
- **Sent only to GitHub:** it goes to `api.github.com` in the request header, never in a web address. The page's security policy blocks calls to any other site.
- **Hidden:** the box hides what you type and empties once the token is accepted. Password managers are asked not to save it.
- **Little risk if exposed:** with no permissions, the token can only read public data. You can revoke it at any time in GitHub → Settings → Developer settings.

Don't share your token, don't paste it into chats or emails, and don't edit it into the HTML file. Select **Remove token** when you're done on a shared computer.

## About experience

Only ORCID records have dated employment history. When you pick a range:
- Candidates with known experience in the range are listed first.
- Candidates with known experience outside the range are hidden, and a notice tells you how many.
- Everyone else is listed under **"Experience not publicly available"**. They are **not** treated as matching.

## ORCID: read before switching on

ORCID's Public API terms forbid use "in connection with any revenue-generating product or service". Switch ORCID on only if your use is non-commercial. Otherwise leave it off; experience will then show as not available.

## Limits you may see

| Message | Meaning | What to do |
|---|---|---|
| GitHub: "Paused … 10 searches per minute" | GitHub's free search limit | Wait the seconds shown |
| GitHub: "shown without details" / "rate limit reached" | 60 profile reads per hour without a token | Add a GitHub token, use "Load full profile" later, or wait until the time shown |
| GitHub: "rejected your token" | Token wrong, expired or revoked | Remove it, or paste a new one |
| Stack Exchange: "limiting requests" | 300 requests per day per network, plus burst limits | Try later, or untick Stack Exchange |
| OpenAlex: "Free daily allowance left: 33%" | Free daily allowance shared by your network. It is free and nothing is ever charged | OpenAlex stops answering at 0% until the next day. Other sources keep working |
| "Could not reach the service" | Offline, blocked by a firewall, or rate-limited | Check your connection. The other sources still work |

The limits are per network, so colleagues in the same office share them.

## Responsible use

- Use the results to find people. Confirm details and interest directly with the person.
- Don't guess or buy email addresses based on these results. Don't collect sensitive data.
- Nothing is saved: results and shortlists stay in the open tab until you close it. The only exception is a token you choose to remember, which is encrypted. Exported CSV and Excel files are your responsibility to store securely and delete when no longer needed.
- Cite the source (shown on every card and in the CSV) when you share a profile.

See `API-SOURCES.md` for the full source matrix and `TESTING-REPORT.md` for test results.
