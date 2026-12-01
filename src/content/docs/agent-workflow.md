---
title: Agent Workflow
description: Use Thinai as a model-first source of truth for coding agents.
---

Thinai is designed to be read by coding agents as well as people. The model
describes the domain; the agent implements code using the repository’s
conventions. There is no code generator.

## Interfaces

Use whichever interface is available:

- **LSP** — diagnostics, completion, definitions, references, document symbols
  with bounded-context breadcrumbs, hover, formatting, and code actions.
- **CLI** — model export, context slices, impact, validation, and an MCP server.
- **MCP** — structured model queries for agents that support tool calling.

All three read the same model. The model remains the source of truth.

## Behavior specifications

The model validates structure; it does not validate behavior text. Code is where
behavior is verified — tests are the only thing that can confirm a precondition
holds or a postcondition is honoured. An agent's job is to keep the two pointed
at each other: read the model, write the code, and use the diagnostics to catch
structural mistakes before they reach review.

## Agent skill

The public repository includes a Thinai skill for agent harnesses at
[`.agents/skills/thinai-model`](https://github.com/thinai-lang/thinai-lang.github.io/tree/main/.agents/skills/thinai-model).
Copy that directory into an agent’s skill directory when the harness supports
`SKILL.md` folders.

With the CLI installed, you can install the bundled copy into the current
project:

```bash
thinai-cli skill --copy
```

That writes `.agents/skills/thinai-model`, including the references and
validated examples. Use `--out` to choose another directory and `--force` to
replace an existing copy.

The skill has a thin entry point plus on-demand references:

- `references/authoring.md` — condensed language and authoring guide;
- `references/validation.md` — validation checklist;
- `references/examples/` — small validated models.

Load the references for design or authoring work. For model consumption, the
entry point and the MCP/CLI tools are enough.

Install the CLI with `npm install -g thinai-cli@alpha` or run it with
`npx thinai-cli@alpha`. The commands below assume `thinai-cli` is on `PATH`.

## Inspect the model

```bash
thinai-cli inspect path/to/model.tni --out model.json
```

The output uses the `thinai-model-v1` schema. Element IDs are canonical and
kind-prefixed. Each element reports `visibility` (immediate exposure),
`publicApi` (fully visible from the context boundary), and `exposedBy` (the
modules that expose it directly). Relationships report a semantic `role` and a
`kind` of `reference` or `qualifier`:

```text
Aggregate:Ordering.Order
Field:Ordering.Order.Order.id
IntegrationEvent:Ordering.OrderPlacedV1
```

## Request a context slice

Prefer one aggregate, bounded context, module, or contract over loading the
whole model.

```bash
thinai-cli context path/to/model.tni Aggregate:Ordering.Order --format md
```

The slice includes the root, its members, relevant dependencies, contracts, and
the relationships between included elements. Module and cross-context visibility
metadata is preserved.

## Report impact

```bash
thinai-cli impact path/to/model.tni ValueObject:Ordering.Order.OrderId --json --depth 2
```

The report lists the changed element, its descendants, incoming references, and
the elements that reference it. `--depth` follows reverse references up to the
requested level (default 1), and `--limit` caps the returned affected elements
(default 200). Check `totalAffected`, `returned`, and `truncated` before
assuming the report is complete.

## Validate

```bash
thinai-cli validate path/to/model.tni
```

The CLI validates the source file and its transitive imports. For a multi-file
bounded context, validate the root so its parts are included; validating a part
reports an unrooted-part diagnostic. The CLI does not discover files that import
the source file. Use a workspace-aware client for the complete model unit.

## MCP server

```bash
thinai-cli mcp path/to/model.tni
```

The server is read-only. Available tools:

- `list_elements` — filter by kind, context, or text; paginate with `offset`/`limit`.
- `search_elements` — case-insensitive search by ID, name, or qualified name.
- `resolve_element` — exact qualified-name lookup with optional `kind` and `context`.
- `get_element` — one element with its source, properties, and direct relationships.
- `get_context` — task-scoped model slice.
- `get_dependencies` — filter by `direction`, `kind` (`reference`, `qualifier`, or `all`), and exact `role`; paginate with `offset`/`limit`.
- `get_visibility` — context, module path, exposure, `visibility`, and `publicApi`.
- `get_source` — exact declaration text from a loaded model document, bounded by `maxCharacters`.
- `validate_model` — reload and validate the model.
- `impact_of_change` — direct or transitive reverse-reference impact with `depth` (default 1, maximum 10) and `limit` (default 200, maximum 1000).

Dependency results default to semantic `reference` edges. Pass
`kind: "all"` to include `qualifier` edges, which represent module and namespace
path segments. Use exact `role` filters such as `invokes`, `emits`, or `type`.

`resolve_element` matches the `qualifiedName` exactly and case-sensitively. It
returns the full element when there is one match, and summaries when several
elements share the name:

```json
{ "qualifiedName": "Ordering.Order" }
```

`get_source` accepts only a model element ID. It never accepts an arbitrary
filesystem path and reads only documents in the loaded model:

```json
{ "id": "Aggregate:Ordering.Order", "maxCharacters": 4000 }
```

Use MCP when the agent supports structured tool calls but not LSP or shell
commands. Use the CLI when shell access is available. Use LSP for editor and
agent navigation.

## Workflow

1. Locate the model and the relevant bounded context.
2. Request a context slice.
3. Respect module exposure and cross-context boundaries.
4. Implement code using the repository’s language and framework conventions.
5. Validate the model and run the repository’s tests.
6. Check that every touched aggregate, event, contract, and exposed operation has
   a code counterpart.

## Model rules to preserve

- `identifier` fields reference a value object declared in the same aggregate.
- Module visibility requires exposure and, for sibling modules, `depends on`.
- Cross-context use requires a mirror, shared kernel, integration event, or
  published query contract.
- Domain events are context-private; integration events are cross-context
  contracts. An integration event is handled only outside its owning context.
- Put `Conformist`/`AntiCorruptionLayer` on customer endpoints and
  `OpenHostService`/`PublishedLanguage` on supplier endpoints. A wrong-side
  pattern is a warning.
- A query repository uses either `reads from` or a projector-maintained read
  model; prefer separate repositories instead of mixing forms.
- Data objects are boundary shapes, not domain state.
- Primitives are `string`, `boolean`, `integer`, `decimal`, `date`, `time`, and
  `instant`.

A deterministic conformance manifest and `thinai verify` workflow are planned
for a future release.
