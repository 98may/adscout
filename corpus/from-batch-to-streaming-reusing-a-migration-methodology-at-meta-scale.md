---
title: 'From Batch to Streaming: Reusing a Migration Methodology at Meta Scale'
source_url: https://engineering.fb.com/2026/12/14/data-infrastructure/from-batch-to-streaming-reusing-a-migration-methodology-at-meta-scale
company: meta
date: '2026-12-14'
evidence_tier: 2
language: en
track: modeling
full_text: complete
---

- We’re sharing how we applied the methodology we recently used to migrate Meta’s data ingestion system to the migration of our ads ranking data pipelines.

- This post covers what we reused, what we had to build from scratch, and where we see opportunities to make the next migration easier still.

In our previous post, we shared how we migrated Meta’s data ingestion system to a new architecture without disrupting the teams that rely on it. The methodology came down to a few ideas: give every job a clear migration lifecycle, define objective success criteria, test new jobs side by side with old ones, automate the process, and plan migrations in batches.

A few months later, we got to test whether that methodology works for a very different kind of system — the real-time data pipelines behind ads ranking. Ads ranking is how Meta decides which ads to show each person. Machine learning models score candidate ads using signals about recent activity, such as which ads someone engaged with in the past hour or week. Those signals need to stay fresh, so they are computed continuously by streaming pipelines.

## Why We Migrated Our Ads Ranking Data Pipelines

Our real-time pipelines run on XStream, Meta’s stream processing platform. (For background on how Meta runs stream processing at scale, see the paper, “ Turbine: Facebook’s Service Management Platform for Stream Processing .”) Many of these pipelines are stateful. To compute a signal like “how many times did this person interact with this kind of ad in the past week” a pipeline has to remember what it has already seen. That memory, the pipeline’s state, used to live in ZippyDB , Meta’s distributed key-value database. Every time the pipeline looked something up or updated it, it made a request over the network.

Stream processing workloads exhibit high locality. Each pipeline reads and updates the same keys over and over. A general-purpose remote database is built to serve many different access patterns well, so it handles this one like any other, with a network request for every lookup and update, and capacity reserved per shard for peak load. That capacity is maintained whether or not it’s fully used. At our scale, and especially for large pipelines, that added up to a significant share of overhead. It also made every new real-time signal more resource intensive to launch.

The XStream team built an alternative. Each pipeline now keeps its state on the local disk of the machine it runs on, using the open-source RocksDB storage engine, and periodically backs that state up to cloud storage. If a machine fails, the pipeline restores from the most recent backup. This fully leverages the high locality of stream processing database access, reducing the amount of storage needed.

The new system was ready. The hard part was moving hundreds of live pipelines onto it without any downtime.

## Same Methodology, Different Problem

The two migrations share important traits. In both, the output shouldn’t change; only the machinery underneath does. The main risk isn’t a crash but subtly wrong data, which is why both need data-level checks. And both involve far too many jobs to check by hand.

There are five big differences, though:

- There’s no finish line: A batch job produces a daily or hourly table that is either right or wrong. A streaming pipeline never stops, so there’s no natural moment to compare results.

- Two pipelines rarely agree exactly: Two live pipelines processing the same stream are usually a few seconds apart, so their latest results can differ slightly even when both are correct.

- New pipelines need time to warm up: A new pipeline that counts the past week of activity isn’t useful until it has seen a week of data.

- Health checks are complex: A pipeline’s status tells you whether it is running, not whether its output is complete and correct. So every judgment came from the data each pipeline actually produced, not from its status alone.

- Pipelines come in several kinds: XStream runs several kinds of pipelines that compute and deliver results differently. They differ in where they send results (some feed several destinations at once, and a copy has to reproduce every one), how they record time, and where their output shows up downstream. A single rule rarely fit them all, so every step, from turning off the original’s output to deciding whether two results match, had to adapt to the kind of pipeline it was handling.

So we kept the overall process and rebuilt the parts that depend on time and on the kind of pipeline.

## What We Reused

### A Clear Migration Lifecycle

We carried over the migration lifecycle idea from our data ingestion migration . Every job went through three phases: shadow, reverse shadow, and cleanup. It moved to the next phase only after its output matched the old system exactly, with no slowdown and no extra resource use, for several days in a row. We kept all three phases for this migration. What changed is how each phase works, because streaming pipelines behave differently from batch jobs.

What carried over: A copy of each pipeline runs on the new system and reads the same live data as the original, while the original keeps serving everyone. We compare the two, and the copy moves on only after the checks stay clean for several days in a row.

What changed: The checks are different. The shadow pipeline needs to warm up before the checks can start. Two live pipelines are always a few seconds apart, so their results rarely match exactly at any given moment. We explain how we judge correctness instead in “Checking Correctness Without an Exact Match” below.

What carried over: The two pipelines swap roles during cutover. The copy takes over, and the original keeps running alongside it, so we can keep comparing them and switch back without rebuilding anything.

What changed: Last time, the old job simply started writing to the shadow table. Here, because both pipelines write continuously, the handover itself needed a new design, described in “A Clean Cutover” below. Switching back also changed; “Rolling Back Safely” below explains how.

What carried over: Once the two pipelines have agreed for long enough, we retire the original. This is the only step that can’t be undone.

The key property is that the original pipeline keeps running until the end, so until the last step, undoing a migration needs no rebuilding. The only irreversible step, retiring the original, comes only after the new pipeline has been serving real traffic cleanly for a week on its own.

### Automation and a Shared View

Last time, we learned that spreadsheets can’t track thousands of moving parts. We used the same two kinds of tools again. A command-line tool performs every stage change, checks that it’s safe first, and records it. A dashboard shows every pipeline’s stage and health, so engineers and leadership see the same picture. Engineers still approve each promotion, and starting a rollback is a single command.

### Planning Capacity in Batches

Running a copy of every pipeline means maintaining two versions of it for a while. The copy needs its own compute and storage, and while it warms up, the original also copies every state change into a separate backup store, so there is always something to roll back to. After the cutover, the original is designed to keep running in the background for at least a week, still holding its full state in the old database.

That safety window is a real trade-off. As long as the original stays warm, rolling back needs no rebuilding, but every extra day means maintaining two systems. So we planned in batches again. This time, we grouped pipelines by type and by how much history they need, from about a week up to a month, because that number decides how long a copy takes to warm up: A new copy starts empty and has to build a full window before its output can match.

We started with the groups due first, and with the smallest pipelines inside each group, so we could prove the process quickly. Then we sized capacity for later groups from what the running copies actually used, plus headroom, since later pipelines did not always look like the early ones.

## What We Built From Scratch

### A Clean Cutover

If we had batch data, switching over would be easy: The old system writes today’s data, and the new one writes tomorrow’s. A streaming pipeline, however, writes results continuously to a store that ranking models read in real time. And two live pipelines are never in perfect step; one may be a few seconds or even minutes behind the other. We needed a handover in which every result is written by one pipeline or the other, no matter how far behind either one is running.

To solve this, we pick a cutover time. The cutover time refers to when events happened, not to the wall clock. Each pipeline produces results for windows of time, and each one checks every result against the cutover time on its own: The original drops any result for a window that ends after the cutover, and the new pipeline drops any result for a window that ends before it.

Think of two mail carriers splitting a route by postmark. One delivers every letter postmarked before Monday, and the other delivers every letter postmarked Monday or later. Because each letter carries a single postmark, exactly one carrier is responsible for it, regardless of how quickly either carrier works. The cutover applies the same principle to pipeline output:

- Every result has an owner. Each result is labeled with the time its events happened, so it falls on one side of the cutover or the other, and the pipeline responsible for that side writes it. The migration tool does not turn off the original pipeline’s writes until the cutover time has passed, so the original always completes its side.

- The two sides overlap only at the cutover itself. The original writes only results labeled at or before the cutover, and the new pipeline writes only results labeled at or after it, so a result labeled exactly at the cutover is written by both, deliberately, as a safety margin; both compute it from the same events.

- Processing lag does not move the boundary. A pipeline that is running behind writes its results later, but because the boundary is defined by when events happened rather than by the clock on the wall, the division between the two pipelines stays fixed.

- Results at the boundary correct themselves. Around the cutover, both pipelines can write the same user’s data, and the store keeps whichever write arrives last, not whichever is newer. If the original is running behind, its last result from before the cutover can arrive after the new pipeline’s first result and replace it. That value is stale, not wrong: it was correct as of its own time and is missing only that user’s events from the gap between the two pipelines. The lag and data quality checks that gate the cutover keep the two pipelines close in step, so that gap stays small. Because every update recomputes the user’s entire time window from the raw events, the user’s next update, now written only by the new pipeline, restores the complete value, and no data is lost.

After the cutover, the original pipeline keeps running in the background as a dry run. It still processes every event and keeps its state current, and it still logs exactly what it would have written; it just no longer writes to the store that ranking models read. That gives us two things. If anything goes wrong, switching back needs no rebuilding, because the original is fully up to date. And we can keep comparing the new pipeline against the original’s log even after the cutover. Because every write records which pipeline made it, we can check afterward for gaps or overlaps.

### Checking Correctness Without an Exact Match

In our previous migration, success meant a 100% match between old and new. That’s impossible here, because two live pipelines are rarely in perfect step. Compare them naively and you see differences everywhere, and real bugs get lost in the noise.

So we changed what we compare. Two live pipelines are almost never looking at the same moment, so we judge values only where both pipelines wrote the same user at nearly the same instant. Measured on our pipelines, at the same instant the old and new outputs almost always agree; differences grow only with the time gap between them. We allow at most 2% of compared users to differ in any hourly check, with a minimum number of comparisons for the hour to count.

We chose 2% from measurement: Over 30 days, 98.5% of hourly checks on healthy pipelines stayed under 2%, and 99.7% of users had matching values. That small remainder is what a correct pipeline produces when the two pipelines write a moment apart. A healthy pipeline can briefly cross 2% when a few users land on that timing edge, but it drops back within a few checks; a pipeline that stays above 2% points to a real problem.

Everything else is checked for coverage rather than value: Every user the original writes must also appear in the new pipeline. The checker compares one time slice at a time, so a small allowance covers records whose partner falls just outside the slice.

Every week, thousands of users on a typical pipeline get an exact value comparison, and on healthy pipelines, 99.8% to 100% of them match. Every other user the original writes is checked for presence, and more than 99.7% of them also appear in the new pipeline.

We also watch simpler signals alongside the comparison: Is the new pipeline keeping up, and is it writing about as much as the original? The write-volume check catches a copy that quietly drops part of its output, a failure the value comparison alone could miss.

Every one of these checks fought the clock. When one pipeline runs even a few minutes behind the other, the edges of every comparison window slice its records in half, and a perfectly healthy pipeline looks like it is losing data. We could not simply widen the window: our fast log keeps full detail for only about 90 minutes, and the complete copy arrives two days late, so every verdict is a trade between fresh and complete.

Even time itself was not consistent. One family of pipelines stamps records with the wall clock, another with a logical time, so the same rule cannot judge both. The sparsest pipelines produce so little in an hour that there is nothing to judge at all. A checker that quietly called that a pass would wave a broken pipeline straight through, which is why “not enough data” had to become a verdict of its own.

The most important lesson was that “no verdict” must be its own result. If a check accidentally compares two empty datasets, everything matches, and a broken pipeline passes. Every check now requires a minimum amount of data before it can say yes. When an hour is too thin to judge, we look deeper: A slower check reads a full day of the complete log, and for the sparsest pipelines it adds up earlier days, judging each day on its own so a clean history can never hide a bad day.

Because every verdict was backed by per-pipeline evidence, we could tell a problem with the migration apart from an issue already present in the original, and route each to the right owner.

### Rolling Back Safely

A cutover is only safe if you can undo it. In a streaming system, that is harder than it sounds. By the time a problem shows up, the original pipeline has stopped writing, and the live stream has moved on without it.

So we prepare the way back before we need it. While the new copy is still warming up, the original pipeline also saves its memory to a separate backup database, drawn from a shared pool owned by the migration tool. The tool won’t let the copy start writing results until that backup has been filled for at least one full history window, such as a week for a pipeline that counts the past week. That way, the original always has a complete starting point to return to.

When the copy starts writing, the backup pauses and the tool records exactly when. If something then goes wrong, rolling back is a single command that can target one pipeline or a whole batch:

- The copy stops writing results, and the original immediately takes over again. The original’s own state never stopped updating, so its results are correct from the first write.

- The tool repairs what the copy wrote. A temporary backfill job starts from the backup, replays every event since the copy began writing, and rewrites those results with the original’s values. Until a user’s result has been rewritten, either by this repair or by the original’s next update for that user, readers can still see the value the copy wrote. The backfill has to reprocess every event from the moment the copy started writing up to the rollback. The longer the copy was writing, the more events there are to reprocess, so the repair takes longer.

- Only after the repair completes does the backup start saving again. The migration returns to the first stage, so it has to earn its promotion again.

## Toward Reusable Migration Tooling

Side by side, the migration tools for data ingestion and stream processing do mostly the same things.

Both tools group work into batches. Both move each job through a fixed set of stages and promote a job only when its checks pass. Both can undo any step before the last one, and both record every action so everyone sees the same progress. They also share the same safety valves: a dry run that shows what would happen without changing anything, and a way to set a single job aside while someone investigates.

Only a few parts differ. Each system has its own way of deciding whether the new version is correct. The ingestion tool expects an exact match on each day’s table, while the streaming tool compares against normal variation. Each also has its own way of handing over from old to new. And the streaming tool applies changes differently. Instead of acting right away, it records the stage a job should be in, and a background process makes the change and confirms it worked. That makes it safe to retry when something goes wrong partway.

That points to a shared migration framework we can build. The framework would own everything the two tools have in common: batches, stages, the gate that holds a job until its criteria pass, the one-command rollback, progress tracking with a dashboard, and the safety valves, all using the record-then-confirm approach.

A team starting a new migration would write only three pieces specific to its system:

- Promotion criteria (what a job must pass before moving to the next stage).

- How to move a job forward to the next stage (including the cutover).

- How to move it back to an earlier stage when something goes wrong.

The ingestion tool already has the beginning of this design, a common step runner that asks each system just two questions: “Is this job ready?” and “How do I move it?” Building on that would give the next team a working, tested migration process on day one.

## Acknowledgements

This migration was a joint effort across Meta’s feature engineering, stream processing, storage, and capacity teams. We would like to thank all the team members and the leadership who contributed to making this project a success at Meta. We’d like to thank the following people for their contributions: Neeraj Agrawal, Anand Ananthabhotla, Charlie Arnold, Rohan Baldha, Ramanuj Bhardwaj, Gustavo Carmo, Weitao Chen, Jun Fan, Hrishikesh Gadre, Zongsheng Gan, Uttam Kumar, Sarah Li, Judy Liu, Ayas Pani, Todd Porter, Guptha Rajagopal, Nanda Kishore Salem, Shashi Shekhar, David Todd, Arnaud Venet, Gary Wu, and Jie Zheng.

The post From Batch to Streaming: Reusing a Migration Methodology at Meta Scale appeared first on Engineering at Meta .
