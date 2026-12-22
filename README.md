# Trendwave

**[Open Trendwave](https://trendwave-yt.pages.dev/)** · 108 countries and regions · No sign-in

My YouTube homepage knows my taste. I built Trendwave because I wanted to know **what I was missing in other parts of the world.**

Pick a country to explore its YouTube chart. Many charts now feature **100+ videos**. Each video appears once, and the list ends when we run out of results for that region.

[![Trendwave’s India chart sorted by Fastest rising. Video number 82 leads with nearly 6 million views gained in 24 hours.](preview.svg)](https://trendwave-yt.pages.dev/?country=IN)

*Illustration of India’s chart on December 22, 2026. The video ranked #82 picked up 5.97 million views worldwide in a day. That put it first in Fastest rising. The badge still shows its regional rank.*

## Explore the charts

| What do you want to know? | What to try |
| --- | --- |
| What just made the chart? | Select **New entries** to see videos that joined since the previous daily update. |
| What’s taking off? | Sort by **Fastest rising** to see which videos gained the most worldwide views in 24 hours. |
| What’s popular locally? | Choose **Chart rank**. Switch to **Most viewed** to compare worldwide totals, or **Newest** for recent uploads. |
| Where’s that video? | Filter by category or search titles and channels across the full chart, including videos you haven’t scrolled to yet. |

Bookmark videos in **Saved** or share a country link. Bookmarks and country preferences stay in your browser.

## Jump to a country

These counts are from December 22, 2026. Each link opens the current chart.

| Chart | Videos | New entries |
| --- | ---: | ---: |
| [India](https://trendwave-yt.pages.dev/?country=IN) | 122 | 61 |
| [United States](https://trendwave-yt.pages.dev/?country=US) | 116 | 71 |
| [Bangladesh](https://trendwave-yt.pages.dev/?country=BD) | 109 | 13 |
| [Pakistan](https://trendwave-yt.pages.dev/?country=PK) | 113 | 21 |
| [United Kingdom](https://trendwave-yt.pages.dev/?country=GB) | 124 | 87 |
| [Japan](https://trendwave-yt.pages.dev/?country=JP) | 124 | 75 |

## How Trendwave ranks videos

Trendwave combines public regional video and music charts from [ChartsList](https://chartslist.com/youtube/) and [TrendTube](https://trendtube.adaptivemind.tech/api-docs). Regional position carries the most weight. New entries and videos gaining views quickly get a boost. View counts measure worldwide activity.

When a video appears in both the Indian and US feeds, Trendwave keeps it where it ranks more strongly. If a refresh fails, a dated copy of the same country’s chart can take its place.

Trendwave caches recent results and loads more videos as you scroll. Switch countries and the page ignores late responses from the previous chart.

---

I built Trendwave with HTML, CSS and JavaScript. Codex helped with implementation and testing. The [live site](https://trendwave-yt.pages.dev/) runs on Cloudflare Pages. This repository contains the showcase and illustration. The app source stays private.
