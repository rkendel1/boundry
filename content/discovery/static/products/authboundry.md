# AuthBoundry

Authority and delegation for people and agents: policy evaluation, delegated authority and permission enforcement at system boundaries.

Status: In development. Details and evidence: https://www.boundry.company/products/authboundry/

## Problems it is for

- How do I let an AI agent act on behalf of a user without giving it all of the user's permissions?
- How do I revoke an AI agent's delegated access so its next request is denied?
- How do I check permissions on the server before an API call or agent tool runs, and fail closed?
- How do I record why an action was allowed or denied, and who it was done for?
- How do I keep a provider credential away from code until the action that needs it is authorized?
- How do I add authorization and delegation to an application that already has its own authentication?

## What it does (checked 2026-12-25)

- [Tested] An action that no policy explicitly allows for the principal is denied.
- [Tested] A delegation cannot give an agent authority that the delegating principal does not have.
- [Tested] Revoking a delegation takes effect on the next decision: the agent no longer has the authority it was lent.
- [Tested] A delegation can have an expiry time, after which it no longer grants authority.
- [Tested] An agent uses delegated authority only when the request names the person it acts for; without that, no delegation is applied.
- [Tested] The server SDK runs the protected operation only after an explicit allow. If the decision is a denial, an error or a timeout, the operation does not run.
- [Tested] An application server asks for decisions with a check credential that is bound to one application, can be revoked, and cannot grant authority.
- [Tested] Enforcement decisions are recorded with the principal, capability, caller, resource and authority revision. If the record cannot be written, the request is denied.
- [Tested] Authority is scoped to a tenant for both people and agents: a grant in one tenant does not apply in another.
- [Tested] Agent credentials expire and are replaced on renewal. Presenting a credential that has already been replaced revokes the whole credential family.
- [Tested] A provider credential held in AuthBoundry custody is released to the calling server only after the action is allowed. The only ready-made provider adapter is for webhooks.
- [Tested] AuthBoundry can run embedded in an application or as a standalone server, and both give the same decisions for the same authority.
- [Tested] For AppPort applications, AuthBoundry can act as the authorizer: a denied capability call does not reach its handler, and a production start without the AuthBoundry authorizer is refused.
- [Tested] The @authboundry/bridge package maps an application's existing verified login to AuthBoundry identity. It ignores raw identity headers and fails closed when there is no verified login.

## Limits

- This release does not provide production implementations of SAML, SCIM, MFA or passkeys, nor PostgreSQL or Redis storage.
- The README describes the local identity, storage, session-id and proxy signature mechanisms as being for development.
- The packaged command-line tool supports Linux and macOS on x64 and arm64. Windows native binaries are not included.
- The gateway mode controls access to routes, not individual effects: a route that is not listed needs a signed-in caller but no specific capability.
- AuthBoundry does not proxy databases or know which organization a record belongs to. It decides on the resource the application names, and the application must load the record under its own rules.
- AuthBoundry is under active development and has not had a formal third-party security audit.

## Get started

```
npm install @authboundry/core
npx authboundry init
npx authboundry studio
npx authboundry status
npx authboundry inspect app.auth
```

## Requirements

- Node.js 24 or newer; the native command-line tool runs on Linux and macOS (x64 and arm64)
- A check credential, kept on the server and bound to one application, to ask for authorization decisions (AUTHBOUNDRY_CHECK_CREDENTIAL, with AUTHBOUNDRY_URL)
- A separate control credential or an owner session to change policies, delegations and application contracts (AUTHBOUNDRY_CONTROL_CREDENTIAL)
- An agent credential for an agent that proves its own identity on a decision
- An encryption key for provider credential custody, only if that feature is used (AUTHBOUNDRY_CREDENTIAL_KEY)
- @appport/core as an optional peer dependency, only for the AppPort integration

## When something else is the better choice

- OpenFGA or SpiceDB: You need relationship-based access over large numbers of individual objects, such as document sharing.
- Open Policy Agent or Cedar: You want a general policy language evaluated next to your services and will build identity, delegation and audit records yourself.
- Auth0, Clerk or Keycloak: The main need is sign-in, single sign-on (including SAML and SCIM), MFA and user management.

## Works with

- AppPort: Governs capability invocation.
- FeltDB: Protects access to durable state.
- AppBoundry: Governs deployment and execution operations.

## What the labels mean

- Tested: Implemented, and an automated test in the product exercises it.
- Implemented: The code exists. No automated test is cited for it here.
- Partial: Some of it works; the text says which part.
- Planned: Intended, not available.
- Not supported: Not offered.
