# Two agents, one job: claiming work without a lock server

How several workers or agents share one queue so that each job is taken by exactly one of them, using a version check on the record instead of a lock.

Published 2026-12-25. https://www.boundry.company/guides/claim-work-without-a-lock-server/

Two agents look at the same list, both see that job 7 is open, and both start on it. Nothing crashed and nobody made a mistake. Between "is it free?" and "it's mine" there was a gap, and both of them were in it.

A lock server closes that gap, at the price of one more system that can fail while holding a lock. For most queues the record itself can do the job.

## Check and write in one step

Give every job a version number that goes up on every change. To claim a job, send the version you read along with your change. If someone else got there first, the version has moved and your write is refused.

FeltDB gives every record a version and refuses a conditional write when the version is out of date. ([evidence](https://www.boundry.company/products/feltdb/#conditional-writes))

This program starts three worker processes on one queue of 30 jobs:

```
// Three worker processes share one queue. Every job is claimed by exactly one of them.
// npm install @feltdb/core && node claim-work.mjs
import { spawn } from 'node:child_process';
import { createFeltDB } from '@feltdb/core';

const LEASE_MS = 30_000;
const db = createFeltDB({ namespace: 'queue', path: './queue-data', access: 'shared' });
const jobs = db.collection('jobs');

async function claim(worker) {
  const now = Date.now();
  const { records } = await db.query({ collection: 'jobs', where: [{ field: 'state', in: ['open', 'claimed'] }], limit: 50 });
  for (const job of records) {
    if (job.state === 'claimed' && job.leaseUntil > now) continue; // someone is working on it
    // Succeeds only if nobody changed the job since we read it.
    const won = await jobs.updateIfVersion(job.id, job.__version, { state: 'claimed', worker, leaseUntil: now + LEASE_MS });
    if (won.updated) return won.item;
  }
  return null;
}

async function finish(job, result) {
  // The same condition again: if our lease ran out and another worker took the job, this is refused.
  const done = await jobs.updateIfVersion(job.id, job.__version, { state: 'done', result });
  return done.updated;
}

if (process.argv[2]) {
  for (let job; (job = await claim(process.argv[2]));) {
    await new Promise((r) => setTimeout(r, 20)); // the work itself
    if (!(await finish(job, 'ok'))) console.log(`${job.id}: another worker took over, result discarded`);
  }
  await db.close();
} else {
  for (let i = 1; i <= 30; i++) await jobs.insert({ state: 'open', leaseUntil: 0 }, `job-${i}`, { requireAbsent: true });
  await Promise.all(['a', 'b', 'c'].map((w) => new Promise((ok) => spawn(process.execPath, [process.argv[1], w], { stdio: 'inherit' }).on('exit', ok))));
  const { records } = await db.query({ collection: 'jobs', limit: 100 });
  const by = Object.groupBy(records, (j) => j.worker);
  // Version 3 means: created, claimed once, finished once.
  console.log(`${records.filter((j) => j.state === 'done').length} done, ${records.filter((j) => j.__version === 3).length} claimed exactly once`);
  console.log(Object.entries(by).map(([w, js]) => `${w}: ${js.length}`).join(', '));
  await db.close();
}
```

It prints something like this. The split between workers changes from run to run; the first line does not:

```
30 done, 30 claimed exactly once
b: 11, c: 10, a: 9
```

Being refused is not an error here. The worker moves on to the next job.

## Why there is a lease

A worker that dies while holding a job must not hold it forever, so a claim runs out. After 30 seconds without a result, another worker may take the job. That creates a new problem: the first worker may only have been slow, and may finish after losing its claim.

`finish` therefore uses the same version check. The late worker's result is refused, because the job has changed since it was claimed.

The version check protects your records. It does not protect the outside world. If both workers sent the email before one of them was refused, two emails were sent. Jobs with outside effects also need [a record of what was attempted](https://www.boundry.company/guides/agent-tool-call-unknown-outcome/). ([evidence](https://www.boundry.company/products/feltdb/#no-exactly-once-execution))

## Choosing the lease

- Too short, and slow workers lose jobs they would have finished. Work is done twice.
- Too long, and a crashed worker's jobs wait.
- When durations vary a lot, renew the lease while working instead of guessing: the same conditional update, with a later `leaseUntil`.

Our view: start at several times your slowest normal job, and record how often a lease runs out. If that number is not close to zero, the lease is wrong.

## When to use something else

- **You already run PostgreSQL.** `SELECT … FOR UPDATE SKIP LOCKED` is made for this. Its documentation names consumers of a queue-like table as the use for it. Adding a second database only for a queue is not worth it.
- **Many machines.** The program shares one directory between processes on one machine. Several machines need a server, which FeltDB also has, using the same calls. ([evidence](https://www.boundry.company/products/feltdb/#one-api-several-runtimes))
- **A very large backlog.** How much one FeltDB server can hold has not been measured. ([evidence](https://www.boundry.company/products/feltdb/#capacity-not-characterized)) Use a queue built for that volume.
- **Strict order.** Workers that compete finish in any order. Use one worker for each ordered stream.
