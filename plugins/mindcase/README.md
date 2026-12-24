# Mindcase

Lets Claude pull live web data for you: LinkedIn, Instagram, TikTok, YouTube, X, Reddit, Google Maps, Amazon, review sites, job boards, SEC filings and more. There are 250+ APIs, and results come back as structured JSON rows.

![Mindcase logo](assets/logo.png)

## What's included

- **The hosted Mindcase MCP server** at https://mcp.mindcase.co/. Nothing runs on your machine.
- **A skill** that shows Claude how to find an API, read its parameters, state the cost and run it.

The server has five tools:

| Tool | What it does | Can cost money |
|---|---|---|
| `search_agents` | Finds the right API for a task | No |
| `list_agents` | Lists every API with its price | No |
| `get_agent_schema` | Shows one API's parameters and an example | No |
| `run_agent` | Runs an API and returns the rows | Yes |
| `fetch_results` | Gets more rows from a run you already made | No |

## Setup

1. Install the plugin.
2. Connect the Mindcase server when Claude asks. In Claude Code, run `/mcp`, choose `mindcase` and select **Authenticate**.
3. Sign in to Mindcase in the browser window and approve access. New users can create an account there. You don't need an API key.

## Example requests

- Find 50 dental clinics in Austin on Google Maps that have no website.
- Pull the last 200 Trustpilot reviews for notion.so and group the complaints.
- Show me insider trades at Apple from the last 30 days.
- Get 10 AI tool directories from Mindcase's free startup directories dataset.

## Cost

Mindcase is a paid service with a prepaid balance. Most APIs charge per row delivered. A few also charge a search fee, per run or per page, which can apply even when a search finds nothing. Optional extras, such as images, can cost more. Some datasets are free. The plugin tells Claude to state the expected cost and wait for your yes before a paid run, unless you already approved it, set a budget, or set up an automated job that asks for the run. Calls refused for bad parameters are not charged. If a run stops partway, you pay for the rows delivered and any search fee. See [pricing for each API](https://mindcase.co/api).

## Data

- **What is sent:** the API you choose and the inputs Claude fills in for it, such as a search term, company or profile URL. The plugin does not read your files or your chat history.
- **Where it goes:** to Mindcase, which runs the request. The privacy policy explains who else processes data.
- **What comes back:** public web data, which can include personal data about real people. You are responsible for using it lawfully.

See the [privacy policy](https://mindcase.co/privacy) and [terms](https://mindcase.co/terms). Mindcase is for people aged 18 or over.

## Troubleshooting

- **"Needs authentication":** sign in again from `/mcp` in Claude Code, or from Connectors in the Claude app.
- **Balance too low:** top up at https://console.mindcase.co/account?tab=billing.
- **The Mindcase tools are missing:** if you also added Mindcase as a connector in your Claude account, sign in to that connector too. In some setups Claude uses it instead of the plugin's own connection.
- **A run is still going:** ask Claude to fetch the results again in a minute. This does not start or charge for a second run.

Help: https://mindcase.co/support or support@mindcase.co. Report security problems to tech@mindcase.co.
