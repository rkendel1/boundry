# FeltKit

Product one: a preassembled application stack that agents can operate, built on FeltDB and AppPort. Go from zero to a deployed application in minutes, with a studio to configure and maintain it, not just develop it.

Status: Preview. Details and evidence: https://www.boundry.company/products/feltkit/

## Problems it is for

- How do I let an AI agent use my application over MCP without giving it full access?
- How do I require a person's approval before an AI agent performs an action?
- How do I build a TypeScript app whose React screens update when data changes?
- How do I keep each customer's records separate in a multi-tenant app?
- How do I start an app with a database, sign-in, roles, files and background jobs already connected?
- How do I send a notification only if the database change was committed?

## What it does (checked 2026-12-25)

- [Tested] Application functions are written once in TypeScript, and the same roles and authorization rules are applied whether they are called over the HTTP API, AppPort or MCP.
- [Tested] A FeltKit application serves an MCP endpoint where an agent with its own session sees only the tools its role allows, and a direct call to a hidden tool is still checked and refused.
- [Tested] A mutation can be marked as requiring approval: an agent cannot run it directly on any interface, and it runs only after a permitted person approves the proposed action.
- [Tested] A mutation commits all of its FeltDB writes or none, and when two mutations read and change the same record at once, only one of the conflicting commits is accepted.
- [Tested] A watched query runs again when data it read changes, whoever made the change, and on local state a write re-runs only the queries whose conditions it touches.
- [Partial] Collections can be scoped to a workspace, so reads, queries, updates and deletes reach only the caller's workspace; in the published 0.6.14, unique constraints and references are not yet limited to one workspace.
- [Tested] Built-in accounts support e-mail and password, e-mailed sign-in links, OpenID Connect providers, address verification and password reset.
- [Tested] A schema change that existing records do not satisfy is refused until a migration fills in the data, and the previous schema and data stay usable.
- [Tested] A mutation can queue a notification that is sent only if the mutation commits, and one left pending by a stopped process is picked up later by the application's worker.
- [Partial] An application can enable built-in files, notifications, configuration, API keys, webhooks, jobs, schedules and model selection; schedules are included but not exercised end to end by the tests.
- [Tested] For an application on local FeltDB state, FeltKit can create and verify a backup and restore it into a fresh environment.
- [Tested] The deploy command builds the app, checks that the production build starts, and writes an artifact for a container, Managed FeltDB or a self-hosted FeltDB server; the artifact refuses to start if its state would be stored elsewhere.
- [Tested] A coding agent can propose and verify a change to a FeltKit project through an API, and the change is applied only after a person approves it, with a receipt that records what was deployed.
- [Partial] Preview: FeltKit can generate and compile iOS and Android projects that use the same application functions; running them on a real device has not been verified.

## Limits

- Local FeltDB state is limited to a single host, with one FeltKit process per environment; running several application instances needs a FeltDB server or Managed FeltDB.
- FeltKit does not operate a hosting service; hosting, TLS, rate limiting, monitoring and high availability are the responsibility of whoever runs the application.
- FeltKit's backup commands cover local FeltDB state only; there is no per-application backup for a FeltDB server or Managed FeltDB.
- A mutation is atomic within FeltDB only; nothing is atomic across FeltDB and an external system.
- FeltKit's own agent has no planner: it runs playbooks, single model decisions among offered options, or actions proposed by an external coding agent.
- FeltKit is pre-1.0. In the published 0.6.14, a change made by a signed-in user is refused when the application's state is on Managed FeltDB; a fix is written but not yet released.

## Get started

```
npm create feltkit@latest my-app
cd my-app
npm install
npm run dev
npm test
npx feltkit inspect
npx feltkit session create --id triage-bot --type agent --role agent
```

## Requirements

- Node.js 26 or newer, and npm
- People sign in to the application and act under the roles it declares
- An agent needs its own session, sent as a bearer token to /mcp or /appport, and can call only what its role allows
- The default starter's built-in agent also needs Docker and a model provider API key
- Running on a FeltDB server needs FELTDB_URL and FELTDB_TOKEN; Managed FeltDB also needs FELTDB_APPLICATION_ID
- Studio in production is enabled by the operator with an operator key

## When something else is the better choice

- Convex: You want a hosted reactive TypeScript backend operated for you.
- Supabase: You want a hosted Postgres database with SQL, authentication and storage.
- Next.js with PostgreSQL: You want a widely used stack with SQL and are willing to choose and connect the parts yourself.
- Django or Ruby on Rails: Your team works in Python or Ruby, or needs a long-established framework with a large package ecosystem.

## Works with

- FeltDB: Application state, integrated into the developer workflow.
- AppPort: Developers define, register and operate capabilities.
- AppPort Services: Services are available as part of the developer experience.
- AppBoundry: Builds, verifies, packages and deploys artifacts.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
