# FeltDB

Durable state for applications and agents: atomic transactions, safe concurrency and reactive collections, with one API from the browser to Managed FeltDB, so application code does not change when the deployment does.

Status: Preview. Details and evidence: https://www.boundry.company/products/feltdb/

## Problems it is for

- How do I stop two workers from overwriting each other's changes to the same record?
- How do I change several records together so a crash never leaves half of the change?
- How do I retry a write after a timeout without applying it twice?
- How can an AI agent resume a task after its process crashes?
- How do I store durable state in a Node.js app without running a database server?
- How do I use the same database API in the browser with IndexedDB and on a server?

## What it does (checked 2026-12-25)

- [Tested] Every record carries a version, and a write can be made conditional on the version that was read; when two writers hold the same version, one succeeds and the other is refused.
- [Tested] A transaction can change records in several collections as one unit: a refused transaction writes nothing, and after a crash of the process a transaction is present whole or not at all.
- [Tested] On the Node.js file store and the FeltDB server, a write that was acknowledged survives the process being killed and is there when the store is reopened.
- [Tested] A transaction can carry an id: repeating the same request returns the original commit as a duplicate and applies nothing, and reusing the id for a different request is refused.
- [Tested] Queries on a collection require a limit from 1 to 1,000 and return a cursor when more records follow, and the query plan reports when a scan was used instead of an index.
- [Tested] The same collection, query and transaction calls run in memory, on a local directory in Node.js, in the browser on IndexedDB, and against a FeltDB server; a runtime that does not support an operation refuses it with an error.
- [Tested] Experimental: an application can declare its collections, fields, references and unique constraints in a contract, and FeltDB checks writes against it, including writes from another process sharing the store.
- [Tested] Code can subscribe to a collection and is called with its records after each committed insert, update or delete, including changes made inside a transaction.
- [Tested] Experimental: agent state stores tasks, checkpoints and handoffs as FeltDB records, so a new process can recover the last committed checkpoint after a crash and only one claimant can take over a handoff.
- [Tested] The self-hosted FeltDB server can require API keys, and a key bound to one application cannot read or write another application's records or those of another tenant.
- [Tested] The self-hosted server has commands to back up, verify and restore a whole server, and a damaged or incomplete backup is refused by both verify and restore.
- [Partial] Managed FeltDB is a hosted service that an application reaches with a URL, a key and an application id after publishing its contract; recovery after a restart of the hosted service has not been verified.
- [Tested] Experimental: the in-memory and Node.js file runtimes support text search on collection fields and exact cosine vector search; a FeltDB server refuses both.

## Limits

- Durability through a power loss or operating system crash has not been proven; the documented recovery guarantee covers the process being killed.
- FeltDB does not provide exactly-once execution: it applies a commit at most once per transaction id, but it cannot make an outside effect such as an email or payment happen once.
- Transactions do not span more than one store, and a transaction does not offer a read snapshot across several collections.
- Managed FeltDB has no developer-facing backup download or restore API.
- The largest collection or store that a single server can hold has not been measured.
- FeltDB does not encrypt stored data at rest itself; configurable at-rest encryption is listed as roadmap work.

## Not available

- [Not supported] FeltDB does not provide an MCP server or agent tool manifest of its own; its server publishes an OpenAPI description, and FeltKit adds agent access over MCP for applications built on FeltDB.

## Get started

```
npm install @feltdb/core
npx --yes create-feltdb@latest my-app
```

## Requirements

- Node.js 24 or newer, or a modern browser
- No account or credential for the in-memory, local file and browser runtimes
- A FeltDB server that requires authentication, and Managed FeltDB, need an API key sent from server-side code; a FeltDB key must never reach a browser
- Managed FeltDB runtime key, minimal scopes: application:read, application:revision:read, state:read, state:write (add events:read to subscribe to changes)
- Managed FeltDB needs a feltdb.com account, and a separate control key to publish and promote contracts; the control key never belongs in the running application

## When something else is the better choice

- PostgreSQL: You need SQL, joins, ad hoc reporting, or its established replication, backup and hosting options.
- SQLite: You want an embedded database file with SQL that can be used from many programming languages.
- Temporal: You need a system that executes and retries long-running workflows, rather than a store that records their state.
- Redis: You mainly need a cache, a queue or short-lived shared data.

## Works with

- AppPort: Capabilities read and change durable application state.
- AuthBoundry: Authorization governs who can access or change it.
- AppBoundry: Deployment and execution lifecycle records.
- Resolver: Durable records can establish configuration and reference state.
- FeltKit: Gives developers an integrated way to use it.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
