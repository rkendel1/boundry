# AppPort

Capabilities as contracts: discoverable, governed and reusable across applications, agents and technologies, together with the operational services applications need: files, notifications, configuration, jobs and webhooks.

Status: Preview. Details and evidence: https://www.boundry.company/products/appport/

## Problems it is for

- How do I let AI agents call my application's functions without bypassing its permissions?
- How do I expose an existing application's operations as MCP tools without writing a second tool list?
- How can another program discover what my application can do, with input and output schemas?
- How do I make API calls safe to retry when a request may already have run?
- How do I offer the same operations over HTTP, WebSocket and in-process calls without rewriting handlers?
- How do I replace the service behind an operation without changing the applications that call it?

## What it does (checked 2026-12-25)

- [Tested] An AppPort application publishes a manifest listing its capabilities, each with a name, version, required permissions and JSON input and output schemas. The manifest contains no handler code.
- [Tested] The same capabilities can be served over HTTP, WebSocket and in-process calls. One shared conformance suite, covering authorization, events, streams, cancellation and idempotent replay, runs against each of the three.
- [Partial] Adapters exist for Electron, Tauri and React Native. They are tested in Node.js, the desktop ones against stand-ins for the platform's IPC, and not inside real desktop or mobile applications.
- [Tested] The wire protocol is specified separately from the TypeScript packages. A test client written only from the specification discovers an application, calls a capability and consumes streams and events without importing AppPort code.
- [Tested] The repository includes an example AppPort HTTP server in Python that uses only the standard library, and continuous integration calls it with a separate client. It is an example, not a published Python package.
- [Tested] AppPort asks the application's authorizer before a handler runs, on every transport. A capability that declares permissions does not run when no authorizer is configured.
- [Tested] For a capability that declares idempotency support, repeating a request with the same key returns the recorded response without running the handler again. The same key with a different payload is refused as a conflict.
- [Tested] If a process stops after a keyed request started but before its result was recorded, a retry is answered as 'outcome unknown' and the handler is not run again, provided the idempotency store outlives the process.
- [Tested] Applications can publish typed events that clients subscribe to. Permission is checked when a client subscribes and again at each delivery, and scoped events reach only subscriptions to that scope.
- [Tested] A capability can return a stream of results that arrive in order, and the caller can cancel it.
- [Tested] The @appport/mcp package serves an AppPort application's request capabilities as MCP tools, using the official MCP SDK. The tool list is derived from the application's manifest, not maintained separately.
- [Tested] MCP tool calls go through the application's own validation and authorization. The host application supplies the caller's identity; an MCP client cannot set identity or permissions through tool arguments or metadata.
- [Tested] By default the TypeScript SDK refuses redirects and transport endpoints on another origin while connecting to an application, so the session identifier is not sent there.
- [Tested] The application registry can replace the active provider of a capability with a prepared one in a single conditional write. A binding issued for the old provider is refused before it executes.

## Limits

- Events are delivered at most once by default. AppPort does not provide durable event delivery.
- AppPort does not authenticate users or issue identities. The host application verifies the caller and passes the session or principal in.
- The core package ships in-memory stores only. An application that needs idempotency records or application registrations to survive a restart must supply its own durable store.
- The published packages are TypeScript for Node.js 24 or later. There is no published SDK for Python, Go, Rust or other languages; those would implement the protocol from its specification.
- Discovering an application does not establish that its publisher is trusted, that the caller is authorized or that an operation was approved. AppPort defines no signature for application manifests.
- The MCP adapter works for AppPort applications, not arbitrary APIs, and does not expose streaming capabilities or capabilities whose input is not an object.

## Get started

```
cd your-application
npm install @appport/sdk
npm install --save-dev appport
npx appport contract init
npx appport add
npx appport validate
```

## Requirements

- Node.js 24 or later for @appport/core, @appport/sdk and @appport/mcp
- Each capability declares the permissions it needs; the application supplies an authorizer that decides whether a caller holds them
- The host authenticates callers and passes an AppPort session or principal; without one, only capabilities that require no permission run
- For MCP, a context function that verifies the client's credential and returns the caller's session or principal

## When something else is the better choice

- Model Context Protocol SDK: You only need to offer tools to MCP clients and no other program calls the same operations.
- OpenAPI: You already have an HTTP API and want to document it or generate clients and server stubs in many languages.
- gRPC: You need generated clients and servers in many languages and a binary protocol between your own services.
- tRPC: The client and server are both TypeScript in one codebase and no other application needs a published contract.

## Works with

- FeltDB: Capabilities operate on authoritative application state.
- AuthBoundry: Capability execution is subject to authority.
- AppPort Services: Services are exposed as reusable capabilities.
- Resolver: Capabilities can use dynamically resolved dependencies.
- FeltKit: Developers define, register and operate application capabilities.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
