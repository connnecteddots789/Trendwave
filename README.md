# Trendwave

**[Open Trendwave](https://trendwave-youtube.weedyhull32.chatgpt.site/)** · [India](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=IN) · [United States](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=US) · [Bangladesh](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=BD) · [Pakistan](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=PK)

My YouTube homepage is good at showing me more of what I already watch. I built Trendwave to answer a different question. **What are people watching elsewhere?**

Choose from 108 countries and regions to explore up to 25 ranked videos per chart. No account required.

[![Illustrated Trendwave preview showing the India chart, category filters and four ranked videos](preview.svg)](https://trendwave-youtube.weedyhull32.chatgpt.site/)

*Illustration based on a snapshot of the India chart. Open the live site for current rankings.*

## Try it

1. Open [India](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=IN) and [the US](https://trendwave-youtube.weedyhull32.chatgpt.site/?country=US) in separate tabs. See which videos appear on both charts.
2. Choose a category or search the current chart for a channel.
3. Sort by **Most viewed**. The rank badges stay in place so you can see how worldwide views differ from regional popularity.
4. Bookmark a video to keep it in this browser, or share the page URL to send someone the same country chart.

## What the numbers mean

[TrendTube’s public API](https://trendtube.adaptivemind.tech/api-docs) supplies regional rankings and worldwide view counts. Its [charts refresh several times a day](https://trendtube.adaptivemind.tech/tools). “Checked” shows when Trendwave retrieved the data. The time beside each video shows when it was uploaded.

## Under the hood

- **Country checks.** If the feed returns a different region than the one requested, Trendwave rejects the response. It shows a dated copy of the requested chart when available or explains that the chart is unavailable.
- **Caching.** A serverless worker combines simultaneous requests for the same chart. The browser remembers recent results and checks for updates while the page is open.
- **Local bookmarks.** Saved videos and country preferences stay in the browser. Trendwave never needs access to your YouTube account.

I built the interface with HTML, CSS and JavaScript and used Codex to help implement and test it. This repository contains the project overview and illustration. The [live website](https://trendwave-youtube.weedyhull32.chatgpt.site/) is public, and the development repository is private.
