# Code Checks

Symptoms to look for in the code and its call path during the completion
check. How the code reaches each outcome follows the active repo's
conventions.

Tables headed "Required outcome" describe waste inside the code, which is
fixed. Tables headed "Default outcome" describe structure, where the default
may be set aside for a good reason.

## Vari Reads

| Symptom | Required outcome |
| --- | --- |
| `.get()` inside a loop, or inside a helper called once per record, message, or row | One read per execution, with the value passed to whatever needs it |
| The same vari read more than once in one execution, including by a caller and the function it calls | One read, passed down |
| A vari read when the module loads | The read happens inside the handler. A load-time read runs on every cold start, and a failed read breaks every function that imports the module |
| `.get()` whose value is only forwarded to a `poly.*` call | `.inject()` |
| A value assembled locally before it is forwarded, such as a prefix added to a credential | The vari stores the final form, so it can be injected |
| Several small non-secret config varis that are always read together | One object vari. Values that are updated on their own stay separate |
| A rarely changing value read on every inbound request | Kept in memory, in a place that survives between executions (principle 5) |

## Kept State

| Symptom | Required outcome |
| --- | --- |
| A cache, a connection, or a connection pool kept in a place that is rebuilt on every execution | Kept in a place that survives between executions, as the language pack's `polyapi-sdk` skill describes |
| The runtime gives this function no place that survives | The cache is removed, or continuous mode is requested where the language has it. A cache that never hits adds code and saves nothing |
| State shared by executions that run at the same time, with no protection | The state is safe for concurrent use, and concurrent executions share one re-read |

## Tokens and Credentials

| Symptom | Required outcome |
| --- | --- |
| A token fetched per call, per record, or per request | One owner refreshes it into a secret vari well inside its lifetime; consumers inject it |
| A handler that checks expiry and refreshes when asked | The same single owner. Refresh on demand only after an authentication failure. Checking on every call pays a read each time, and callers near expiry all refresh at once |
| A credential sent with a raw HTTP call from business code | A trained API function, so the credential can be injected. Telemetry is the one exception (principle 4) |
| Inbound credentials matched against a vari read on every request | The entries are kept in memory by one shared client function (principle 5) |
| A credential cache filled once and never refreshed, so a new or removed client needs a redeploy | A miss or mismatch triggers a re-read, and entries expire within a stated window |
| A re-read on every miss or mismatch | Re-reads are limited, so wrong credentials cannot cause a read per request |
| Credential cache logic copied into each server function | One shared client function |
| A cached secret returned to business code or written to a log | The check returns match or no match, and the value stays inside it |

## Function Calls

| Symptom | Required outcome |
| --- | --- |
| A server function called once per item in a loop | The batch is passed in one call, or the shared logic is a client function |
| A server function that exists only to share code | A client function |
| A synchronous call to a server function, where the caller uses neither the result nor the failure | A background target |
| A call written as asynchronous in the caller's language and treated as a background call | Background mode set on the target. The call still waits for the target without it |
| A call started and not awaited, or work continued in a thread after the function responds | Background mode on the target. Work kept in the process is lost when the container is replaced |
| The same block of reads and calls copied across sibling functions | One shared client function, so a fix is made once |
| The same object fetched by more than one function on a call path | The top-level function fetches it once and passes it down |
| A whole object passed to another server function when only part of it is used | Only the parts needed |

## External Calls

| Symptom | Required outcome |
| --- | --- |
| External calls made bare, or wrapped differently in each function: API function calls, database or message broker drivers, direct HTTP calls | One shared client-function wrapper with a time limit, bounded retries, and backoff |
| Retries with no limit or no delay | Few retries, spaced out |
| A retried call that is not safe to repeat, such as a create or a payment | Retries switched off for that call |
| An external call with no time limit | A time limit in the wrapper |

## Tabi

| Symptom | Required outcome |
| --- | --- |
| A Tabi operation per row in a loop | One `*Many` operation for the batch |
| A frequent lookup that filters on a column that is not `id` or unique | The lookup uses an indexed column, or an index on that column is requested from PolyAPI |
| `contains` used for a frequent lookup | An exact match or a list of exact values |

## Loops and Fan-out

| Symptom | Default outcome |
| --- | --- |
| A loop that makes requests for each item, with no limit on the number of items | One run takes a limited number of items, and the time for the loop fits in the run time limit |
| Progress saved only after the last item | Progress is saved after each item or each batch, so a run that stops early continues from where it stopped |
| Parallel calls over a list with no limit | Bounded concurrency, sized to what the target can take |
| A hard-coded limit whose right value differs by environment or needs tuning in production | The limit is configuration |
| A limited loop nested inside another limited loop | The product of the two limits is within what the target can take |

## Entry Points and Function Layout

| Symptom | Default outcome |
| --- | --- |
| A separate server function for each endpoint of one solution, where the endpoints have similar load and none needs its own deployment | One router function, with a client function per operation |
| A Canopy app that calls several server functions | One server function behind the app; direct Tabi queries for simple table CRUD |
| Shared code that brings a custom image, native libraries, special network settings, or its own connection pool, threads, or large cache into every caller | Its own server function, called with a batch and not once per item |
| A user-facing or time-critical path through a function that scales to zero | Always-on is requested from PolyAPI, not assumed |
| An always-on server function without `cachePolyLibrary` | `cachePolyLibrary` set where the runtime offers it, so replicas added under load start quickly |
| `cachePolyLibrary` set on a function that scales to zero | Left off, so each cold start picks up the latest client functions |
| A client function changed while an always-on server function that uses it is left as deployed | That server function is redeployed |
| A job or subscription bound to a function whose work is too long to hold the source | A dispatcher that starts a background target (principle 2) |
| A dispatcher that only forwards one call, from a source a background target would release | No dispatcher; a background target |
| A dispatcher that waits for its targets' results | Each unit of work records its own outcome |
| Work acknowledged before it is done, with no record of what was accepted | A durable record and a way to reprocess what did not finish |
| Handling the same event, call, or run twice would duplicate a record, a message, or a charge | The work is idempotent |
| Work that must stay running, such as a subscriber or a loop that calls an API back to back, built as a job that restarts on a schedule | A continuous server function. Where the language does not have continuous mode yet, the move waits for its release, and no rework replaces it |
| A batch whose input can outgrow one run or one call body | A bound on what one run takes |

## Logging

| Symptom | Required outcome |
| --- | --- |
| `console.log` or `print` in business code | The shared client-function logger |
| A server function or API function call for each debug or info line | Debug and info lines cost no gateway request |
| A server function or API function call for each warning or error line | The lines of one execution are collected and sent together, with a limit on the requests in one execution |
| An awaited network call for each log line | Lines are batched, and each send has a time limit |
| A batch of logs sent in work that continues after the function responds | The batch is sent before the response, with a time limit |
| A message or payload built for a log line that the current level drops | The level is checked first |
| A log level fixed in code, or one value shared by every environment | The level is a vari set per environment; info or error in production |
| The log-level vari read for every log line | Read one time for each execution at most, and kept in memory where memory survives (principle 5) |
| A slow or failing log system that fails or stalls the business flow | Logging failures never reach the business flow, and any final flush is time-boxed |
| An alert sent for every failed item | One summary per run, or an alert on a change of state |
