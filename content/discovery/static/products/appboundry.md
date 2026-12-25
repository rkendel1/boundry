# AppBoundry

Runs portable application artifacts inside a controlled boundary, reaching state and capabilities only through controlled interfaces.

Status: In development. Details and evidence: https://www.boundry.company/products/appboundry/

## Problems it is for

- How do I run application code without giving it access to files, the network or environment variables?
- How do I self-host a full application, with its data, from a single folder?
- How do I upgrade an application's database schema without breaking the version that is running?
- How do I limit which external services an application can call, and keep the credentials out of its code?
- How do I give AI agents MCP access to a self-hosted application under each user's permissions?

## What it does (checked 2026-12-25)

- [Tested] Runs an application from one artifact folder holding a manifest, a WebAssembly module and frontend files. Every file is checked against the hashes in the manifest first, and a changed or undeclared file is refused.
- [Tested] Application code runs as a WebAssembly module with no imports. It has no direct access to files, the network, processes or environment variables, and can reach only the data collections its manifest declares.
- [Tested] Stops an application function that runs past its time limit, discards the data changes it had buffered, and keeps serving other requests.
- [Tested] Enforces the data contract an artifact declares, including required fields, unique values and references between records. A new version whose contract the stored records do not satisfy is refused, and the previous version stays usable.
- [Tested] Runs the data migrations an artifact lists once each and commits them together with the new contract. If a migration fails, nothing is changed and the previous version keeps working.
- [Tested] Commits all of a mutation's data writes together or none of them. A mutation retried with the same idempotency key is applied once per caller, including after a restart.
- [Tested] Checks access from the roles an artifact declares before application code runs. Role changes, revoked sessions and disabled users take effect on the next request.
- [Tested] Exports a consistent backup while the application is running and restores it into an empty state directory. A backup that was altered or truncated is refused.
- [Tested] A running artifact serves its published capabilities as MCP tools at /mcp. Calls use the same sessions and roles as the application, and requests with an invalid or revoked token are refused.
- [Tested] An application can make outbound HTTPS requests only to destinations that its manifest declares and the operator has granted. The host adds the credential for a destination itself and removes it from responses the application sees.
- [Tested] Gives applications files, notifications, configuration and background jobs through AppPort Services, stored with the application's data and checked against the calling user's roles.
- [Partial] The same artifact can store its data in a local directory or in a Managed FeltDB environment chosen by configuration. The managed path is tested against a FeltDB server, not the live managed service.
- [Partial] The connect command shares an HTTP application running on localhost through an AppBoundry edge over an outbound connection, and shares can be revoked or expire. The edge in the repository is a single-node development edge.
- [Implemented] The command line includes login, deploy, status and rollback for sending an artifact to an AppBoundry portal. A portal runs customer applications only if its operator has enabled that.

## Limits

- The application code in an artifact must be a WebAssembly module with no imports. An existing Node.js or Python server cannot be run as an artifact without being ported or compiled first.
- The host does not serve TLS itself. In production it must run behind a proxy that terminates TLS, because session tokens travel as bearer headers.
- Each installation is served by one running process. There is no built-in way to spread one installation across several hosts.
- The artifact host records webhook events but does not deliver them, and it does not provide API keys or schedules to applications.
- Backups are full, unencrypted snapshots held in memory while they are written or restored. Incremental backups, retention and scheduling are not included.
- The host has no password sign-up or sign-in of its own. An operator creates users and issues their sessions unless an external identity issuer is configured.

## Get started

```
npm install @appport/appboundry
npx @appport/appboundry@^1.5.0 run my-app.app --state ./state
npx @appport/appboundry test
npx @appport/appboundry build
npx @appport/appboundry verify
```

## Requirements

- The operating-system account that owns the state directory is the trust root: it can bootstrap, administer and read the data
- An operator token for remote administration; operators are separate from application users
- A user session, with roles declared in the artifact's manifest, for the application, AppPort and MCP endpoints
- Operator grants for each outbound network destination and its credential
- For Managed FeltDB, a data key for that application environment in FELTDB_TOKEN
- The package declares Node.js 20 or later, but its @appport/services dependency declares Node.js 26 or later

## When something else is the better choice

- Kubernetes: You run existing containers in any language, or need to spread one application across many machines.
- Cloudflare Workers: You want functions hosted for you in many locations and do not need to run them on your own server.
- Spin: You want to build WebAssembly services from WASI components in several languages without a bundled database and user model.
- ngrok: You only need a public URL for a local HTTP server, with a hosted edge.

## Works with

- FeltDB: Deployment state and lifecycle records.
- AuthBoundry: Authority over deployment and execution.
- Resolver: Dependencies are resolved at runtime.
- AppPort: Running applications expose capabilities.
- FeltKit: Developer workflows build, verify, package and deploy artifacts.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
