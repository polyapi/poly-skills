# Review File

How to write the performance review file that the completion check ends with.

## What Goes in the File

The reader is a developer who must decide what to fix. The file contains
findings and nothing else.

- A finding is one problem with one fix. If there is no fix, do not write it.
- A finding covers the full call path of the problem. When a server function
  and the functions it calls cause the problem together, that is one finding.
  "Where" lists each place in call order.
- The same problem in several places is one finding, and "Where" lists each
  place. The problem is the same when the cause and the fix are the same.
  This includes a problem in shared code, such as a logger or a wrapper: do
  not repeat it for each caller.
- Each finding can be read alone. Do not refer to another finding.
- Each finding gives a number or a missing limit: requests for each item, a
  time limit, a size. Do not use words such as "slow", "many", or "heavy"
  without a number.
- Do not describe how the code works. Do not write what is correct, what does
  not apply, or what could not be verified.
- When a fact is not in the repo, make a sensible assumption from the code and
  continue. Write the assumption only when the finding is wrong without it, as
  one short sentence in "Problem".

Do not write a finding for:

- a fixed cost on a path that does not run for each request or event, such as
  one more read in a job;
- a test tool or a debug function that no production path calls. Test or
  debug code that runs on a production path is not excluded;
- a design choice that the repo documents with its reason, unless it can fail,
  time out, or lose work;
- a problem that is not about performance or scaling. Tell the user about it
  in the closing message.

## Order

Number the findings and put the most serious first.

| Level | Meaning |
| --- | --- |
| High | The path can fail, time out, or lose work. |
| Medium | The cost of one execution increases with the size of its input: requests, time, or memory for each item. |
| Low | One execution has a fixed cost that is not necessary, on a path that runs for each request or event. |

Inside a level, put a finding that loses work first. After that, put first the
finding on the entrypoint that runs most often.

## Format

```markdown
# Performance review: <what was changed or reviewed>

- Reviewed: <YYYY-MM-DD HH:MM> UTC
- Findings: <n> high, <n> medium, <n> low
- Paths: relative to `<folder>`
- Checked, no problem found: <entrypoint>, <entrypoint>

## 1. <The problem in one sentence> (<level>)

- **Problem:** <what the code does, with a number>
- **Where:**
  - `<path>:<line>` <what happens here>
  - `<path>:<line>` <what happens here>
- **Effect:** <what fails, or what it costs>
- **Fix:** <what to do, written as an instruction>
- **Status:** <"Fixed in this change" or "Open">
- **Decision:** <what the user must decide>
```

- **Paths:** when the paths start with the same folder, name the folder on
  this line and write each path relative to it. Leave the line out when the
  paths are relative to the root folder of the repo.
- **Checked, no problem found:** list each entrypoint that was read and that
  no finding names in "Where". Leave the line out when there is no such
  entrypoint.
- **Problem:** 3 sentences or fewer. A longer problem is more than one
  finding.
- **Fix:** give a value, such as a limit or a time, only when the code or the
  repo gives a basis for it. If not, tell the developer to set the value, and
  say what it depends on.
- **Status:** write it when the work changed code. Leave it out of a review
  that changes no code.
- **Decision:** write it only when the fix changes what a caller or a user
  receives, needs a PolyAPI administrator, waits for a feature that is not
  released for the language, or needs a name or a value that only the user
  can give.
- When there are no findings, write `Findings: none` and stop after the
  heading lines.

## Language

Write the file in Simplified Technical English (ASD-STE100):

- A sentence has 20 words or fewer and one idea.
- Use the active voice and the present tense.
- Write each fix as an instruction: "Read the vari one time for each run."
- Use one name for one thing. Do not change the word for the same function,
  vari, or table.
- Do not use words that give an opinion, such as "very", "clearly", or
  "unfortunately".

## Example

`docs/reports/2026-03-04-1432-performance-review.md`, for a change to an order
export job:

```markdown
# Performance review: order export job

- Reviewed: 2026-03-04 14:32 UTC
- Findings: 1 high, 1 medium, 1 low
- Paths: relative to `src/`
- Checked, no problem found: platform.orders.cancel

## 1. The export job can stop before it saves its progress (High)

- **Problem:** The job exports all open orders in one run. It makes 3 gateway
  requests for each order. The number of orders has no limit.
- **Where:**
  - `orders/server/exportOrders.ts:88` loops over all open orders.
  - `orders/client/sendOrder.ts:41` reads 2 varis for each order.
  - `orders/client/sendOrder.ts:67` calls an API function for each order.
  - `orders/server/exportOrders.ts:131` saves the cursor after the last order
    only.
- **Effect:** A run that reaches the run time limit does not save the cursor.
  The next run exports the same orders again.
- **Fix:** Read the 2 varis one time for each run. Set a limit on the orders
  in one run, so that the run fits in the run time limit. Save the cursor
  after each batch.
- **Status:** Fixed in this change.

## 2. Each warning makes one server function call (Medium)

- **Problem:** The logger calls the alert function for each warning line. An
  order with 10 invalid lines makes 10 calls.
- **Where:**
  - `orders/client/validateOrder.ts:30` logs one warning for each invalid
    line.
  - `utils/client/log.ts:52` calls `platform.alerts.send` for each warning,
    with a time limit of 10 seconds.
- **Effect:** The number of gateway requests increases with the number of
  invalid lines. Each call can hold the order for 10 seconds.
- **Fix:** Collect the warnings of one execution. Send them in one call before
  the function responds.
- **Status:** Open.
- **Decision:** One alert for each execution replaces one alert for each line.
  Confirm that this is acceptable.

## 3. The router reads the route table on each request (Low)

- **Problem:** The router reads `vari.platform.orders.routes` on each request.
  The value is the same for each request.
- **Where:**
  - `orders/server/router.ts:24` reads the vari.
- **Effect:** Each request makes 1 gateway request that is not necessary.
- **Fix:** Keep the value in memory, in a place that survives between
  executions. Set a time-to-live, so that a changed route is in use after a
  known time.
- **Status:** Open.
```

A review that finds no problem:

```markdown
# Performance review: order cancel endpoint

- Reviewed: 2026-03-09 09:05 UTC
- Findings: none
- Checked, no problem found: platform.orders.cancel
```
