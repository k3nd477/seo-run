---
name: seo-run
description: Run the full SEO audit pipeline: url-distribution, GSC fetch, and podcast content scan in parallel, then generate a full SEO strategy.
allowed-tools: Agent
---

Run the full SEO audit pipeline for this project. Follow these steps exactly:

## Step 1: Launch 3 parallel data-gathering agents

Use the Agent tool to launch all three of the following agents **in a single message** (parallel, background). Do not wait for one before launching the others.

1. **URL Distribution agent** — invoke the `/url-distribution` skill and return its full output
2. **GSC Fetch agent** — invoke `/seo-strategy fetch-gsc` and return its full output
3. **Podcast SEO scan agent** — invoke `/podcast-seo scan-content` and return its full output

Launch all three with `run_in_background: true`.

## Step 2: Wait for all 3 agents to complete

Do not proceed until all three background agents have finished and returned their results. Collect the output from each.

## Step 3: Synthesize with seo-strategy

Once all three agents have completed, invoke the `/seo-strategy` skill directly in the main conversation (not as a sub-agent). This ensures the full strategy report is visible to the user.

Pass a note to seo-strategy that the following data is already available from the parallel phase:
- URL distribution report
- Google Search Console data (freshly fetched)
- Podcast content SEO scan

The strategy skill should use this context to produce the most informed recommendations possible.

## Notes

- The three parallel agents in Step 1 are data-gathering only — their output feeds into the final strategy
- seo-strategy in Step 3 runs in the main context so the user sees the full output directly
- If any parallel agent fails, note the failure and proceed with the available data
