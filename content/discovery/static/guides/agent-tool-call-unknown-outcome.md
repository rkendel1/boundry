# When you can't tell whether an agent's tool call worked

A tool call that is cut off may have worked. How to record it, retry it and settle it so an agent never pays, sends or books twice.

Published 2026-12-25. https://www.boundry.company/guides/agent-tool-call-unknown-outcome/

An agent calls a payment tool. The provider takes the money, and the process dies before the answer is written down. When the run resumes, the last thing it knows is that it was about to pay.

It has two obvious options and both are wrong. Paying again may charge the customer twice. Assuming it worked may leave the invoice unpaid. The usual advice, "use an idempotency key", helps only if the provider honours the key, and it says nothing about what your own records should show in the meantime.

## Three outcomes, not two

A call that reached another system ends in one of three ways:

| Outcome | What you know | What a retry may do |
|---|---|---|
| Succeeded | The other side answered, and the answer is recorded | Return the recorded answer |
| Failed | It was refused, or it never left | Try again |
| Unknown | It left, and no answer was recorded | Find out first |

Most retry code has no place for the third row, so it gets treated as a failure. That is the bug that pays twice.

## Record the intent before the call leaves

Write "started" before the call and "done" with the result after it. A record that says "started" and nothing else is then evidence of an unknown outcome, and it survives the process that wrote it. ([evidence](https://www.boundry.company/products/feltdb/#durable-acknowledgement))

The first write also has to be refused if the record already exists. Otherwise two workers that pick up the same task can both believe they are first. FeltDB does this with `requireAbsent`. ([evidence](https://www.boundry.company/products/feltdb/#conditional-writes))

This program does all of it. The payment provider is a small local server, and the process is killed with SIGKILL after the payment is taken and before anything is recorded:

```
// A tool call is cut off after the payment went through and before we wrote that down. The retry must not pay twice.
// npm install @feltdb/core && node unknown-outcome.mjs
import { spawn } from 'node:child_process';
import { createServer } from 'node:http';
import { createFeltDB } from '@feltdb/core';

async function pay(db, key, amount, provider) {
  const calls = db.collection('calls');
  const before = await calls.get(key);
  if (before?.state === 'done') return { ...before.result, from: 'our record' };
  if (before?.state === 'started') {
    // We asked, and do not know what happened. Asking again to pay would be a guess. Ask what happened instead.
    const seen = await fetch(`${provider}/payments/${key}`);
    if (seen.ok) {
      const result = await seen.json();
      await calls.update(key, { state: 'done', result });
      return { ...result, from: 'the provider' };
    }
    if (seen.status !== 404) throw new Error('outcome still unknown: a person has to look');
  } else {
    // Written before the call leaves, and refused if another worker already started it.
    await calls.insert({ state: 'started', amount }, key, { requireAbsent: true });
  }
  const answer = await fetch(`${provider}/payments/${key}`, { method: 'PUT', body: JSON.stringify({ amount }) });
  if (process.env.CRASH) process.kill(process.pid, 'SIGKILL'); // the money has moved; nobody here knows yet
  const result = await answer.json();
  await calls.update(key, { state: 'done', result });
  return { ...result, from: 'a new payment' };
}

if (process.argv[2]) {
  const db = createFeltDB({ namespace: 'payments', path: './payment-data' });
  console.log(await pay(db, 'invoice-7', 4900, process.argv[2]));
  await db.close();
} else {
  let charged = 0; const payments = new Map(); // stands in for the payment provider
  const provider = createServer((req, res) => {
    if (req.method === 'PUT') { charged++; payments.set(req.url, { receipt: `r-${charged}` }); }
    const p = payments.get(req.url);
    res.writeHead(p ? 200 : 404).end(JSON.stringify(p ?? {}));
  }).listen(0, '127.0.0.1');
  await new Promise((ok) => provider.once('listening', ok));
  for (const CRASH of ['1', '', '']) await new Promise((ok) => spawn(process.execPath, [process.argv[1], `http://127.0.0.1:${provider.address().port}`], { stdio: 'inherit', env: { ...process.env, CRASH } }).on('exit', (c, signal) => { if (signal) console.log(`process died: ${signal}`); ok(); }));
  console.log(`charged ${charged} time`);
  provider.close();
}
```

It prints:

```
process died: SIGKILL
{ receipt: 'r-1', from: 'the provider' }
{ receipt: 'r-1', from: 'our record' }
charged 1 time
```

The second process does not pay. It finds "started", asks the provider what happened to `invoice-7`, and records the answer. The third does not contact the provider at all.

## When the other side cannot tell you

Asking "what happened to this key?" only works if the provider can look the operation up. Check that before you give an agent the tool:

1. The provider accepts a key that you choose, and can be asked about it later. Use the program above.
2. The provider accepts a key and returns the first answer for a repeated one, but has no lookup. Repeating the call with the same key is then the way to ask. Check how long it remembers keys: after that, a repeat is a new operation.
3. The provider has neither. An unknown outcome stays unknown until a person looks. Stop the run, say what is not known, and do not let the agent choose.

Our view is that the third kind should not be given to an unattended agent when the effect is expensive or cannot be undone.

## If the tool is a function in your own application

AppPort keeps this record for functions you expose through it. A repeated request with the same key returns the recorded answer, and a call that was cut off is answered as unknown instead of being run again. ([evidence](https://www.boundry.company/products/appport/#idempotent-retries)) ([evidence](https://www.boundry.company/products/appport/#unknown-outcome-after-crash)) The record has to outlive the process, so it needs a durable store that you supply. ([evidence](https://www.boundry.company/products/appport/#durable-stores-not-included))

## Limits, and when not to do this

- No database can make an outside effect happen exactly once. FeltDB applies its own commit at most once per id; the payment is still the provider's to deduplicate. ([evidence](https://www.boundry.company/products/feltdb/#no-exactly-once-execution))
- Reading data has no effect to duplicate. Retry it and skip all of this.
- If the effect is a write to your own database, put it in the same transaction as the record. There is then no gap to be unsure about. ([evidence](https://www.boundry.company/products/feltdb/#atomic-transactions))
