# TypeScript PolyAPI SDK Reference

## Toolchain Discovery Checklist

Before changing runtime code or deployment flow, inspect the active repo for:

- package manager and lockfile (`pnpm`, `npm`, `yarn`)
- build scripts
- sync or push scripts
- how function metadata is declared
- existing `polyapi` dependency version
- neighboring tests that prove the expected calling pattern

In a typical PolyAPI TypeScript workspace, those signals come from
`package.json`, workflow structure under `src/` or `workflows/src/`, and
neighboring `*.test.ts` files.

## Imports

Use direct imports from `polyapi`:

```typescript
import poly, {
  type PolyClientFunction,
  type PolyServerFunction,
  polyCustom,
  tabi,
  vari,
} from 'polyapi';
```

Only import the helpers you actually use, but keep them sourced from
`polyapi` directly.

## Function Metadata

Many TypeScript PolyAPI repos keep function metadata inline:

```typescript
const polyConfig: PolyServerFunction = {
  name: 'routePaymentEvent',
  context: 'platform.payments.orchestration',
  description: 'Routes incoming payment events to the correct handler',
};
```

Keep this aligned with the deployed function name and context referenced by the
webhook's `serverFunction` binding or, when one is used, a trigger artifact.

Server functions can also set two runtime settings in `polyConfig`:
`serverSideAsync: true` ("Run in Background": a call returns `202` with an
execution ID and can run longer than 30 minutes) and `containerConcurrency`
(requests per replica; `null` removes the override). When only these settings
change, Flow applies them without redeploying the code.

`cachePolyLibrary: true` is another server-function setting. By default every
container start rebuilds the Poly library, the generated code behind `poly.*`,
including the client functions the function uses. With the setting on, the
library is built once after a deploy and every later start reuses it.

- Set it on an always-on function, so the replicas added under load start
  quickly. Redeploy that function when a client function it uses changes,
  because it keeps the client-function code it was deployed with.
- Leave it off on a function that scales to zero, so each cold start picks up
  the latest client functions.

Changing `cachePolyLibrary` redeploys the function. To turn it off, set it to
`false`; removing the key keeps the deployed value. Outside Flow, pass
`--cache-poly-library` to `poly function add`.

Other repos may use separate function metadata JSON instead. Follow the active
repo pattern; do not mix patterns inside one codebase unless the repo already
does.

## Entrypoint Shape

Server and client entrypoints should usually be a single default async export
typed with the generated contract:

```typescript
export default async function routePaymentEvent(
  input: schemas.Platform.Payments.WebhookInput
): Promise<schemas.Platform.Payments.WebhookOutput> {
  // ...
}
```

Prefer generated `schemas.*` and `tabi.*` types directly when they already
represent the real platform contract.

A server function that handles a webhook receives `(eventPayload, headers,
params)`: the request body, the request headers, and the query and path
parameters. The arguments are the same whether the function is bound directly
to the webhook (the default) or invoked through a trigger. With a direct
binding the call is synchronous and the function's response is the webhook's
response.

## Memory Between Executions

A server function runs each execution in a new worker process. The process
stops when the execution ends, so nothing in memory survives to the next
execution. This includes module-level variables, caches, connection pools, and
the module-level variables of a client function.

- A value can be reused inside one execution.
- Always-on keeps a started worker ready. This gives a faster start. It does
  not keep state.
- A continuous server function keeps one worker for its lifetime, so memory
  survives there. Use it when a cache or a connection must survive between
  executions.

## Status Handling

At webhook boundaries, some repos set HTTP status explicitly:

```typescript
polyCustom.responseStatusCode = 400;
```

Only do this at the boundary handler that owns the HTTP response semantics.
Do not scatter status mutation through internal helpers.

## Build, Sync, and Test Loop

Use the repo’s existing command path instead of inventing a new one.

For example, a workspace-managed repo might expose scripts like:

```bash
pnpm install
pnpm --filter workflows test
pnpm --filter cli run build && cli push
```

Treat those as repo-specific examples, not global defaults. The reusable rule
is:

1. Discover the existing build and sync path from the repo.
2. Run it after TypeScript or artifact changes.
3. Run the nearest targeted tests before finishing.

## Platform-First SDK Generation

Generated SDK paths are not local declarations. They reflect platform state.
This applies to functions, `vari`, `tabi`, schemas, webhooks, triggers,
subscriptions, jobs, and other generated PolyAPI constructs.

When code needs a new generated path:

1. Create or update the checked-in artefact.
2. Confirm existing user authorization covers the deployment target and scope;
   obtain missing authorization before executing the deploy command.
3. Deploy the artefact with the approved `ENVPATH`.
4. Regenerate the SDK from the same PolyAPI environment.
5. Use the generated `poly.*`, `vari.*`, `tabi.*`, or `schemas.*` path
   directly in code.

Do not paper over missing SDK state with local `.d.ts` shims,
`@ts-expect-error`, `as unknown as`, namespace aliases, or untyped property
access.

## Review Checklist

- Are imports coming directly from `polyapi`?
- Are `poly.*` and `vari.*` references called through generated namespaces
  directly, without `as unknown as` casts or local platform aliases?
- If a generated path was missing, was the artefact deployed and SDK
  regenerated instead of bypassing the type system?
- Does the entrypoint use generated platform types where available?
- Does metadata stay aligned with deployed context and the webhook binding or
  trigger wiring?
- Did the change follow the repo’s existing build or sync path?
- Was the pinned `polyapi` version treated as an intentional dependency?
