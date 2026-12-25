# Agent state that survives a crash, and what that means

A killed process, a reboot and a power cut are different tests for an agent's state. What to save at each step, a run that survives kill -9, and what it does not prove.

Published 2026-12-25. https://www.boundry.company/guides/agent-state-that-survives-a-crash/

"Survives a crash" is on the front page of most databases sold for agents. It can mean three different things, and a store can pass one and fail the next.

| What happens | What is lost | What has to be true |
|---|---|---|
| The process is killed | Everything in its memory | Data reached the operating system before the write was acknowledged |
| The machine restarts cleanly | Every process | The same, and the files are on a disk that stays with the machine |
| The power goes, or the system crashes | Whatever the operating system had not yet put on the disk | Data was forced to the disk before the write was acknowledged, and the disk did not lie about it |

SQLite documents the difference plainly: in WAL mode with `synchronous=NORMAL`, a committed transaction survives an application crash but might roll back after a power loss. That is a reasonable setting. It is just not the same promise as the third row.

So ask any store two questions. Which of these three does it claim? Which has it tested?

## What to save

Save after every step whose work you would not want to repeat, and save two things together: what the step produced, and where the run is now. If they are separate writes, a crash between them leaves a run that claims to be on step 4 without the output of step 3.

In FeltDB that is one transaction: after a crash it is there whole or not at all. ([evidence](https://www.boundry.company/products/feltdb/#atomic-transactions))

This program runs an agent with five steps, kills it with SIGKILL after the third, and starts it again:

```
// An agent run that is killed half way and continues from its last committed step.
// npm install @feltdb/core && node survive-crash.mjs
import { spawn } from 'node:child_process';
import { createFeltDB } from '@feltdb/core';

const STEPS = ['read the ticket', 'find the cause', 'write the fix', 'run the tests', 'summarise'];

async function run() {
  const db = createFeltDB({ namespace: 'agent', path: './agent-data' });
  const done = (await db.collection('runs').get('ticket-42')) ?? { step: 0 };
  console.log(done.step ? `continuing after step ${done.step}` : 'starting');
  for (let step = done.step; step < STEPS.length; step++) {
    const output = `${STEPS[step]}: ok`; // the model call or tool call goes here
    // The step's output and the position are one commit, so they can never disagree.
    await db.transaction((tx) => {
      tx.collection('outputs').insert({ run: 'ticket-42', output }, `ticket-42-${step + 1}`, { requireAbsent: true });
      tx.collection('runs').set('ticket-42', { step: step + 1 });
    });
    console.log(`committed step ${step + 1}`);
    if (process.env.CRASH_AFTER === String(step + 1)) process.kill(process.pid, 'SIGKILL');
  }
  const { records } = await db.query({ collection: 'outputs', limit: 100 });
  console.log(`finished with ${records.length} outputs`);
  await db.close();
}

if (process.argv[2] === 'run') await run();
else for (const CRASH_AFTER of ['3', '']) {
  await new Promise((ok) => spawn(process.execPath, [process.argv[1], 'run'], { stdio: 'inherit', env: { ...process.env, CRASH_AFTER } }).on('exit', (code, signal) => { if (signal) console.log(`process died: ${signal}`); ok(); }));
}
```

It prints:

```
starting
committed step 1
committed step 2
committed step 3
process died: SIGKILL
continuing after step 3
committed step 4
committed step 5
finished with 5 outputs
```

Two details matter more than the database:

- `requireAbsent` refuses a second output for the same step. If two processes resume the same run by mistake, one of them stops. ([evidence](https://www.boundry.company/products/feltdb/#conditional-writes))
- The step number is read from the store at the start, never kept only in memory.

## What this does not prove

The program shows the first row of the table: the process was killed, and every acknowledged step was there afterwards. ([evidence](https://www.boundry.company/products/feltdb/#durable-acknowledgement)) It says nothing about the third row. FeltDB has not been proven to keep acknowledged writes through a power loss or an operating system crash, and says so. ([evidence](https://www.boundry.company/products/feltdb/#power-loss-unproven))

Whichever store you use, run this kind of test against it on the machine you will deploy to. It takes minutes, and it tests your code as well as theirs.

## When you do not need this

- A run that takes seconds and has no effects can simply start again.
- If a workflow engine already runs your steps, let it keep the state. A second copy will disagree with the first sooner or later.
- If the state must survive losing the machine, you need copies on another machine. One local directory is not that, whatever the database.
- FeltDB also has a purpose-built agent state API with tasks, checkpoints and handoffs. It is marked experimental, so this guide uses ordinary records. ([evidence](https://www.boundry.company/products/feltdb/#agent-state))
