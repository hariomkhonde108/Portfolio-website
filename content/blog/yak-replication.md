---
title: "Building YAK: Leader Leases and a High Water Mark in ~200 Lines of Python"
date: 2026-12-03
draft: false
tags: ["Distributed Systems", "Python", "Redis", "Kafka"]
summary: "How YAK, a tiny Kafka-style broker, decides who may accept writes, when a message counts as committed, and what still breaks."
---

YAK ("Yet Another Kafka") is a small message broker my team built to understand what Kafka actually does under the hood. It has two FastAPI brokers, a Redis instance for coordination, and a producer and consumer that discover the leader on their own. The source is on [GitHub](https://github.com/hariomkhonde108/Yet_Another_Kafka-YAK).

This post covers the two ideas the whole design rests on: **a leader lease** that decides who is allowed to accept writes, and **a high water mark (HWM)** that decides which messages consumers are allowed to see. Then I'll go through what's still wrong with it, because that's where most of the learning was.

## The setup

```
producer ──POST /produce──▶  Broker 1 (leader) ──POST /internal/replicate──▶ Broker 2 (follower)
                                  │                                              │
                                  └────────── Redis: yak:leader, yak:hwm ────────┘
consumer ──GET /consume───▶  leader (returns messages up to HWM)
```

Each broker stores messages in an append-only JSON Lines file. Every entry gets an increasing offset starting at 1.

## Idea 1: only the lease holder can write

Two brokers both accepting writes would let their logs diverge. YAK prevents that with a single Redis key used as a lease:

```python
def try_become_leader(broker_ip):
    # SET key value NX EX ttl: atomic "claim it if nobody holds it"
    return r.set(LEASE_KEY, broker_ip, nx=True, ex=LEASE_TTL)
```

`NX` means the set only succeeds if the key doesn't exist, and `EX` gives it a 5-second TTL. A leader runs a background thread that renews the lease every `TTL / 2` seconds. If the leader process dies, nobody renews it, the key expires, and the follower (which polls once a second) claims it with the same atomic `SET NX`.

The lease is also checked on the write path itself:

```python
@app.post("/produce")
async def produce(req: Request):
    if get_current_leader() != BROKER_IP:
        raise HTTPException(status_code=403, detail="Not the leader")
```

So a broker that *thinks* it's leader but has lost the lease rejects writes instead of accepting them.

## Idea 2: a message is committed only after the follower has it

The produce path is three steps:

1. Append the message to the leader's local log.
2. Send it to the follower and **wait** for `{"ack": true}`.
3. Only then advance the high water mark in Redis to that offset.

If replication fails or times out (3 seconds), the producer gets a `500` and the HWM doesn't move.

Consumers only ever read up to the HWM:

```python
@app.get("/consume")
async def consume():
    hwm = get_high_water_mark()
    return {"messages": read_upto_offset(hwm), "hwm": hwm}
```

This is the same rule Kafka uses: a consumer must never see a message that could disappear if the leader dies. Anything below the HWM exists on both brokers, so it survives losing either one.

The consumer stores its own offset in a local file and saves it after *each* message it processes. If it crashes halfway through a batch, it re-reads at most one message instead of skipping any.

## Clients find the leader themselves

Neither the producer nor the consumer has the leader hardcoded. They ask each broker's `/metadata/leader` endpoint, and if they hit a follower and get a `403`, they rediscover and retry. That's what makes failover invisible to clients. After the old leader's lease expires, the next request just goes to the new one.

## What's still wrong (the honest part)

Building it was the easy half. Working out why it isn't actually safe taught me more.

**1. Renewing the lease is a race.** Renewal does a `GET`, compares the value, then does a `SET`. Those are two separate commands. If the lease expires between them and the follower claims it, the old leader's `SET` overwrites the new leader's claim. The fix is a compare-and-set in one step: a small Lua script (`if redis.call('GET', k) == me then return redis.call('SET', k, me, 'EX', ttl) end`), or Redis 7's `SET … GET` pattern.

**2. Checking the lease doesn't fence the write.** `/produce` checks the lease *before* doing the work. A leader that pauses (GC, a slow disk, a laptop going to sleep) can pass the check, lose the lease, and then still append and replicate. Real systems fix this with a **fencing token**: an epoch number that increases with every new leader and is attached to every write, so followers reject writes from an old epoch. Kafka's equivalent is the leader epoch.

**3. Uncommitted entries are never cleaned up.** The leader writes to its own log *before* replicating. If replication fails, that entry stays in the leader's file above the HWM. Consumers never see it, but the two logs have now diverged, and the next offset numbers won't line up. Kafka handles this by **truncating to the HWM** when a broker rejoins as a follower. YAK has no such step yet.

**4. The HWM lives in Redis, not on the brokers.** That's easy to reason about, but it makes Redis a single point of failure for both leader election *and* commits. If Redis goes down, nothing can be produced or consumed.

**5. Exactly one follower, hardcoded.** "Wait for the follower" works with two brokers. With N brokers you need an in-sync replica set (ISR) and a rule like "commit once a majority has it", which is basically where Raft starts.

## What I'd do next

- Move lease renewal into a Lua compare-and-set script.
- Add a leader epoch to every replicated write, and make followers reject stale epochs.
- Truncate a follower's log to the HWM when it (re)joins.
- Measure it: produce latency with and without replication, and the time from killing the leader to the first successful write on the new one. Failover should be roughly bounded by the 5-second TTL plus the 1-second poll interval, but I want measured numbers, not estimates.

Writing this up made it clear that "fault-tolerant" means very little until you list the faults you *don't* handle. That list is now the roadmap.
