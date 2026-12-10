<!-- file date: 2026-12-10 · committed before publication -->

📌 Our in-memory cache had a five-minute TTL and a 99 percent hit rate. Under the hood it expired every five seconds.

Go feature service on a 12-node Valkey cluster, 4 shards with 2 replicas each. Pod RAM hit 1.3 GiB and p99 sat at 24.7 ms.

🧠 Read the valkey-go source (cluster.go). We had SendToReplicas, a 5s ShardsRefreshInterval and RESP3 client-side caching enabled together. Without a custom selector, the client defaults to

func(_ uint16, replicas []NodeInfo) int

The slot is _. With one replica FastRand(1) returns 0 and the bug sleeps. With two, topology refresh flips a coin across all 16,384 slots every 5s.

The client's LRU lives per TCP connection, not per client. Every 5s half the slots jumped to the other replica, pulled the same hot keys again and stored duplicates in pod RAM. Once full, synchronous eviction under mu.Lock stalled parallel reads.

💡 Fix was a deterministic O(1) ReadNodeSelector (1 + slot % replicas) plus DisableCache where CSC was unused
- pod RAM fell 58 percent (1.3 GiB to 520 MiB) even after tripling the cache cap to 96 MiB
- p99 dropped from 24.7 to 9.65 ms and CPU halved

#golang #valkey #redis #backend #highload

---

Gemini Banana prompt:

Wide 16:9 landscape 2D cartoon technical illustration, clean dark outlines, warm soft beige studio background, expressive cute light-blue Go gopher mascot (rounded body, two little front teeth, round eyes), LinkedIn-professional tech comic style. Keep text labels FEW, LARGE, and SPELLED PERFECTLY. Left/Center: a colorful spinning carnival wheel at the top labeled "FastRand(2)" with a stopwatch tag "every 5s", and a small crumpled paper tag "_ slot" falling into a tiny bin; arrows bounce back and forth between two server cabinets labeled "Replica 1" and "Replica 2", each with its own glass memory box labeled "per-conn LRU" stuffed full of duplicate glowing blocks ("x2") and locked with a heavy padlock labeled "mu.Lock", while a wall monitor above cheerfully shows "Hit Rate 99%". Right side: the blue Go gopher happily bolting a solid steel rail track labeled "1 + slot % replicas" into place, next to a pinned sticky note reading "RAM -58%" and "p99 9.65 ms" with a green checkmark. Small neat handwritten signature "ggranj" in the bottom-right corner. No extra watermarks or cluttered tiny text.
