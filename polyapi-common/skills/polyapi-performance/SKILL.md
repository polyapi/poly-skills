---
name: polyapi-performance
description: Use when designing, writing, changing, or reviewing PolyAPI server functions, client functions, jobs, webhooks, triggers, subscriptions, or Canopy backends, before choosing the function layout and after each change, before reporting the work complete. Also use when investigating 5xx responses, timeouts, throttling, slow executions, cold starts, or high gateway call volume.
---

# PolyAPI Performance

## Overview

Almost everything a function does through the SDK is a request to the shared
PolyAPI gateway, and every server function is a separate deployment with its
own capacity. A solution performs and scales when each execution makes few
gateway requests, each server function on the path is there for a reason and
sized for its callers, and nothing waits for work it does not need.

This skill checks those properties twice: when the design is chosen, and after
each change, before the work is reported complete. It states the outcomes a
solution must meet. How the code meets them follows the active repo's
conventions.

## When to Use

- Planning a workflow, endpoint, job, subscription handler, or Canopy backend
- Adding or changing code on any execution path
- Reviewing a change before it is reported complete
- Investigating 5xx responses, timeouts, throttling, slow executions, cold
  starts, or high gateway call volume

Do not use for documentation-only, comment-only, formatting-only, or test-only
changes.

## Cost Model

| Operation inside a function | Cost |
| --- | --- |
| `vari.<path>.get()` or `.update()` | One gateway request each. The SDK does not cache reads. |
| Call to a server function | One gateway request, plus that function's container. The caller is held until it responds unless the target runs in the background. |
| Call to an API function | One gateway request, plus the external call. |
| Tabi operation | One gateway request per call. The `*Many` operations handle many rows in one. Only `id` and unique columns are indexed by default, so a filter on any other column reads the whole table. |
| `vari.<path>.inject()` | No extra request. The gateway resolves the reference when the receiving function runs. |
| Call to a client function | No request. It runs in the caller's process, on the caller's image, memory, and connections. |

Load is requests per execution multiplied by executions. One extra read is
noise on a daily job and a real cost on a path that runs for every inbound
request.

A server function is a separate deployment: its own containers, a
per-container concurrency setting, and a replica ceiling. By default it scales
to zero when idle, so the first call after an idle period pays a cold start.
Always-on, with a minimum number of replicas, removes the cold start. Always-on
and the replica limits need a PolyAPI administrator. Do not assume either
unless the repo or the user says the function has them.

Every container start builds the Poly library, the generated code behind
`poly.*`, which includes the client functions the function uses. With
`cachePolyLibrary` set, the library is built once after a deploy and every
later start reuses it. The language pack's `polyapi-sdk` skill says how to set
it and whether the runtime offers it.

- An always-on function sets `cachePolyLibrary`, so the replicas added under
  load start quickly.
- A function that scales to zero leaves it off, so each cold start picks up
  the latest client functions.
- An always-on function is redeployed when a client function it uses changes.
  Its running containers keep the code they started with.

A run has limits. The platform stops it after a time limit, and the body of a
function call has a size limit. Work with a natural end, such as a batch, is
sized to fit one run. Work that must stay running, such as a subscriber that
holds a connection open or a loop that calls an API back to back, belongs in a
continuous server function: one always-on worker with no run time limit.
Continuous mode also needs a PolyAPI administrator.

Not every language has continuous mode. The language pack's `polyapi-sdk`
skill says whether it is available. Where it is not released yet, the fix for
such work is to move it to continuous mode at the release. Do not propose a
rework in its place.

## Principles

Each principle has a default. A default may be set aside when the principle is
better served another way. A default that is set aside for a good reason is
not a finding.

### 1. A server function is a deployment and scaling unit, not a code unit

A client function runs inside every server function that uses it. Its
dependencies, memory, threads, and connections become part of each caller's
container. A server function runs in its own containers, with its own image,
settings, capacity, and release cycle. Reaching it costs a gateway request, and
a cold start when it has scaled to zero.

Code is a client function by default, however many functions reuse it. Reuse
alone is not a reason for a server function. Make it a server function when it
carries something its callers should not inherit:

- a custom image, native libraries, or special network or runtime settings,
  which every caller would otherwise need;
- heavy state such as connection pools, worker threads, large caches, or high
  memory use, which would otherwise repeat in every replica of every caller;
- load on a system behind it, such as database sessions, which can be capped
  in one place only when one function owns the connections;
- a different runtime profile: long-running or heavy work, different
  concurrency, or much higher load than its neighbours;
- a different trust boundary or an independent release cycle.

Common layouts that follow from this:

- **Several endpoints of one solution, with similar load:** one router server
  function, bound to the webhooks, that routes each request to a client
  function for that operation.
- **A Canopy app that needs server-side logic:** one server function behind the
  app, routing to client-function handlers. Simple table CRUD stays a direct
  Tabi query, as `canopy-ui` describes.
- **An adapter that holds connections to a database or message broker, used by
  several workflows:** its own server function. Callers pass a batch in one
  call, not one call per item, and the adapter is sized for the sum of its
  callers.

A shared function shares fate and capacity. Its load is the sum of its routes
or callers, served within one function's concurrency and replica limits.
Whatever it does on every request is multiplied by all of them, so keep that
work minimal.

### 2. The source never waits for the work

A caller that does not need the result should not be held until the work
finishes. The default is to run the target in the background
(`serverSideAsync` in TypeScript, `server_side_async` in Python). Background
mode is a setting on the target. A call that is written as asynchronous in the
caller's language still waits for the target.

| Source | Does a background target release it? |
| --- | --- |
| Function calling a server function | Yes. The call returns an acceptance. |
| Trigger that does not wait for a response, such as an error-handler trigger | Yes. |
| Canopy app or an external caller that calls a server function directly | Yes, when it does not need the result. A user who waits for a result needs a fast response. |
| Webhook bound directly to a function | No. The function's response is the webhook's response, so keep it fast and hand heavy work to a background function. |
| Job | No. The job waits for the function to finish, holding a job slot, up to the job time limit. |
| GraphQL subscription | No. The platform waits for the function to finish before it records the event as handled. |

Add a dispatcher, a small server function that accepts the event and starts the
work, only when it has a job of its own:

- the source is a job or subscription, and the work is too long to hold it;
- one event becomes many units of work, or different kinds of heavy work go to
  different functions;
- a cheap check can drop irrelevant events before an expensive function starts.

A dispatcher:

- starts targets that run in the background, and waits only for their
  acceptance;
- does not wait for results, so each unit of work records its own outcome;
- does no heavy work of its own.

Never continue work in a thread, or in a call that is started and not awaited,
after the function has responded. That work is lost when the container is
replaced.

Acknowledging work before it is done moves the delivery guarantee to the
solution. Keep a durable record of what was accepted and a way to reprocess
what did not finish. It also gives up the source's own sequencing, so guard
against a new run starting while the previous one is still working.

Make the work idempotent. An event can be redelivered, a call retried, and a
run started again after it was cut short, so handling the same thing twice must
have the same effect as handling it once.

### 3. Every loop over input has a limit

Work over a list (records, tenants, pages, messages) is limited in two ways.

**In parallel.** Concurrent work has an explicit upper bound, sized to what the
target can take: a server function's concurrency and replicas, or an external
system's rate limit. Make the bound configuration when the right value differs
by environment or will need tuning in production. Unbounded parallel calls turn
one execution into a burst against the gateway and the systems behind it.
Parallelism shortens one execution; it does not reduce load.

A limited loop inside another limited loop multiplies. Two limits of 20 allow
400 calls in flight, so state the product.

**One after the other.** The time for the loop is the number of items
multiplied by the time for one item, and it must fit in the run time limit.

- One run takes a limited number of items.
- Progress is saved as the work goes, after each item or each batch. A run that
  stops early then continues from where it stopped, and does not start again.
- The work for one item makes as few requests as possible (principle 6).

### 4. Telemetry does not hold the request path or load the gateway

- Business code logs through one shared client-function logger, not ad-hoc
  `console.log` or `print` calls.
- A debug or info line never costs a gateway request and never waits on the
  network.
- A warning or error line that must reach an alert or an external system can
  cost a request. The number of such requests in one execution has a limit:
  the lines are collected and sent together, not one request for each line.
- A slow or failing log system never fails or stalls the business flow. Each
  send has a time limit.
- A log line that will not be kept costs nothing: the level is checked before
  the message is built, serialised, or sent.
- The log level is a vari, set per environment, and never a constant in code,
  so it can change without a redeploy. The logger reads it one time for each
  execution at most, and keeps it in memory where memory survives
  (principle 5). The recommended value in production is info or error.
- Logs sent to an external system are batched. The batch is sent before the
  function responds, with a time limit, and not in work that continues after
  the response (principle 2).
- Alerts are summarised per run and sent on a change of state, not once per
  failed item. A condition that is expected and handled, such as a rate limit
  that is retried, does not alert.

The logger can call the log system directly, without an API function, when the
credential for the log system is readable. This is an exception for telemetry
only. When the credential is a secret vari, the batch goes through an API
function, so the credential can be injected. Business calls always go through
API functions.

### 5. Read-mostly state is kept in memory

A value that rarely changes and is needed by every execution is read once per
container and kept in memory, not read on every execution. This covers routing
and lookup tables, configuration, reference data, and the entries that inbound
credentials are matched against.

Memory does not always survive between executions. Where it survives depends
on the language and the execution mode, and the language pack's `polyapi-sdk`
skill says where. Put the cache in a place that survives. A cache in a place
that is rebuilt on every execution saves nothing, and the read still happens
every time. When the function has no place that survives, do not add a cache:
read the value one time for each execution (principle 6).

- Memory only: never written to disk, never logged.
- When several functions need the same state, one shared client function owns
  the read and the cache. The logic is not copied into each server function.
- A new entry works without a redeploy: a key the cache cannot satisfy triggers
  a re-read.
- A removed or changed entry stops being served within a stated window: a
  time-to-live, or a defined event that forces a refresh.
- Re-reads are limited. Unknown keys or wrong values cannot cause a read per
  request, and concurrent requests share one re-read.
- The cache is per container and is lost when the container stops. It pays off
  on paths busy enough to stay warm; a function that scales to zero between
  runs gains nothing from it.
- The same holds for connections and connection pools: they are reused only
  when they are kept in a place that survives.

A cache used to authenticate callers must also meet these conditions. They are
requirements, not defaults:

- A cached secret stays inside the function that checks it. Callers receive
  match or no match, never the value.
- The window sets how long a revoked credential keeps working. Keep it short,
  and tell the user its value.
- When the store cannot be read, the request is rejected. The one exception is
  an outage of the store while a recently read value is cached, and that
  fallback has a time limit.

### 6. Count the gateway requests in each execution

- Read each vari once per execution, at the entrypoint, and pass the value to
  whatever needs it.
- The same holds for any fetched object. The top-level function fetches it once
  and passes it down. Sub-functions take it as a parameter and do not fetch it
  again. Passing it to a client function is free. Passing it to another server
  function puts it in a call body, so pass only the parts needed.
- Use `.inject()` when a value is only forwarded to a `poly.*` call. A secret
  vari can only be injected.
- One owner keeps a shared token fresh; consumers inject it.
- Never pay a request per item when one request can carry the batch. This
  holds for external systems as much as for the gateway.
- A frequent table lookup filters on an indexed column, with an exact match or
  a list of exact values. `contains` cannot use an index.

### 7. External calls go through one shared wrapper

Every call that leaves the platform is wrapped by one shared client function:
an API function call, a database or message broker driver, or a direct HTTP
call. Calls are not made bare, and each function does not wrap them its own
way.

- Every call has a time limit. A call without one can hold its caller until
  the run time limit.
- The wrapper retries a bounded number of times, with backoff, and lets the
  caller switch retries off for a call that is not safe to repeat.
- It backs off when the system answers with a rate limit.

Retries add load to a system that is already failing, and they repeat writes.
Keep them few and spaced, and retry only calls that are idempotent.

The symptoms to look for are in [code checks](./references/code-checks.md).

## The Two Checks

### Design check, before writing code

For each entrypoint the change touches, answer these questions for yourself.
The answers shape the design. They are not findings, and they are not
reported.

1. How often does it run, and what does it loop over? When the repo does not
   say, make a sensible assumption from what the path does.
2. Which server functions are on the path, why is each a separate deployment,
   and does any need always-on, continuous mode, or more capacity than the
   default?
3. Who waits for the work, and do they need the result? Is the work safe to run
   twice?
4. What does the work loop over, in parallel or one after the other? What
   limits each loop, nested loops included?
5. What does every execution read or fetch? What can be kept in memory, and
   does that memory survive between executions?
6. How do logs leave the function?
7. Can the input outgrow one run or one call body? What bounds it, or must the
   work stay running?
8. Which external calls are made, through which wrapper, and with what time
   limit? Is each safe to repeat?

### Completion check, after each change

Do this check each time a change to code on an execution path is ready to
report, however small the change. One piece of work gets one check, not one
check for each edit.

1. Find the workflow that the change belongs to, and read it end to end
   ([Scope](#scope)).
2. Trace the path, callers and callees included, and count the gateway
   requests in one execution. A problem is often in how several functions work
   together, not in one file.
3. Check the code against [code checks](./references/code-checks.md).
4. Fix what is inside the change. In a review that changes no code, fix
   nothing.
5. Give the findings in the reply
   ([Reporting the Findings](#reporting-the-findings)).

## Scope

The unit of a check is the workflow that the change belongs to. It is not the
changed file alone, and it is not the whole repo.

- Start at the changed file and go up to the folder that holds the whole
  workflow: its entrypoints, such as a webhook, a trigger, or a job, and the
  functions they run. The repo's conventions say how workflows are laid out.
- Read the workflow end to end before judging the change: what starts it,
  each function on the path, and what each function calls. Read its overview
  document when it has one.
- When the change touches several workflows, check each one and give one
  reply.
- Follow calls into shared code, such as a logger, an adapter, or a utility,
  as far as needed to count the requests on the path. A problem in shared
  code gets one line in the reply, not a finding, because its fix is outside
  the change.
- When the change is in shared code, check the shared function and how each
  caller calls it: how often, and inside which loops. Do not check the rest
  of each caller's workflow.
- A problem in the workflow that the change did not cause is a finding with
  the status "Open". It is not fixed.
- Check the whole repo only when the user asks for it.
- When the user asks for a review of existing code, check what the user names
  and change no code. Shared code that is part of such a review gets full
  findings.
- Performance never justifies changing behaviour or a contract.

## Reporting the Findings

The completion check ends with the findings in the reply to the user. It does
not write a file.

- Give each finding in the reply: the problem, where it is, its effect, and
  the fix. The most serious finding is first.
- When there are no findings, say so in one line and do not ask about a file.
- When there are findings, end the reply with one question: does the user
  want the findings in a review file? Ask one time for a piece of work. After
  the user says no, do not ask again for that work.
- When nobody can answer, such as in an unattended run or in a subagent, give
  the findings in the final message and do not write a file.
- Repeat each decision the user must make. Also tell the user about any
  problem that is not about performance, because the findings do not contain
  it.

### The review file

Write the review file only when the user asks for it: the user answers yes to
the question, or the user asks for a report or a file. A request to review
code is not a request for a file.

- The file goes in the `docs/reports/` folder of the repo. Create the folder
  if it does not exist.
- Name the file `<timestamp>-performance-review.md`. The timestamp is UTC,
  written `YYYY-MM-DD-HHMM`, as in
  `docs/reports/2026-03-04-1432-performance-review.md`.
- Take the timestamp from the system clock, for example with
  `date -u +%Y-%m-%d-%H%M`. Never guess it.
- Write one file for the piece of work. If the user asks again for the same
  work, update that file. Leave earlier review files as they are.
- The file contains the same findings as the reply. Name the file in the
  reply.

Read [findings and review file](./references/review-file.md) before giving
the findings or writing the file. It gives the rules for a finding, the form
of the reply, the format of the file, the language rules, and examples.

## Stop and Ask

Ask before:

- caching a value that authenticates callers when the requirements in
  principle 5 cannot all be met;
- relying on always-on, continuous mode, or non-default replica limits, which
  are applied outside the repo;
- relying on a frequent table lookup by a column that is not `id` or unique,
  until PolyAPI has added an index for it;
- switching an existing entrypoint between synchronous and background, because
  its callers start receiving an acceptance where they received a result;
- merging or splitting server functions that are already deployed;
- restructuring varis that are already deployed;
- acknowledging work early where no replay path exists and one cannot be added
  within the change.

In a review that changes no code, each of these is the "Decision" line of its
finding.

## Common Rationalisations

| Excuse | Reality |
| --- | --- |
| "It is only one extra read." | Multiply it by how often the path runs. On a per-request path it is one more gateway request for every request. |
| "Traffic is low today." | Size the path for the load it is built for, not for today's traffic. |
| "The existing code does it this way." | Preserve its behaviour, not its cost. Report a finding with the status "Open". |
| "A separate server function is cleaner." | A client function gives the same separation without a container or a hop. |
| "It is shared, so it should be a server function." | A client function is shared just as easily. Split code out for what it carries, not for who uses it. |
| "Calling the adapter in-process saves a hop." | It also puts the adapter's image, pool, threads, and memory into every caller. |
| "The config might change during the execution." | One read per execution is the correct behaviour: an execution should see one consistent value. |
| "Parallel calls make it faster." | Faster for one execution, the same load delivered as a burst. Bound it. |
| "A quick `console.log` is harmless." | Unlevelled output cannot be turned down in production. Use the shared logger. |
| "This is premature optimisation." | These are network round trips and deployments, not micro-optimisations. Counting them takes minutes. |
| "The change is one line, so the file is enough to read." | The cost is in the path, not in the line. Read the workflow end to end. |
| "A file is a better record, so write it." | A file for each change is noise. Give the findings in the reply, and write the file when the user asks. |

## Related Skills

- `polyapi-constructs` for choosing between webhooks, triggers, jobs, vari, and
  tabi.
- `canopy-ui` for when a Canopy app should query Tabi directly or call a server
  function.
- `tabi` for batch operations and pagination.
- The language pack's `coding-standards` for what to log and at which level.
