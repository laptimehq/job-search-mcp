<div align="center">

<img src="assets/banner.png" alt="Job Search MCP: Job listings for your AI assistant" width="820">

# Job Search MCP Server

**Search jobs from Claude, ChatGPT, Cursor, VS Code, any MCP client or your own code: Google Jobs with every apply link, and jobs straight from Greenhouse, Lever, Workday and 17 more ATS platforms. No login.**

[![Remote MCP server](https://img.shields.io/badge/MCP-remote_server-1D1D1F?logo=modelcontextprotocol&logoColor=white)](#quick-start)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-io.github.laptimehq%2Fjob--search--mcp-FF5A1F)](https://registry.modelcontextprotocol.io)
[![Validate](https://github.com/laptimehq/job-search-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/laptimehq/job-search-mcp/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[![Install in Cursor](https://custom-icon-badges.demolab.com/badge/Install_in_Cursor-000000?style=for-the-badge&logo=cursor-ai-white)](https://cursor.com/en/install-mcp?name=jobs&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPWZldGNoLWFjdG9yLWRldGFpbHMsZ2V0LWFjdG9yLXJ1bixnZXQtZGF0YXNldC1pdGVtcyxsYXB0aW1lL2dvb2dsZS1qb2JzLXNjcmFwZXIsbGFwdGltZS9hdHMtam9icy1zY3JhcGVyIn0=) 
[![Install in VS Code](https://custom-icon-badges.demolab.com/badge/Install_in_VS_Code-007ACC?style=for-the-badge&logo=vsc&logoColor=white)](https://vscode.dev/redirect/mcp/install?name=jobs&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dfetch-actor-details%2Cget-actor-run%2Cget-dataset-items%2Claptime%2Fgoogle-jobs-scraper%2Claptime%2Fats-jobs-scraper%22%7D) 
[![Install in VS Code Insiders](https://custom-icon-badges.demolab.com/badge/VS_Code_Insiders-24BFA5?style=for-the-badge&logo=vsc&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=jobs&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dfetch-actor-details%2Cget-actor-run%2Cget-dataset-items%2Claptime%2Fgoogle-jobs-scraper%2Claptime%2Fats-jobs-scraper%22%7D&quality=insiders) 
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-Plugin-C66140?style=for-the-badge&logo=claude&logoColor=white)](#client-setup)

[Quick start](#quick-start) · [Agent setup](#set-up-with-your-ai-agent) · [Tools](#tools) · [Client setup](#client-setup) · [Use from code](#use-it-from-code) · [Pricing](#pricing) · [FAQ](#faq)

</div>

Job Search MCP connects your AI assistant to live job listings. Ask for roles by title, location and remote status: your assistant searches Google Jobs, which gathers LinkedIn, Indeed and employer listings, and reads company career pages straight from their applicant tracking systems. It answers with salaries, descriptions, dates and apply links.

![Claude Code finds data analyst jobs in London through Job Search MCP and answers with a table of apply links](assets/demo.gif)

## Set up with your AI agent

Paste this repository's URL into Claude Code, Codex, Cursor or another agent and ask it to set up Job Search MCP. The steps below are written so your agent can follow them.

**For AI agents installing this server:**

1. This is a hosted remote MCP server (streamable HTTP). There is nothing to download or build. It needs a free Apify account and an Apify sign-in (OAuth) in the user's browser; do not ask for an API token unless the sign-in fails.
2. Server name `jobs`, server URL:
   ```text
   https://mcp.apify.com/?tools=fetch-actor-details,get-actor-run,get-dataset-items,laptime/google-jobs-scraper,laptime/ats-jobs-scraper
   ```
3. Add it with the client's own command:
   - Claude Code: `claude plugin marketplace add laptimehq/job-search-mcp`, then `claude plugin install jobs@job-search-mcp` (adds the server and the Job Search MCP skill).
   - Codex: `codex mcp add jobs --url "<server URL>"`, then `codex mcp login jobs`.
   - VS Code: `code --add-mcp '{"name":"jobs","type":"http","url":"<server URL>"}'`.
   - Cursor and other clients: add `{"mcpServers": {"jobs": {"url": "<server URL>"}}}` to the client's MCP config file (Cursor: `~/.cursor/mcp.json`).
4. Ask the user to complete the sign-in. In Claude Code they run `/mcp`, select jobs and choose **Authenticate**; other clients open the Apify sign-in page themselves. A client restart may be needed before the tools appear.
5. Check it works with a small call, for example `laptime--google-jobs-scraper` with `{"queries": ["software engineer"], "locations": ["New York, NY"], "maxItems": 20}`. Every returned row is billed to the user's Apify account, so keep test runs small.
6. Before real requests, read the [Job Search MCP skill](skills/jobs/SKILL.md): it explains the run flow and which inputs return good results.

## Why Job Search MCP

- **Every apply link.** Google Jobs lists the same job on LinkedIn, Indeed and the employer's site; you get all of them.
- **Straight from the source.** Career pages read from the company's own applicant tracking system, so listings are current.
- **No login.** No LinkedIn, Indeed or Google account.
- **Job alerts.** Only-new runs on a schedule return just the jobs posted since the last run.
- **Nothing to install.** A hosted remote MCP server: add one URL and sign in with Apify. Works in claude.ai and ChatGPT, not only in desktop apps.
- **Made for assistants.** A bundled skill teaches your assistant the inputs that work, and tool descriptions carry every option.
- **Pay per result.** Billed to your own Apify account, no subscription, no start fee. Apify's free plan includes $5 of usage a month.

| | Job Search MCP | Job board APIs |
|---|---|---|
| Access | Any Apify account | Partner programs, mostly closed |
| Sources | Google Jobs plus 20 ATS platforms | One board each |
| Salary and apply links | Included where listed | Varies |
| Web assistants (claude.ai, ChatGPT) | Supported | Needs your own server |

## Tools

| Tool | What you get | Store page |
|---|---|---|
| **Google Jobs** | Jobs by title, location, radius, date, type and remote: salary, full description, posted date and every apply link (LinkedIn, Indeed, the employer). | [google-jobs-scraper](https://apify.com/laptime/google-jobs-scraper?utm_source=github&utm_medium=mcp&fpr=0ojymf) |
| **Company career pages** | Jobs straight from 20 ATS platforms (Greenhouse, Lever, Ashby, Workday, iCIMS, SmartRecruiters and more) by careers link, domain or keyword. | [ats-jobs-scraper](https://apify.com/laptime/ats-jobs-scraper?utm_source=github&utm_medium=mcp&fpr=0ojymf) |

All tools are read-only. They never post, message, follow or buy anything.

## Quick start

1. **Create a free [Apify account](https://console.apify.com/sign-up?utm_source=github&utm_medium=mcp&fpr=0ojymf)** if you do not have one.
2. **Add the server to your assistant.** Click a button above, or follow the steps for your client below.
3. **Sign in with Apify when your assistant asks**, then ask a question such as *"Find remote senior Python jobs posted in the last 3 days, with salary where listed, and show the best ten in a table."*

**About the Apify sign-in page.** Apify notes that your assistant was registered dynamically and asks for API access; every assistant that signs in this way sees that notice. It lets your assistant start runs on your account, and you can remove the access at any time on your [Apify Console integrations page](https://console.apify.com/settings/integrations).

Server URL, for any client that accepts a remote MCP server:

```text
https://mcp.apify.com/?tools=fetch-actor-details,get-actor-run,get-dataset-items,laptime/google-jobs-scraper,laptime/ats-jobs-scraper
```

## Client setup

<details open>
<summary><b>Claude (claude.ai and Claude Desktop)</b></summary>

1. Open **Settings** > **Connectors** and select **Add custom connector**.
2. Name it `Job Search MCP` and paste the server URL above.
3. Select **Connect** and sign in with Apify.
4. In a chat, enable the Job Search MCP connector from the tools menu.

For better results, also add the [Job Search MCP skill](skills/jobs/SKILL.md): zip the `skills/jobs` folder and upload it under **Skills** in Claude's settings.

</details>

<details>
<summary><b>Claude Code</b></summary>

Plugin (server plus the Job Search MCP skill, recommended):

```text
/plugin marketplace add laptimehq/job-search-mcp
/plugin install jobs@job-search-mcp
```

Server only:

```bash
claude mcp add --transport http jobs "https://mcp.apify.com/?tools=fetch-actor-details,get-actor-run,get-dataset-items,laptime/google-jobs-scraper,laptime/ats-jobs-scraper"
```

Then sign in: run `/mcp`, select the jobs server and choose **Authenticate**.

</details>

<details>
<summary><b>Cursor</b></summary>

Click **Install in Cursor** above, or add [`examples/cursor-mcp.json`](examples/cursor-mcp.json) to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project). Cursor asks you to sign in with Apify on first use.

</details>

<details>
<summary><b>VS Code and GitHub Copilot</b></summary>

Click **Install in VS Code** above, or add [`examples/vscode-mcp.json`](examples/vscode-mcp.json) to `.vscode/mcp.json`. Start the server from the MCP view and sign in with Apify when prompted. Use the tools in Copilot Chat agent mode.

</details>

<details>
<summary><b>ChatGPT</b></summary>

1. In ChatGPT, add a custom MCP server (connector) and name it `Job Search MCP`.
2. Paste the server URL above and choose **OAuth** authentication.
3. Sign in with Apify, then select Job Search MCP in a new chat.

Business, Enterprise and Edu workspaces may need an admin to enable custom servers. See OpenAI's [custom MCP server guide](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

</details>

<details>
<summary><b>Codex</b></summary>

```bash
codex mcp add jobs --url "https://mcp.apify.com/?tools=fetch-actor-details,get-actor-run,get-dataset-items,laptime/google-jobs-scraper,laptime/ats-jobs-scraper"
codex mcp login jobs
```

Or copy [`examples/codex-config.toml`](examples/codex-config.toml) into `~/.codex/config.toml`.

</details>

<details>
<summary><b>Other clients, or a token instead of sign-in</b></summary>

Most clients that support remote MCP servers accept:

```json
{
  "mcpServers": {
    "jobs": {
      "url": "https://mcp.apify.com/?tools=fetch-actor-details,get-actor-run,get-dataset-items,laptime/google-jobs-scraper,laptime/ats-jobs-scraper"
    }
  }
}
```

If your client cannot complete the Apify sign-in, send your Apify token as a header instead, see [`examples/bearer-token-mcp.json`](examples/bearer-token-mcp.json). Copy the token from your [Apify Console integrations page](https://console.apify.com/settings/integrations) and keep it out of shared files. Clients that only run local servers can bridge with `mcp-remote`, see [`examples/claude-desktop-config.json`](examples/claude-desktop-config.json).

</details>

## Use it from code

Each tool is also an [Apify Actor](https://apify.com/laptime?utm_source=github&utm_medium=mcp&fpr=0ojymf) with a REST API, so you can call it from your own code, a pipeline or an automation, without an assistant. Copy your API token from the [Apify Console integrations page](https://console.apify.com/settings/integrations). The input fields are the same ones the assistant uses; each Store page has an **API** tab with the full input reference.

<details open>
<summary><b>Python</b></summary>

```bash
pip install apify-client
```

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("laptime/google-jobs-scraper").call(run_input={"queries": ["software engineer"], "locations": ["New York, NY"], "maxItems": 20})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

</details>

<details>
<summary><b>JavaScript and TypeScript</b></summary>

```bash
npm install apify-client
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('laptime/google-jobs-scraper').call({"queries": ["software engineer"], "locations": ["New York, NY"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

</details>

<details>
<summary><b>HTTP</b></summary>

Start a run and get its results in one request:

```bash
curl -X POST "https://api.apify.com/v2/acts/laptime~google-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["software engineer"], "locations": ["New York, NY"], "maxItems": 20}'
```

This waits up to 300 seconds. For bigger runs, start the run asynchronously and read its dataset when it finishes, see the [Apify API reference](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post).

</details>

<details>
<summary><b>n8n, Make and Zapier</b></summary>

Use Apify's official integration for [n8n](https://docs.apify.com/platform/integrations/n8n), [Make](https://docs.apify.com/platform/integrations/make) or [Zapier](https://docs.apify.com/platform/integrations/zapier), choose the Actor (for example `laptime/google-jobs-scraper`) and pass the same JSON input. Ready-made n8n workflows: [laptimehq/n8n-templates](https://github.com/laptimehq/n8n-templates).

</details>

Other tools: replace the Actor ID with `laptime/ats-jobs-scraper`.

## Example prompts

- *Find data analyst jobs in Amsterdam posted this week, with salaries and apply links.*
- *List every open engineering role at stripe.com and linear.app.*
- *Which companies on Greenhouse are hiring 'AI engineer' right now?*
- *Compare salaries for product designer roles in London and Berlin.*
- *Send me new remote Rust jobs every morning (schedule it).*

## Use cases

- **Job hunting.** Matching roles from every source in one list, with apply links.
- **Recruiting and sales.** Companies that are hiring for a role, as leads.
- **Salary research.** Listed pay ranges by title and city.
- **Labour-market data.** Hiring trends by company, role and location.

## Example output

One row from a real run of [google-jobs-scraper](https://apify.com/laptime/google-jobs-scraper?utm_source=github&utm_medium=mcp&fpr=0ojymf) on Apify (2 December 2026), abridged. Your assistant reads rows like this and answers in plain language.

```json
{
  "title": "Software Engineer, Systems (Games and Interactive Experiences)",
  "companyName": "Meta",
  "location": "New York, NY",
  "salary": "$183,997–$257,000 a year",
  "employmentType": "Full-time",
  "postedAt": "6 days ago",
  "isRemote": false,
  "via": "Indeed",
  "applyLinkCount": 8,
  "query": "software engineer"
}
```

Each tool's Store page lists every field.

## How long requests take

Most Laptime runs finish in seconds, inside the first tool call. Bigger requests keep running on Apify after the call returns, and your assistant checks back until the results are ready, then reads them in pages. The [Job Search MCP skill](skills/jobs/SKILL.md) teaches assistants this flow, along with input recipes for each tool. Claude Code gets it with the plugin.

## Pricing

Pay per result, billed to your Apify account, no start fee. There is no subscription to this repository. Prices on 2 December 2026 (Apify free-plan list prices; paid plans pay less, and each pricing page has the details):

- [Google Jobs](https://apify.com/laptime/google-jobs-scraper/pricing?utm_source=github&utm_medium=mcp&fpr=0ojymf): $2 per 1,000
- [Company career pages](https://apify.com/laptime/ats-jobs-scraper/pricing?utm_source=github&utm_medium=mcp&fpr=0ojymf): $1 per 1,000

Your assistant controls cost through result caps such as `maxItems`. Ask for a small number first, then scale up. Runs that return nothing are not charged.

## Troubleshooting

- **`/mcp` says the server is not authenticated, or its tools could not be fetched.** Select the server and choose **Authenticate**. Other clients show a **Connect** or **Sign in** button.
- **A search returns few jobs.** Widen the location or radius, or drop the date filter.
- **Your assistant says a run is still going.** That is normal for bigger requests. Ask it to keep checking the same run; a new run for the same question is billed again.
- **Your client cannot complete the sign-in.** Use an Apify token header instead, see [Other clients](#client-setup).

## FAQ

**Is there a Google Jobs API?**
Google has no public jobs API. These tools read Google Jobs results and company career pages over MCP or a REST API (see [Use it from code](#use-it-from-code)).

**Does it include LinkedIn jobs?**
Google Jobs shows many LinkedIn listings, and their LinkedIn apply links come with the rows.

**Which AI assistants work with it?**
Any client that supports remote MCP servers, including Claude (claude.ai, Claude Desktop, Claude Code), ChatGPT, Codex, Cursor, VS Code with GitHub Copilot and many more.

**Is it free?**
Apify's free plan includes $5 of usage a month, enough to try every tool. After that you pay per result; see [Pricing](#pricing).

**Is this an official job boards product?**
No. Job Search MCP is an independent product by Laptime and is not affiliated with the platforms it reads.

## Privacy

Requests go to Apify's hosted MCP server and run on your Apify account. Apify's [privacy policy](https://docs.apify.com/legal/privacy-policy) applies. This repository contains configuration and instructions only; it collects nothing.

## More from Laptime

Job Search MCP is built on [Laptime's Apify Actors](https://apify.com/laptime?utm_source=github&utm_medium=mcp&fpr=0ojymf): fast, timed scrapers with pay-per-result pricing. You can also run each tool directly on Apify, from its API, or on a schedule.

- [Instagram MCP](https://github.com/laptimehq/instagram-mcp): Instagram data for your AI assistant.
- [Reddit MCP](https://github.com/laptimehq/reddit-mcp): Reddit for your AI assistant.
- [YouTube Transcript MCP](https://github.com/laptimehq/youtube-transcript-mcp): Video transcripts for your AI assistant.
- [Web Search MCP](https://github.com/laptimehq/web-search-mcp): Search and read the web from any agent.
- [Ad Library MCP](https://github.com/laptimehq/facebook-ad-library-mcp): Ad libraries for your AI assistant.
- [Threads MCP](https://github.com/laptimehq/threads-mcp): Threads for your AI assistant.
- [trendsfetch](https://github.com/laptimehq/trendsfetch): Google Trends for Python, a drop-in pytrends replacement.

## License

[MIT](LICENSE). Platform names are trademarks of their respective owners.
