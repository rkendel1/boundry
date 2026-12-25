# AppPort Services

Provide reusable functionality that applications would otherwise repeatedly implement, integrate and maintain.

Details and evidence: https://www.boundry.company/products/appport-services/

## Problems it is for

- How do I issue, rotate and revoke API keys for my customers without storing them in plain text?
- How do I send signed webhooks with retries from a Node.js application?
- How do I stop customer-supplied webhook URLs from reaching my internal network?
- How do I run durable background jobs and recurring schedules in Node.js without running Redis?
- How do I verify incoming webhook signatures and reject replays?
- How do I create a job or webhook in the same transaction as my application's data?

## What it does (checked 2026-12-25)

- [Tested] Issues tenant-scoped API keys. The secret is returned once, at creation, and only a scrypt hash is stored. Unknown, revoked and expired keys are refused, and keys survive a restart.
- [Tested] API keys can be rotated with an overlap window during which the old key still works, and restricted to named capabilities and resources. A restriction only narrows what a key may do; it never grants access.
- [Tested] Sends webhooks as HTTP POST requests signed with HMAC-SHA256, records each delivery, retries server errors with backoff, and marks a delivery failed after a maximum number of attempts.
- [Tested] Refuses webhook destinations on private, loopback, link-local and cloud metadata addresses, and never follows redirects when delivering.
- [Tested] Verifies the signature and timestamp of incoming webhooks before the application's handler runs, and rejects a replayed event, including after the process restarts.
- [Tested] Stores background jobs durably and lets a worker claim each job for a limited lease. Jobs survive a restart, and another worker takes over a job whose lease expired.
- [Tested] Creates jobs on a recurring interval. When two processes handle the same due schedule, one job is created for that tick.
- [Tested] Stores notifications with a separate delivery record for each channel. They survive a restart, and creating one twice for the same source event yields a single notification.
- [Partial] Stores files with per-tenant quotas, retention and resumable uploads, in the application's FeltDB instance by default. An S3-compatible store can be used instead; that path is tested against a simulated S3 server, not a live one.
- [Tested] Exports non-secret configuration as a versioned document and imports it into another environment, with a dry run first. Secret values are never exported; the import lists the secrets the target still needs.
- [Tested] Every effect is authorized before it happens, by an authorizer the application supplies. With no authorizer configured, effects are refused; when a request is denied, no credential is resolved and no outside service is called.
- [Tested] Records evidence for each consequential effect in the application's database. The records contain no secrets and survive a restart.
- [Tested] When it shares the application's FeltDB instance, an application record, a webhook event and a job can be committed in one transaction.
- [Partial] Provider packages exist for Slack, Google Calendar, Microsoft Calendar, Stripe and Prodigi, with OAuth or API-key connections. They are tested against simulated providers, not the live services.

## Limits

- It does not decide who is allowed to do what. The application must authenticate callers and supply an authorizer, such as AuthBoundry, or effects are refused.
- It ships no secret store. Webhook signing secrets and provider credentials must come from credential custody that the host application provides.
- Webhooks are delivered at least once, and a job whose lease expires can run again. Receivers and job handlers must tolerate duplicates.
- It does not send email, mobile push or SMS by itself. The application registers an adapter for each of those channels.
- The default file store is meant for trials and small files, because FeltDB keeps its records in memory. Larger files need an S3-compatible object store.
- The intelligence service stores and validates a model provider's configuration. It does not run chat generations; another component of the application does.

## Get started

```
npx create-appport my-app
cd my-app
npm run dev
npm install @appport/runtime
npx @appport/runtime init
npx @appport/runtime init --use api,webhooks,jobs
npx @appport/services init
npx @appport/services serve
```

## Requirements

- Node.js 26 or later and @feltdb/core >=0.16.1 <1.0.0 as a peer dependency
- An authorizer supplied by the application; without one, effects are refused
- A permission per capability, for example apikeys.read, apikeys.create, apikeys.revoke, jobs.create, webhooks.emit and files.write
- Credential custody supplied by the host, for webhook signing secrets and provider credentials
- Management requests authenticate with an AppPort API key; the standalone management host listens on 127.0.0.1:4100 by default

## When something else is the better choice

- BullMQ: You already run Redis and need only a job queue.
- Temporal: You need long-running, multi-step workflows with durable execution, or workers in several languages.
- Svix: You need a dedicated webhook sending service with a portal where your customers manage their endpoints.
- Novu: Notifications are the main need and you want ready-made email, SMS and push providers.

## Works with

- AppPort: Services become discoverable and invocable capabilities.
- AuthBoundry: Access and authority are constrained.
- FeltDB: Durable service state and records.
- Resolver: Service dependencies and endpoints can change without rebuilding applications.
- FeltKit: Services are available as part of the developer experience.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
