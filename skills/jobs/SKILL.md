---
name: jobs
description: Job boards data through the jobs MCP tools (Google Jobs, Company career pages). Use when the user wants job boards data looked up, searched, exported, monitored or summarised.
---

# Job Search MCP

2 job boards tools plus Apify's run and dataset tools, served by the `jobs` MCP server. Each job boards tool starts a paid run on the user's Apify account. The run record comes back in the tool response; the rows are read from the run's dataset.

| Tool (client prefixes vary) | Use for |
|---|---|
| `laptime--google-jobs-scraper` | Google Jobs: Jobs by title, location, radius, date, type and remote: salary, full description, posted date and every apply link (LinkedIn, Indeed, the employer). |
| `laptime--ats-jobs-scraper` | Company career pages: Jobs straight from 20 ATS platforms (Greenhouse, Lever, Ashby, Workday, iCIMS, SmartRecruiters and more) by careers link, domain or keyword. |
| `get-dataset-items` | Read the rows of a finished run |
| `get-actor-run` | Check a run that is still going |
| `fetch-actor-details` | Full input reference and README of any tool |

If only Apify's generic `call-actor` is available, call it with `actor: "laptime/<name>"` (for example `laptime/google-jobs-scraper`) and the same input; the run flow is the same.

## Good to know

- Google Jobs only covers countries where Google shows its jobs box. On 2 Dec 2026 the US and the UK returned jobs and the Netherlands and Germany none (on 18 Nov: India yes, Australia no). There, go straight to company career pages: `laptime--ats-jobs-scraper` with `searchAllCompanies: true`, `keywords`, `locations` and `postedWithinDays`.
- Keep career-page searches bounded: set `maxBoards` (1000 reads the largest boards in about a minute) and `maxItems`. `maxBoards: 0` reads every board in the directory (about 55,000) and can run for many minutes; use it only when the user asks for everything.
- If a search returns nothing, say so and offer a wider date window or the local job title (for example "data analist" in Dutch) instead of starting wider searches on your own.

## Run flow

1. **Start.** Call the tool with an input from the recipes below. The response is the run record: `runId`, `status`, `statusMessage` and `storages.datasets.default` with `id` and `itemCount`. Most Laptime runs finish within this first call.
2. **Wait if needed.** While `status` is `READY` or `RUNNING`, call `get-actor-run` with the `runId` and tell the user the run is still going. Never start a second run for the same question: a running run keeps working, and a new one is billed again.
3. **Fetch.** Call `get-dataset-items` with the dataset `id`, `limit` 20 to 50 and a `fields` projection of the main fields listed per tool. Page with `offset` until you have what the question needs.
4. **Answer.** Summarise with links. Read `statusMessage`: it says how many rows came back, and why when none did (rows that filters drop and runs that return nothing are not charged).

`FAILED` means the run broke: report `statusMessage` and change the input before retrying. `TIMED-OUT` and `ABORTED` can hold partial rows: fetch them and say the result is partial.

## Cost

Every returned row is billed to the user's Apify account (prices below are free-plan list prices; paid plans pay less). Start small (the limits in the recipes) unless the user asks for more, and say what a bigger run would cost before starting it.

## Tools and input recipes

### Google Jobs (`laptime--google-jobs-scraper`)

$2/1K jobs, no start fee. Every apply link per job: LinkedIn, Indeed, the employer. No login. Input a job title, location, radius, date posted, job type, remote, companies: salary, full description, posted date; optional employer emails and AI labels. Job alerts.

Inputs (other fields: `fetch-actor-details`):

- `queries`: What you would type into Google: a job title, skill or company ("software engineer", "registered nurse", "warehouse", "data analyst SQL")
- `locations`: City, region, ZIP or country ("New York, NY", "Austin, TX", "London", "Remote")
- `maxItems` (default 20): Jobs per query × location. Google shows 10 jobs per page; above 10 the Actor asks Google for related pages (date windows, job types, seniority) at the same time and…; datePosted (one of any|today|3days|week|month, default "any"): Only jobs posted in this window: today (last 24 hours), 3days, week, month; employmentTypes (one of FULLTIME|PARTTIME|CONTRACTOR|INTERN): Only these types. FULLTIME, PARTTIME, CONTRACTOR, INTERN
- `excludeCompanies`: Drop jobs from employers whose name contains one of these, e.g. staffing agencies
- `onlyWithSalary` (default false): Keep only jobs where Google shows a salary (parsed into salaryMin/salaryMax/salaryPeriod)
- `monitorName`: Remember the jobs of this search across runs
- `onlyNewJobs` (default false): With a monitor name: deliver (and charge) only jobs not delivered by an earlier run

the input the Store form opens with:

```json
{"queries": ["software engineer"], "locations": ["New York, NY"], "maxItems": 20}
```

daily job alert: only new Google Jobs listings:

```json
{"queries": ["data analyst", "data engineer"], "locations": ["New York, NY"], "datePosted": "3days", "maxItems": 100, "monitorName": "nyc-data-jobs-alert", "onlyNewJobs": true}
```

hiring leads: companies hiring warehouse staff in Texas:

```json
{"queries": ["warehouse associate", "forklift operator", "delivery driver"], "locations": ["Dallas, TX", "Houston, TX", "Austin, TX"], "datePosted": "week", "excludeCompanies": ["staffing", "Robert Half", "Aerotek"], "maxItems": 100}
```

Output: Main fields: companyLogo, title, companyName, location, salary, employmentType, postedAt, isRemote, via, applyLinkCount, applyUrl, query.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Job $2 per 1,000, Employer contacts $3 per 1,000, AI job labels $0.50 per 1,000, AI custom question $0.10 per 1,000.

### Company career pages (`laptime--ats-jobs-scraper`)

$1/1K jobs, no start fee, no login. Jobs straight from 20 ATSs: Greenhouse, Lever, Ashby, Workday, iCIMS, Oracle, UKG, SmartRecruiters, Jobvite, Workable, BambooHR and more. Input careers links, domains or names, or search all companies by keyword. Salary, remote, seniority. Job alerts.

Inputs (other fields: `fetch-actor-details`):

- `companies`: One per line, any mix: a job-board link (https://job-boards.greenhouse.io/airbnb, https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite), a careers page…
- `keywords`: Keep jobs whose title has one of these ("data engineer" also finds "Engineer, Data"; words up to 3 letters like AI must be whole words; "quotes" = exact phrase)
- `maxItems` (default 50): Most jobs this run delivers, across all companies (they take turns, newest jobs first)
- `remoteOnly` (default false): Only jobs the ATS marks remote, or whose place says remote ("US - Remote")
- `monitorName`: Remember the jobs of this input across runs: every row gets isNew and firstSeenAt
- `onlyNewJobs` (default false): With a monitor name: deliver (and charge) only jobs no earlier run of that monitor delivered

the input the Store form opens with:

```json
{"companies": ["https://job-boards.greenhouse.io/airbnb", "https://jobs.lever.co/palantir", "ashby:openai"], "maxItems": 50}
```

competitor hiring alert: only new job postings:

```json
{"companies": ["stripe.com", "greenhouse:airbnb", "notion.so", "figma.com", "greenhouse:datadog"], "maxItems": 500, "monitorName": "competitor-hiring", "onlyNewJobs": true}
```

remote engineering jobs at AI and fintech startups:

```json
{"companies": ["ashby:openai", "ashby:linear", "ashby:mollie", "greenhouse:monzo", "workable:huggingface"], "keywords": ["engineer"], "remoteOnly": true, "maxItems": 200}
```

Output: Main fields: title, companyName, location, isRemote, department, employmentType, salary, postedDate, atsName, applyUrl, statusMessage.

Cost: pay per result, no start fee (Free-plan prices; paid Apify plans pay less): Job $1 per 1,000.
