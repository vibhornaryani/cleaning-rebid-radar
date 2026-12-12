# Cleaning Rebid Radar

**For commercial cleaning companies.** Every Monday you get one email listing the federal cleaning contracts in your state that end in the next 90 to 365 days: the agency, the company cleaning it now, the award value and the end date. Each one will be rebid. You see it months before the RFP is posted.

Built in n8n. Uses the free public USAspending.gov API. No API key.

## What a real run looked like (Florida, 12 Dec 2026)

- **74 contracts** ending in the window
- **$79.5M** in current awards
- Earliest: 31 Mar 2027 (VA medical centers, Customs and Border Protection, an FAA air traffic control center, Army, Navy, Air Force sites)

| Ends | Agency | Current cleaner | Award |
|---|---|---|---|
| 2027-03-31 | Federal Aviation Administration | (named in the email) | $4,059,746 |
| 2027-03-31 | Department of Veterans Affairs | (named in the email) | $2,492,400 |
| 2027-04-30 | Department of the Air Force | (named in the email) | $4,964,393 |

## How it works

```
Every Monday 7am ─► Settings ─► Pull expiring contracts ─► Build email table ─► Gmail to owner
                    state        USAspending, NAICS 561720     sorted by end date
                    window       paged, de-duplicated
                    min value
```

- **NAICS 561720** is janitorial services. The filter is on place of performance, so a contract for a Florida building shows up even if the agency is in Washington.
- Junk far-future end dates (data-entry errors like 2109) are skipped.
- Every row links to the award on USAspending.gov.

## Set up (10 minutes)

1. In n8n: **Import from file** → `workflow.json`.
2. Open **Settings** and change: `state`, `window_min_days`, `window_max_days`, `min_contract_value`, `send_to`.
3. Connect your Gmail on **Email the Owner**.
4. Click **Run Now** once to see your list, then activate.

## What to do with the list

For each row: find the contracting office on SAM.gov, ask to be added to the bidders list for the rebid, and plan a site visit when the solicitation drops. The incumbent's name tells you who you are bidding against.

---

Built by [Vibhor Naryani](https://github.com/vibhornaryani), GTM Engineer. Want this running for your company? [Book 15 minutes](https://cal.com/vibhornaryani/15min).
