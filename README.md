# How to Scrape CV.ee: Estonia Job Postings with Employer, Town, Salary in Euros, Remote or Hybrid and Full Text (CV.ee API)

> **Run it now, no code: [cv-ee-jobs-scraper on the Apify Store](https://apify.com/bibian/cv-ee-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job posting ($1.20 per 1,000) &nbsp;|&nbsp; no login, no browser, no proxy to set up

CV.ee scraper: Estonia job postings (töökuulutused, vabad töökohad) from cv.ee with company, town, salary in EUR, remote or hybrid and the full text, by keyword, town, category or search URL, as JSON, CSV or Excel, with no login. [CV.ee](https://www.cv.ee/) is one of Estonia's main job boards (the Estonian site of the CV-Online platform): according to the Actor's documentation it listed about 1,200 postings on 11 December 2026, and 58 % of them state their salary. The site shows its postings as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer and its CV.ee page, the town and county, the salary range in euros as numbers when the employer states it (per month or per hour), the work time, remote or hybrid work, the job categories, the languages the posting asks for, the publication and closing dates and the full text. It filters by keyword, town, county or country, job category, work time, work mode, minimum salary and publication date, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: CV.ee scraper, CV.ee API, cv.ee scraper, Estonia job postings dataset, Estonian jobs data, töökuulutused, vabad töökohad, how to scrape CV.ee, jobs in Tallinn data, salaries in Estonia in euros, remote jobs in Estonia, hybrid jobs in Tallinn, monitor new Estonian jobs daily.

## What you get from the CV.ee scraper

- **Filter like on the site, or paste a search.** Type keywords (in Estonian, English or Russian) and a town, county or country (`Tallinn`, `Tartu`, `Pärnu`, `Harjumaa`, `Finland`), pick job categories (the 33 of the site), work times, a work mode, a minimum salary and a publication window, or paste the address of any search on cv.ee (`https://www.cv.ee/et/search?keywords[0]=müüja`, also `/en/search` and `/ru/search`) or of an employer's page of postings. Several keywords and places in one run are merged without duplicates. With nothing typed in, the run reads the newest postings of the whole site.
- **The salary as numbers, when the employer states it.** `salaryMin` and `salaryMax` are numbers in euros (`EUR`), gross, per `month` or per `hour`. A floor alone ("from 1,300") leaves `salaryMax` empty. Postings with no salary have no figures: nothing is converted or invented.
- **Remote and hybrid work as a field.** `remote` is `remote`, `hybrid`, `onsite` or `unknown`, and the **Work mode** filter keeps only the one you want. `employmentType` is the most specific work time the employer ticked (`full_time`, `part_time`, `temporary`, `freelance`, `internship`); `employmentTypes` lists all of them.
- **The full text, on by default, at no extra request.** With **Include full descriptions** the text of each posting comes in `description` as plain text, as the employer wrote it. The text comes with the list and costs no extra request; some postings are an attached file and have none.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `publishedWithin` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered.
- **No contact data.** Phone numbers, e-mail addresses and the names of contact persons are removed from the texts, the contact person of a posting is never read, and an employer named like a private person is left out. Only job postings are collected: never CVs or candidates.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 16 December 2026, 06:35 UTC, the long texts shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json). It comes from the pre-filled input of the Actor (the Tallinn search).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the CV.ee fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`cv.ee:<number>`), the number of the posting on the site, and `cv.ee`; the same from one run to the next |
| `url`, `title` | The public page of the posting and its title as the employer published it |
| `companyName`, `companyUrl`, `confidentialCompany`, `employerId` | The employer, its CV.ee page and number; `companyName` is `null` with `confidentialCompany: true` when a recruitment agency did not name its client, or when the employer is named like a private person |
| `locationLabel`, `city`, `region`, `country` | The place of the work as the site gives it (the town, else the county), the town, its county (maakond) and `EE` (or the code of the country for the few postings abroad) |
| `remote` | `remote`, `hybrid`, `onsite` or `unknown` |
| `employmentType`, `employmentTypes`, `workTimes` | The most specific work time ticked, every one ticked, and the same as the site writes it (`FULL_TIME`, `FULL_TIME_WITH_SHIFTS`, `PART_TIME`, `FIXED_TERM`, `FREELANCE`, `PRACTICE`, `WORK_AFTER_CLASSES`) |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | Numbers in `EUR`, gross, per `month` or `hour`; empty when the posting states no salary, and `salaryMax` is empty when only a floor is given |
| `datePosted`, `validThrough`, `dateRenewed` | The publication time, the closing date and the last renewal, ISO 8601 |
| `industry`, `categories`, `keywords`, `languages` | The first job category, all of them (English titles, up to three), the keywords the employer gave and the languages the posting asks for (ISO codes) |
| `description` | The text of the posting as plain text (only with **Include full descriptions**); empty when the posting is an attached file |
| `recruitmentAgency`, `isQuickApply`, `suitableForRefugees`, `viewCount` | The agency behind an unnamed client, quick apply on the site, "suitable for refugees", and the number of views |
| `searchUrl`, `scrapedAt` | The pasted address the posting came from, and the extraction time |
| `experienceLevel`, `skills`, `postalCode` | Part of the common schema; CV.ee does not publish them, so they stay empty |

Five real rows from the pre-filled test run (the Tallinn search; the texts are Estonian or English, as the employers wrote them):

| Title | Employer | Place | Work mode | Work time | Salary (EUR) | Published | Closes |
|---|---|---|---|---|---|---|---|
| Müügiraamatupidaja | Orkla Accounting Centre OÜ | Tallinn | onsite | fixed-term | 2,100 per month | 2026-12-16 | 2027-01-15 |
| Senior Software Engineer (Payments) (m/f/d) | Riverty | Tallinn | hybrid | full time | not stated | 2026-12-16 | 2027-01-16 |
| Mehaanik-tehnik | DS Smith Packaging Estonia AS | Tallinn | onsite | full time | from 13 per hour | 2026-12-15 | 2026-12-16 |
| Pearaamatupidaja hulgi- ja jaemüügiettevõttesse | Talentor Estonia | Tallinn | hybrid | full time | 2,500 to 3,500 per month | 2026-12-15 | 2027-01-04 |
| Kaupluse osakonnajuhataja | Decathlon Estonia | Tallinn | onsite | full time | 2,100 to 2,600 per month | 2026-12-15 | 2027-01-01 |

One row gives a floor only (`salaryMax` empty, per hour), one gives no salary, and `viewCount`, the counter the site shows, goes from 35 to 3,864 views on the five rows.

## Use cases

- **Benchmark salaries in Estonia.** The range in euros per month (or per hour) on the postings that state one, by title, town, category or employer, with the work mode and the work time next to it.
- **Watch who is hiring.** The employer and its CV.ee page, the town, the job category and the date of every posting, newest first. Recruitment agencies that do not name their client are flagged (`confidentialCompany`, `recruitmentAgency`).
- **Feed a job alert or an aggregator.** A stable `id`, the publication time (`datePosted`), the closing date (`validThrough`) and the posting page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Follow remote and hybrid work.** `remote` says `remote`, `hybrid`, `onsite` or `unknown` on every row, and the work mode filter keeps the one you want.
- **Copy a search from the site.** Search on cv.ee, copy the address bar into **Search URLs** and get what the page lists, page after page.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of cv.ee (`https://www.cv.ee/et/search?keywords[0]=müüja&towns[0]=312&categories[0]=SALES&workTimes[0]=PART_TIME&remoteWorkTypes[0]=HYBRID&salaryFrom=1500`, also `/en/search` and `/ru/search`) or the page of an employer's postings (`/et/search/employer/4234`). The page number is ignored: the Actor reads every page itself, newest first. A filter the Actor does not apply is named in the log; a posting page, a landing page, another site or another CV-Online country is refused with a clear message. |
| `keywords` | A job title or field in Estonian, English or Russian: `müüja`, `developer`, `raamatupidaja` (accents are optional). Several keywords: separate them with a comma, the postings that match any of them are kept. |
| `location` | A town (`Tallinn`, `Tartu`, `Pärnu`, `Narva`), a county (`Harjumaa`, `Tartumaa`) or a country (`Finland`), with or without accents. Several places: separate them with a comma. Empty means the whole country. |
| `categories` | The 33 job categories of the site, as codes: `INFORMATION_TECHNOLOGY`, `SALES`, `FINANCE_ACCOUNTING`, `CONSTRUCTION_REAL_ESTATE`, `LOGISTICS_TRANSPORT`, `HEALTH_SOCIAL_CARE`, `TOURISM_HOTELS_CATERING`... A posting belongs to up to three of them. |
| `employmentTypes` | The work time the employer ticked: `FULL_TIME`, `FULL_TIME_WITH_SHIFTS`, `PART_TIME`, `FIXED_TERM`, `FREELANCE`, `PRACTICE` or `WORK_AFTER_CLASSES` (students). A posting can tick several. |
| `workMode` | `any`, `remote`, `hybrid`, `remote_or_hybrid` or `onsite`. |
| `minSalary` | Keep the postings whose monthly salary reaches this many euros, gross (the top of the range, or the figure). Hourly wages and postings with no figure are left out. `0` for no filter. |
| `publishedWithin` | `any`, `1` (last 24 hours), `3`, `7`, `14` or `30` days. Applies to pasted addresses too. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 20,000). |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | On by default: add the text of each posting. It costs no extra request. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it (except work mode, minimum salary and `publishedWithin`, which always apply). Leave everything empty to read the newest postings of the whole site.

Ready-to-copy inputs. The three searches below were run on the Apify cloud on 16 December 2026 (06:35 to 06:36 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included). Each test took one run at the 1 GB the API examples use, so each one paid one start event.

A daily watch of IT postings that can be done remotely or in a hybrid way, charged only for what is new: the last 7 days (set it on a daily schedule; the first run delivers the week, the next ones only what appeared since; 200 is a safety cap). The test returned 10 postings, the quota: the run took 9 seconds and $0.0145 at the free-plan price. All 10 carried the Information technology category (7 of them as the first one), all were published on 15 or 16 December, 9 were `hybrid` and 1 `remote`, 9 `full_time` and 1 `freelance`; 8 were in Tallinn, 1 in Tartu and 1 gave a county only (`city` empty); 4 stated a salary (1,350 to 6,000 euros a month) and 7 came with their text (about 1,800 to 4,900 characters). The run reported "10 new, 0 skipped" because no earlier run of this search existed.

```json
{
  "categories": ["INFORMATION_TECHNOLOGY"],
  "workMode": "remote_or_hybrid",
  "publishedWithin": "7",
  "onlyNew": true,
  "maxItems": 200
}
```

Sales jobs in Tallinn, with the full text of each posting (`müüja` is Estonian for seller). This is the input of `examples/run.js` and `examples/run.py` (with `maxItems` at 10). The test returned 7 postings in 4 seconds for $0.0109: the search matched only 7 postings that day, fewer than the cap of 10, so a larger `maxItems` would not have returned more. All 7 were in Tallinn, published between 16 November and 15 December, 5 `full_time` and 2 `part_time`, all `onsite`; 6 stated a salary, 4 of them per hour (5.68 to 6.5 euros, and a floor of 8) and 2 per month (885, and 1,100 to 1,400); 4 came with their text (67 to about 1,100 characters). The Python example, started about 25 seconds later, returned the same five first rows.

```json
{
  "keywords": "müüja",
  "location": "Tallinn",
  "maxItems": 100
}
```

A wider export: the Tallinn search of the site, pasted (this is the pre-filled input of the Actor with a larger cap, and the run behind [`sample-output.json`](sample-output.json)). The test returned 10 postings in 6 seconds for $0.0145, all in Tallinn and published on 15 or 16 December, from 8 different employers (two of them appear twice); 9 `full_time` and 1 `temporary`, 7 `onsite` and 3 `hybrid`; 9 stated a salary (8 per month, 1 per hour, and 4 of the 9 give a floor only) and 9 came with their text (about 100 to 4,100 characters). The site answers 100 postings per request at one request per second and the text comes with the list: the Actor's documentation counts about 20 seconds for the whole site.

```json
{
  "searchUrls": [
    "https://www.cv.ee/et/search?limit=20&offset=0&towns%5B0%5D=312&isHourlySalary=false&isRemoteWork=false&isQuickApply=false"
  ],
  "maxItems": 1000
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/cv-ee-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the Tallinn search and 50 postings, with the full text.
2. Add keywords, a town, categories, a work time, a work mode or a salary floor, or paste a CV.ee search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Published within** set in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the cv-ee-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~cv-ee-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Sales jobs ("müüja" in Estonian) in Tallinn, with the full text of each posting. Ten postings keep this test short and cheap: raise maxItems for a real export.
const input = {
    keywords: 'müüja',
    location: 'Tallinn',
    maxItems: 10,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is plenty: the Actor opens no browser (its runs used under 210 MB). Each GB of run memory is one start event.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        // The salary is in euros, gross, per month or per hour. It stays null when the employer states none; salaryMax is empty when only a floor is given.
        const pay = job.salaryMin ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}` : 'pay not stated';
        const posted = job.datePosted ? job.datePosted.slice(0, 10) : 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${job.locationLabel ?? 'place not stated'} | ${job.employmentType} | ${pay} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exitCode = 1;
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the cv-ee-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~cv-ee-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Titles carry Estonian letters (ü, õ, ä, ö) that the Windows console code page may not print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Sales jobs ("müüja" in Estonian) in Tallinn, with the full text of each posting. Ten postings keep this test short and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "müüja",
    "location": "Tallinn",
    "maxItems": 10,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is plenty: the Actor opens no browser (its runs used under 210 MB). Each GB of run memory is one start event.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    # The salary is in euros, gross, per month or per hour. It stays null when the employer states none; salaryMax is empty when only a floor is given.
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "date not stated")[:10]
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {job.get('locationLabel') or 'place not stated'} | {job.get('employmentType')} | {pay} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because titles can carry Estonian letters that the default code page may not print.

## Pricing

Pay per result: **$0.0012 per job posting** ($1.20 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00096 per posting, $0.96 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). Platform usage is part of that price. A run that saves 100 postings costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used less than 210 MB, because the Actor opens no browser. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (16 December 2026); the [Store page](https://apify.com/bibian/cv-ee-jobs-scraper) is the reference.

## Limits and honest notes

- **Many postings state no salary.** The Actor's documentation counts 702 of 1,205 postings (58 %) with a figure on 11 December 2026, and nothing for the others: Estonian employers are free to leave the pay out. In the tests above 19 of the 27 rows had one: 4 of 10 for the IT watch, 6 of 7 for the sales jobs and 9 of 10 for the Tallinn search. Nothing is estimated.
- **Hourly wages and floors.** `salaryPeriod` is `month` or `hour`, and a floor alone ("from 1,300") has no `salaryMax`: 5 of the 19 rows with a salary gave a floor only and 5 gave an hourly wage. The Actor's documentation adds that a small figure typed in the monthly box (under 100) is read as hourly, as the employers mean it. The **Minimum salary** filter looks at monthly figures only and leaves hourly wages out.
- **Some texts are empty.** The Actor's documentation says about half of the postings are an attached file (a PDF or an image) or a page of the employer, and the site then has no text to give; the row keeps everything else. In the tests 20 of the 27 rows had a text.
- **`city` can be empty.** It is filled when the posting names a town; the Actor's documentation counts about 14 % of the postings that give a county but no town (`locationLabel` is then the county) and about 15 % that give no place at all. One of the 27 test rows gave a county only.
- **The category filter keeps a posting that carries the category among its three.** In the IT watch all 10 postings carried Information technology, 7 as the first category (`industry`) and 3 as a later one, so read `categories` when you need a strict match.
- **Estonian, English or Russian.** Titles and texts are those the employer wrote; nothing is translated.
- **A moving list.** While a long run reads, employers publish postings and the list moves: a posting can show up twice (it is saved once) and one published after the run passed its page is missed until the next run.
- **Speed.** The site answers 100 postings per request at one request per second; the three tests above took 4 to 9 seconds for 7 to 10 postings. The Actor's documentation gives about 20 seconds for the whole site.
- **No browser, no proxy of yours.** The Actor reads the site's own public search with plain requests and climbs to the Apify proxies by itself if the site ever refuses it; a block is reported, not passed for "no results".
- **Private persons are left out.** An employer named like a private person (a sole trader named after its owner) is returned with `companyName: null` and `confidentialCompany: true`, and its name is removed from the title and the text. A company named after its owner stays named.
- **Contacts.** Phone numbers, e-mail addresses and contact names that an employer writes in a text are removed on a best-effort basis: a name in a sentence with no contact word around it cannot be told from any other proper noun. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Credit.** CV.ee is a site of its own operator. The `url` field is the link to the posting on the site.
- This is an unofficial tool, not affiliated with CV.ee or CV-Online. Check the site's terms and the laws that apply to your use of the data, for example the GDPR.

## FAQ

**Do I need an account, cookies or a proxy?**
No. The Actor reads publicly visible postings through the site's own public search, with no login.

**Can I scrape a single search I made on the site?**
Yes: paste the address of the results page (`cv.ee/et/search?...`, or `/en/search`, `/ru/search`) into `searchUrls`. The Actor reads page after page, newest first.

**Why do some rows have no salary?**
Estonian employers are free to leave the pay out. The Actor never invents a number: the columns stay empty. Use `minSalary` to keep only the postings that state a monthly figure.

**Why is `salaryMax` empty on some rows?**
Some employers state a floor only ("from 1,300 euros"): `salaryMin` has it and `salaryMax` stays empty.

**Why does a part-time search return rows with `employmentType: "full_time"`?**
A posting can tick several work times, for example part-time and full-time. `employmentType` is the most specific one and `employmentTypes` lists them all; the filter keeps a posting that ticked the work time you chose.

**Why is `description` empty on some rows?**
Some employers publish the posting as an attached file or a page of their own: the site has no text to give. The row keeps everything else.

**How do I get only new postings every day?**
Set `publishedWithin` to a short window, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Can I contact the recruiter through the data?**
No. The Actor collects no recruiter name, e-mail address or phone number. Open the posting `url` to apply.

**Does it return candidates or CVs?**
Never. Only the public job postings are read.

**Can I read CV.lv or the other CV-Online sites?**
This Actor reads cv.ee only; an address from another country is refused. CV.lv has its own Actor, listed below.

**Which formats can I export?**
JSON, CSV, Excel, XML, HTML table or RSS, from the dataset page or through the API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [CV.lv Scraper: Latvia Jobs + Salaries, No Login](https://apify.com/bibian/cv-lv-jobs-scraper): job vacancies from cv.lv, the Latvian site of the same CV-Online platform, with employer, town, salary in euros, work time, remote or hybrid and full text.
- [Duunitori Scraper · Finland Jobs & Salaries](https://apify.com/bibian/duunitori-jobs-scraper): job postings from duunitori.fi, Finland, with employer, municipality and region, contract and working time, remote tag and salary when published.
- [Europe Jobs Scraper · 14 Boards, 10 Countries](https://apify.com/bibian/europe-jobs-scraper): Europe jobs from 14 boards plus EURES in 10 countries, in one schema and deduplicated.

## Feedback

Need another site, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
