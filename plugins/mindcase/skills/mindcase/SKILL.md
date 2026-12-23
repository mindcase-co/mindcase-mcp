---
name: mindcase
description: Get rows of structured web data through the Mindcase tools. Use when the user wants real data from LinkedIn, Instagram, TikTok, YouTube, X, Reddit, Google Maps, Amazon, review sites, job boards or SEC filings, such as leads, profiles, posts, reviews, prices or jobs.
---

# Mindcase web data

1. **Find the API.** Call `search_agents` with what the user wants, for example "google maps places".
2. **Read its schema.** Call `get_agent_schema` with the API's `group` and `slug`. Send only the parameters it lists.
3. **Set a row limit and give the cost.** Cost is rows x price per row, plus a search fee on a few APIs. Set the API's limit parameter (`maxResults`, `maxItems` or similar) to what the user needs. Tell the user the expected cost and get a yes before a large run.
4. **Run it.** Call `run_agent` with `group`, `slug` and `params`.
5. **Get the rest.** If the result is truncated or still running, call `fetch_results` with the `job_id`.

If the balance is too low, the user can top up at https://console.mindcase.co/account?tab=billing. If a call is refused for bad parameters, fix them from the schema and try again; nothing was charged.
