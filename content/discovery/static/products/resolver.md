# Resolver

Resolve logical references into their current operational targets.

Details and evidence: https://www.boundry.company/products/resolver/

## Problems it is for

- How do I switch an application to another LLM model or provider without redeploying it?
- How do I change an API key that running applications use without restarting them?
- How do I send a percentage of users to a new model or endpoint and keep each user on the same one?
- How do I roll back a runtime configuration change and see who made it and why?
- How do I fail over between several providers or endpoints in order?

## What it does (checked 2026-12-25)

- [Implemented] A reference such as ref://prod/chat/model points to one of five kinds of target: a value, a secret, a model, an endpoint or an agent.
- [Tested] When the target of a reference changes (model, provider or credential), a running application that uses the client gets the new target without a restart.
- [Tested] A client can pin a reference to an exact revision and keeps getting that revision after the reference changes.
- [Tested] A reference can split traffic between targets by weight. The same key, such as a user id, keeps getting the same target while the weights are unchanged.
- [Tested] A reference can hold an ordered failover list, and the client tries each target in order until one succeeds.
- [Tested] Access is denied unless a grant allows it, and a caller that may not read a reference cannot tell whether it exists.
- [Tested] Secret material is kept encrypted in a vault, apart from reference state and history. Returning it needs a separate reveal grant, and every reveal is recorded.
- [Tested] Each change is a new revision with its actor and reason. A rollback restores an earlier binding as a new revision, and a write based on an out-of-date revision is refused.
- [Tested] A revoked reference stops resolving for running clients, pinned or not, and its name is never reused.
- [Tested] An agent reference can pin capability contract digests; an agent whose served contract differs from the pin is refused before any consumer sees it.

## Limits

- You run the Resolver service yourself; the documentation offers no hosted service.
- The change history is not tamper-evident: rows are written once, but nothing signs or chains them.
- Traffic weights are applied in the client. They steer traffic but do not authorize it, so a client that ignores them can choose any target it may read.
- Grants are given to individual API keys; there is no group or role layer yet.
- Changing a secret does not destroy its earlier versions, so pinned revisions keep working. Only revoking the reference destroys the material.
- The vault is a directory on disk. A custody backed by a key management service can be plugged in, but none is shipped or tested.

## Get started

```
npm install @appport/resolver @appport/resolver-client
npx resolver init --tenant acme          # prints the first admin API key once
npx resolver serve --port 4300           # keeps state, keys and the vault in ./.resolver
export RESOLVER_URL=http://127.0.0.1:4300 RESOLVER_API_KEY=<admin key>
```

## Requirements

- An API key issued by the Resolver for every call; the first administrator key is printed once by resolver init
- Grants on a reference pattern: read, reveal (to get secret material), write or admin
- Node.js 22.13 or newer
- In production, a vault key and a verifier key held by the operator (RESOLVER_VAULT_KEY, RESOLVER_VERIFIER_KEY)
- In production, an allowed list of origins before agent references can be bound (RESOLVER_OUTBOUND_ORIGINS)

## When something else is the better choice

- HashiCorp Vault or AWS Secrets Manager: You only need secrets, or need short-lived generated credentials or hardware-backed key management.
- LaunchDarkly or Unleash: You need feature flags with audience targeting, experiments and a product-team interface.
- Consul or etcd: You need service discovery with health checks, or a general key-value store for infrastructure.

## Works with

- AppBoundry: Resolves dependencies when applications execute.
- AppPort: Resolver is itself an AppPort host; capabilities can use resolved dependencies.
- AppPort Services: Uses AppPort Services for API keys and principals, and resolves service endpoints and configurations.
- FeltDB: Stores references, revisions and grants on FeltDB.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
