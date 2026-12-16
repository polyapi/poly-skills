---
name: polyapi-sdk
description: Use when configuring the native PolyAPI Python SDK, checking generated types or function deployment, or using Flow resource cleanup and server-function logs.
---

# Skill: PolyAPI SDK

## Purpose

Reference guide for writing correct PolyAPI Python code: setup, type system rules, deployment commands, and known SDK quirks that must be handled to avoid runtime and generation errors.

## When to use

Load this skill before writing any PolyAPI Python code. The rules here are non-obvious and diverge from standard Python conventions in ways that cause silent failures if ignored.
For exception ordering and logging behaviour, also follow `coding-standards`.

---

## Python version

Match the target repo's pinned Python and SDK versions. Verify with `python --version`.
The PolyAPI Python project template pins `polyapi-python==0.3.21` for PolyAPI
Release 35; do not upgrade a repo's pin without being asked.

---

## TypedDict — critical rule

**Always import `TypedDict` from `typing_extensions`, not from `typing`.**

```python
# CORRECT
from typing_extensions import TypedDict, NotRequired, Literal, Any

# WRONG — will cause type inference failures in the PolyAPI SDK
from typing import TypedDict
```

Use annotations supported by the pinned SDK at deployed function boundaries.
For example, `0.3.20.dev4` parses `list[str]`, `dict[str, str]`, `str | None`,
and a `None` return as `Any`; it recognizes `List[str]`, `Dict[str, str]`, and
named local types. Verify emitted argument/return schemas, including optional
and no-return types. Internal annotations follow a separate path.

```python
from typing import List

def echo_tags(tags: List[str]) -> List[str]:
    return tags
```

---

## Circular import pattern — critical rule

**Never reference `poly.<context>.<Type>` inside a `TypedDict` definition when deploying to the same context.**

The SDK generator creates `__init__.py` files that import all functions. Cross-referencing a type from a sibling function in the same context causes a circular import at SDK load time.

Redeclare the `TypedDict` locally in each file that needs it. Do not import sibling SDK types from the same context.

A single-source-file deployer does not bundle neighboring `_types.py` or helper
modules. Keep required runtime types/helpers inline unless bundling is supported.

---

## Webhook-linked SFX contract — critical rule

A webhook passes these three arguments to its server function, whether the
function is bound directly to the webhook (the default) or invoked through a
trigger. Verify the actual function signature; ordinary and security functions
can differ:

| Argument | Type | Contents |
| --- | --- | --- |
| `__event` | `dict` | Request body or event payload |
| `headers` | `dict` | HTTP request headers |
| `params` | `dict` | Query and path parameters |

With a direct binding the call is synchronous and the function's return value
is the webhook's response.

When a shared HTTP router sits in front of the SFX, `headers` often includes keys such as `X-Http-Method`, `X-Original-Uri`, `Authorization`, and `X-Force-Log`.

---

## SFX function shape

Match the actual return contract: a security function can return `bool`, while an
HTTP handler may return a `dict`. Follow `coding-standards` for exception ordering and logging, and follow any project-specific standards skill for the boundary payload and status-setting pattern.

---

## Core rules

- Use the repo's pinned SDK, environment, and existing setup/deploy commands;
  do not introduce Flow as a prerequisite for a native-CLI repo. Reuse its
  configured connection instead of reinstalling or upgrading the SDK.
- Refresh the SDK after catalog changes unless the deploy command already does so;
  keep generation and deployment on the same target.
- Import `TypedDict` from `typing_extensions`, never from `typing`.
- Verify deployed argument and return schemas with the pinned SDK parser.
- The `--context` must match the active repo's naming conventions.
- Match webhook handler arguments to the webhook's direct binding or trigger mapping.
- Match the function's return contract and handle top-level failures cleanly.
- Use `coding-standards` for exception handling structure, plus any project-specific standards skill for repo-specific boundary behaviour.

## Reference

See `./references/REFERENCE.md` for setup commands, deployment commands, type mapping, circular import examples, webhook-linked SFX conventions, SFX runtime behaviour (memory between executions, async call variants, library build at start, continuous mode), and virtual environment notes.

## Flow Operations

For scoped resource deletion, server-function log retrieval, running a job
once, or Release 35 push behaviour (webhook bindings, job intervals,
subscription updates, server-function settings), read
[`references/FLOW.md`](./references/FLOW.md). It covers the current Python
Flow interface, exact/descendant contexts, preview/apply boundaries, deletion
verification and log pagination. Discover the target repo's available commands
before using these template examples.

For OpenAPI/Swagger API Function training, use `api-function-training` when
installed. Its dedicated workflow covers operation selection, saved models,
plain-text descriptions and native SDK verification. A copied SDK skill does
not require installing Flow into a native-CLI project.
