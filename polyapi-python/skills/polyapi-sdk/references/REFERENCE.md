# polyapi-sdk Reference

## Setup commands

Use the repo's pinned environment and package manager first. The native CLI
examples below apply when that is the repo's chosen workflow; use its existing
Flow or other deploy commands where configured. Setup, generation, and deployment
require an explicitly selected, authorized target. Reuse the target repo's
configured connection and SDK instead of reinstalling or upgrading them. Use
the repo's `uv`, `venv`, or other documented runner; Flow may already perform
SDK regeneration after deployment.

```bash
python -m polyapi setup
python -m polyapi generate
```

Refresh the SDK after catalog changes unless the deploy command already does so.
Native `function add` in `0.3.20.dev4` regenerates unless `--skip-generate` is used;
generate and deploy against the same target.

## Python version

Match the target repo's pinned Python and SDK versions.

## Type mapping reference

| JSON Schema type | Python type |
| --- | --- |
| `integer` | `int` |
| `number` | `float` |
| `string` | `str` |
| `boolean` | `bool` |
| `array` | `List[ItemType]` from `typing`, or `list[ItemType]` with verified parser support |
| `object` | local `TypedDict` or a verified dictionary annotation |
| `void` | Verify the emitted schema; `None` alone may parse as `Any` |

In `0.3.20.dev4`, top-level `list[str]`, `dict[str, str]`, `str | None`, and a
`None` return parse as `Any`; `List[str]`, `Dict[str, str]`, and named local types
are recognized. Check emitted argument/return schemas. `TypedDict` fields follow
a separate schema path.

## Deployment commands

```bash
python -m polyapi function add process_event ./server/process_event_sfx.py --context example.events --server
python -m polyapi function add normalize_event ./client/normalize_event_cfx.py --context example.events --client
```

## Webhook-linked SFX contract

A webhook passes these arguments to its server function, whether the function
is bound directly to the webhook (the default) or invoked through a trigger.
Verify the actual contract; this is not every server or security function's
signature:

| Argument | Type | Notes |
| --- | --- | --- |
| `__event` | `dict` | Request body or event payload |
| `headers` | `dict` | HTTP request headers |
| `params` | `dict` | Query and path parameters |

In router-driven HTTP flows, `headers` often includes `X-Http-Method`, `X-Original-Uri`, `Authorization`, and `X-Force-Log`.

## Circular import pattern

Never reference `poly.<context>.<Type>` inside a `TypedDict` definition when deploying to the same context.

**Symptom:**

```text
AttributeError: partially initialized module 'polyapi.poly' has no attribute 'utils'
(most likely due to a circular import)
```

**Fix:** redeclare the `TypedDict` locally in each file that needs it. A
single-file deployer needs required runtime types/helpers in the submitted file
unless it explicitly supports bundling neighboring modules.

```python
from typing_extensions import TypedDict

class PlatformLoggingConfig(TypedDict):
    site: str
    api_key: str

class InitLoggerParams(TypedDict):
    platform_config: PlatformLoggingConfig
```

After fixing, regenerate:

```bash
python -m polyapi generate
```

## SFX function shape

Match the actual return contract: a security function can return `bool`, and other
functions may return supported scalar or structured types. The HTTP-handler
example below returns a `dict`; use `coding-standards` for exception ordering,
logging, and boundary behavior.

```python
async def my_function_sfx(__event: dict, headers: dict, params: dict) -> dict:
    if "required_param" not in params:
        return {"error": "missing required_param"}  # Adapt to the repo boundary contract
    return {"ok": True}
```

Use the active repo's standards skill for project-specific logger wiring and boundary payload rules.

## SFX runtime behaviour

**Memory between executions.** The runtime runs the code of a server function
again on every execution, so a top-level variable in a server function starts
empty each time. The process stays alive between executions. State survives in
two places:

- the top-level variables of a client function;
- a module that the code registers in `sys.modules`.

Executions can run at the same time on separate threads of one process.
Protect shared state with a lock.

**Async call variants.** A generated `<name>_async(...)` call is the asyncio
form of the same call. It still waits for the target to finish. A call returns
before the work is done only when the target sets `server_side_async`.

**Library build at start.** A container builds the Poly library each time it
starts. `generate_contexts` in `polyConfig` limits the build to the listed
contexts, and a smaller library gives a shorter start.

**Caching the library.** With `cache_poly_library` on, the library is built once
after a deploy and every later start reuses it. Set it on always-on functions.
Leave it off for functions that scale to zero, so each cold start picks up the
latest client functions. Redeploy a cached function when a client function it
uses changes. Set it in `polyConfig` (`"cache_poly_library": True`) or deploy
with `--cache-poly-library` (`polyapi-python` 0.3.22 or later);
`--cache-poly-library=false` turns it off.

**Continuous mode.** A continuous server function is not available for Python
yet. When work must stay running, such as a subscriber that holds a connection
open, tell the user that the work needs continuous mode and that Python does
not have it yet. In a review, the fix is to move the work to continuous mode
when it is released. Do not propose a rework of the existing code in its
place.

## Virtual environment

```bash
.\.venv\Scripts\Activate.ps1
.\.venv\Scripts\activate.bat
source .venv/bin/activate
pip install -e ".[dev]"
```
