# LinkedIn posts — Georgii Sokolov

Plain-text archive of my LinkedIn posts, kept here as a public, timestamped record of authorship. Every post is my own work and describes my own engineering experience. Texts are the versions I wrote locally before posting; the published versions may differ in small edits. Images were generated from the prompts included in the posts; `drafts/` holds the working files for two posts where several variants were written before one went live.

Author: Georgii Sokolov · [LinkedIn](https://linkedin.com/in/georgii-sokolov-go/) · License: see [LICENSE.md](LICENSE.md)

| # | file date | post | file | image |
|---|---|---|---|---|
| 00a | 2026-02-13 | Hi! Today I want to share my significant project that I'm undoubtedly very proud of and glad to be working on. | [00a-catboost.md](posts/00a-catboost.md) |  |
| 00b | 2026-02-13 | Ever wondered how a system can turn a user's browsing history into spot-on recommendations, seemingly out of thin air? | [00b-onnx.md](posts/00b-onnx.md) |  |
| 01 | 2026-01-23 | Why Our Team is Considering Switching from Redis to Valkey: Real Performance Data and Perspectives | [01-post.md](posts/01-post.md) |  |
| 02 | 2026-01-23 | Safe service migration with feature flags: Switching traffic without fear | [02-post.md](posts/02-post.md) |  |
| 03 | 2026-02-05 | Canary releases with Argo: How to deploy to prod without sleepless nights | [03-post.md](posts/03-post.md) |  |
| 04 | 2026-02-05 | Canary release, part 2: The replica scaling trap | [04-post.md](posts/04-post.md) |  |
| 05 | 2026-02-08 | Your service is throttled at 40% CPU. The problem isn't your code. | [05-cpu-throttling.md](posts/05-cpu-throttling.md) | [png](images/post05.png) |
| 06 | 2026-02-16 | Go is my main tool. But I've always wanted to understand what's happening around it. | [06-infra.md](posts/06-infra.md) | [png](images/post06.png) |
| 07 | 2026-02-19 | I started building ONNX inference into an existing Go service. The task sounded simple. It wasn't. | [07-onnx-start.md](posts/07-onnx-start.md) | [png](images/post07.png) |
| 08 | 2026-02-19 | CatBoost tells you what it needs. ONNX gives you raw metadata and wishes you luck. | [08-onnx.md](posts/08-onnx.md) | [png](images/post08.png) |
| 09 | 2026-02-20 | Apple patched an actively exploited zero-day. To get the fix, you need the new major OS. On any device. | [09-apple-cve.md](posts/09-apple-cve.md) | [png](images/post09.png) |
| 10 | 2026-03-12 | I was debugging a CPU throttling issue in a ranking service. My product lead's first question wasn't technical. | [10-business-mindset.md](posts/10-business-mindset.md) | [png](images/post10.png) |
| 11 | 2026-04-28 | Side projects as gym (drafts file, one variant went live) | [11-side-projects.txt](drafts/11-side-projects.txt) | [png](images/post11.png) |
| 12 | 2026-04-26 | I left an unauthenticated SOCKS5 port open for one night (drafts file) | [12-solana-bot.txt](drafts/12-solana-bot.txt) | [png](images/post12.png) |
| 13 | 2026-05-13 | Wired Prometheus + Loki into a personal Go service this week. Three pitfalls, none of them in any tutorial. | [13-grafana-diy.md](posts/13-grafana-diy.md) | [png](images/post13.png) |
| 14 | 2026-06-26 | Our Redis cluster collapsed under MULTI/EXEC transactions. We never wrote any. | [14-csc-incident.md](posts/14-csc-incident.md) |  |
| 15 | 2026-10-08 | Your timeout covers waiting for an answer. It doesn't cover waiting for a place in the queue. | [15-ring-queue.md](posts/15-ring-queue.md) |  |
| 16 | 2026-10-17 | [The experiment ended a week ago. Its network call didn't.](https://www.linkedin.com/feed/update/urn:li:activity:7517195420394151937) | [16-ab-critical-path.md](posts/16-ab-critical-path.md) |  |
| 17 | 2026-10-27 | [10% of products came back with empty features. No logs, no metrics, two hours.](https://www.linkedin.com/feed/update/urn:li:share:7520892406976786433/) | [17-debug-endpoint.md](posts/17-debug-endpoint.md) |  |
| 18 | 2026-11-11 | [A week of latency spikes every five minutes across three services. The managed Valkey behind them looked healthy on Grafana. It was not.](https://www.linkedin.com/feed/update/urn:li:activity:7525976378140348416/) | [18-valkey-main-thread.md](posts/18-valkey-main-thread.md) | [png](images/post18.png) |
| 19 | 2026-11-17 | [A Go service throttled by CFS at 25 percent CPU. More cores did not help. One env var did.](https://www.linkedin.com/feed/update/urn:li:activity:7528435061029904384/) | [19-gomaxprocs-headroom.md](posts/19-gomaxprocs-headroom.md) | [png](images/post19.png) |
| 20 | 2026-12-10 | [Our in-memory cache had a five-minute TTL and a 99 percent hit rate. Under the hood it expired every five seconds.](https://www.linkedin.com/feed/update/urn:li:activity:7536766718971654144/) | [20-valkey-replica-cache.md](posts/20-valkey-replica-cache.md) | [png](images/post20.png) |
| 21 | 2026-12-24 | [Scoring a 4,000-item batch with CatBoost in Go looked simple on the surface. Under the hood one Predict call crossed the cgo boundary 20,008 times before tree evaluation even started.](https://www.linkedin.com/feed/update/urn:li:activity:7541831935476776961/) | [21-catboost-go.md](posts/21-catboost-go.md) | [png](images/post21.png) |

`file date` is the date of the local file; publication dates and links are added by hand.

## Authorship and timestamps

Every text here is my own, written from my own production work. Three independent records back the dates:

- **Git history** - each post is committed before it is published on LinkedIn; commits from 2026-10-18 on are SSH-signed.
- **OpenTimestamps** - `proofs/` holds a `.ots` proof for every file, anchoring its hash in the Bitcoin blockchain. Verify with `ots verify -f posts/16-ab-critical-path.md proofs/posts/16-ab-critical-path.md.ots` (client: `pip install opentimestamps-client`). A fresh proof shows "pending" for a few hours, then `ots upgrade` completes it.
- **Wayback Machine** - independent snapshots: [this repo, 2026-10-18](https://web.archive.org/web/20261018125416/https://github.com/ggranj/linkedin-posts), [post 16 on LinkedIn, 2026-10-18](https://web.archive.org/web/20261018125252/https://www.linkedin.com/feed/update/urn:li:activity:7517195420394151937), [post 17 on LinkedIn, 2026-10-29 (archive.ph)](https://archive.ph/8fKhm), [this repo, 2026-10-29](https://web.archive.org/web/20261029134330/https://github.com/ggranj/linkedin-posts), [post 19 on LinkedIn, 2026-11-17 (archive.ph)](https://archive.ph/ciK35), [post 20 on LinkedIn, 2026-12-10 (archive.ph)](https://archive.ph/h02dd), [post 21 on LinkedIn, 2026-12-24 (archive.ph)](https://archive.ph/NzNUV).

Reuse is governed by [LICENSE.md](LICENSE.md) (CC BY-NC-ND 4.0): share with attribution, no changes, no commercial use.
