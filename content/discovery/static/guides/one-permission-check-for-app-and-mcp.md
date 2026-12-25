# One permission check for your app and its MCP tools

Expose application functions to agents as MCP tools without a second set of permission rules, and without letting tool arguments decide who the caller is.

Published 2026-12-25. https://www.boundry.company/guides/one-permission-check-for-app-and-mcp/

The quickest way to give an agent access to your application is a separate MCP server with a few tools that call your database. It works in an afternoon. It also creates a second place where access is decided, and the two will drift apart: someone tightens a rule in the application, and the agent keeps the old one.

The MCP specification says servers must implement proper access controls. It leaves how to you. Two rules avoid most of the trouble.

## Rule one: the check belongs to the function

Put the permission on the function, not on the route or the tool. Every way in then passes the same check, including the ones added next year.

AppPort is built this way. A function is declared once with the permission it needs, and the check runs before the function on every transport. ([evidence](https://www.boundry.company/products/appport/#authorization-before-execution)) The MCP tools are made from the same declaration, so there is no second list to keep up to date. ([evidence](https://www.boundry.company/products/appport/#mcp-tools))

## Rule two: arguments never say who is calling

Tool arguments are written by a model, and a model writes what it read. If a tool accepts a `userId`, then a sentence in a web page can choose the user. Identity has to come from the connection: the token the request arrived with, checked by your own login.

In AppPort the host supplies the caller's identity, and an MCP client cannot set it through arguments or metadata. ([evidence](https://www.boundry.company/products/appport/#mcp-keeps-authorization))

## Both rules, running

Lee may make refunds and Sam may not. Each tries it from the application, and through an agent:

```
// One function, one permission check, reached from the application and by an agent over MCP.
// npm install @appport/authorization @appport/core @appport/mcp @appport/protocol @appport/schema && node one-permission-check.mjs
import { permissionAuthorizer } from '@appport/authorization';
import { createApplication, defineCapability } from '@appport/core';
import { createMcpHandler } from '@appport/mcp';
import { createRequest } from '@appport/protocol';
import { s } from '@appport/schema';

const refunds = [];
const refund = defineCapability({
  name: 'refund.create',
  version: 1,
  description: 'Refund an order',
  input: s.object({ order: s.string(), amount: s.number() }),
  output: s.object({ id: s.string(), by: s.string() }),
  authorization: ['refunds:write'], // leave this out and the capability is public
  handler: (input, { session }) => {
    refunds.push(input);
    return { id: `refund-${refunds.length}`, by: session.principal.id };
  },
});
const app = createApplication({ application: { id: 'com.example.shop', name: 'Shop', version: '1.0.0' }, capabilities: [refund], authorizer: permissionAuthorizer() });

// Your own login decides who holds a token. Here, two people and what they may do.
const session = (id, permissions) => ({ id: `session-${id}`, principal: { id, type: 'user' }, permissions, applicationId: 'com.example.shop', createdAt: new Date().toISOString() });
const sessions = { 'token-lee': session('lee', ['refunds:write']), 'token-sam': session('sam', []) };

// From the application: the same dispatch every transport uses.
const direct = (token, input) => app.handleRequest(createRequest({ requestId: crypto.randomUUID(), capability: { name: 'refund.create', version: 1 }, input }), { session: sessions[token], transport: 'http' });

// From an agent: MCP over HTTP. The bearer token says who is asking; nothing in the arguments can.
const mcp = createMcpHandler(app, { context: ({ headers }) => ({ session: sessions[String(headers.authorization).replace('Bearer ', '')] }) });
const agent = async (token, args) => {
  const res = await mcp(new Request('http://shop.example/mcp', {
    method: 'POST',
    headers: { authorization: `Bearer ${token}`, 'content-type': 'application/json', accept: 'application/json, text/event-stream' },
    body: JSON.stringify({ jsonrpc: '2.0', id: 1, method: 'tools/call', params: { name: 'refund_create', arguments: args } }),
  }));
  const { result, error } = await res.json();
  return result?.structuredContent ?? result?.content?.[0]?.text ?? error;
};

const order = { order: 'A-17', amount: 25 };
console.log('app,   lee:', JSON.stringify((await direct('token-lee', order)).output));
console.log('agent, lee:', JSON.stringify(await agent('token-lee', order)));
console.log('app,   sam:', (await direct('token-sam', order)).error?.code);
console.log('agent, sam:', await agent('token-sam', order));
console.log('agent, sam, claiming to be lee:', await agent('token-sam', { ...order, principal: 'lee', permissions: ['refunds:write'] }));
console.log(`refunds made: ${refunds.length}`);
```

It prints:

```
app,   lee: {"id":"refund-1","by":"lee"}
agent, lee: {"id":"refund-2","by":"lee"}
app,   sam: FORBIDDEN
agent, sam: FORBIDDEN: Missing permission: refunds:write
agent, sam, claiming to be lee: INVALID_INPUT: Input for refund.create@1 is invalid: principal: is not an accepted property; permissions: is not an accepted property
refunds made: 2
```

The last attempt is the interesting one. The agent sends `principal: "lee"` along with the order. The input is refused, because the function never declared such a field, and Sam's permissions would have applied in any case.

## Three things to watch

- **A function that declares no permission is public.** That is AppPort's documented default. In plain JavaScript a misspelled option name is ignored, and the function is open. We made exactly that mistake while writing this page. Use TypeScript, which rejects it, and test that a caller without permission is refused.
- **A list of tools is not a permission.** AppPort's MCP adapter lists every tool the application publishes and refuses at the call. If the names themselves are sensitive, filter the list. FeltKit does this by role, and still checks a direct call to a hidden tool. ([evidence](https://www.boundry.company/products/feltkit/#mcp-agent-access))
- **Permission is not approval.** Lee's agent may do everything Lee may do, at any speed. For actions that cannot be undone, require a person to approve each one. ([evidence](https://www.boundry.company/products/feltkit/#approval-required))

## When not to use this

- Your tools only read public data. There is nothing to protect.
- You want agents to use someone else's API. AppPort's adapter works for AppPort applications, not for arbitrary APIs. ([evidence](https://www.boundry.company/products/appport/#mcp-scope))
- You need a login. AppPort does not have one; you bring your own. ([evidence](https://www.boundry.company/products/appport/#no-identity-provider))
