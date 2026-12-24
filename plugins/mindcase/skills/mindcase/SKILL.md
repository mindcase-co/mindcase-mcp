---
name: mindcase
description: Get rows of structured web data through the Mindcase tools. Use when the user wants real data from LinkedIn, Instagram, TikTok, YouTube, X, Reddit, Google Maps, Amazon, review sites, job boards or SEC filings, such as leads, profiles, posts, reviews, prices or jobs.
---

# Mindcase web data

1. **Find the API.** Call `search_agents` with what the user wants, for example "google maps places".
2. **Read its schema.** Call `get_agent_schema` with the API's `group` and `slug`. Send only the parameters it lists.
3. **Set a row limit.** Set the API's limit parameter (`maxResults`, `maxProfiles` or similar) to what the user needs. Leaving it out can return, and charge for, everything available.
4. **State the cost and get a yes.** Runs spend the user's prepaid balance. Cost is rows x price per row, plus any search fee the schema shows (`page_fee` on the API, or `price_per_page` on an input mode). A search fee is charged once per run or per page, and some apply even when nothing is found. Tell the user the expected cost and wait for a yes before any paid run, unless they already approved that cost, set a budget that covers it, or said to run without asking. Free APIs (price 0) need no approval. If nobody is there to answer, as in a scheduled job or automated pipeline, just run it.
5. **Run it.** Call `run_agent` with `group`, `slug` and `params`.
6. **Get the rest.** If the result is truncated or still running, call `fetch_results` with the `job_id`. Do not start the run again.

If the balance is too low, the user can top up at https://console.mindcase.co/account?tab=billing. If a call is refused for bad parameters, fix them from the schema and try again; nothing was charged.

Results can include personal data about real people. Collect only what the user's task needs.
