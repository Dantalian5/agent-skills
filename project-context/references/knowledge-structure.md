# Knowledge structure

## Establish a useful minimum

Inspect the existing entry point, relevant instructions, task conventions and a bounded sample of implementation, configuration and verification sources. Keep useful material in place. Before choosing a home, inspect relevant ignore rules, documentation builds, package includes and publication workflows as text. A tracked or ignored path alone proves no audience boundary. Use `docs/index.md` only where suitable. If public docs already exist, reuse an authorized internal entry point or resolve placement before adding internal notes. Link from project instructions only when edits there are authorized. Otherwise report the proposed pointer.

Use these defaults only where the repository has no equivalent. Create a location with its first useful document. Avoid a parallel wiki, new root task system, empty directories, sample tasks or mandatory planning tools.

| Location | Responsibility |
| --- | --- |
| `docs/index.md` | Route objectives to the smallest relevant evidence. Include how to find work by identifier or title. |
| `docs/wiki/` | Current flows, boundaries, invariants, development guidance, non-obvious dependencies and durable decisions. |
| `docs/tasks/` | Work, outstanding outcomes and historical verification. |
| `docs/contracts/` | Interfaces this project owns, including file formats, protocols, events, public APIs and command behavior. |
| `docs/resources/` | Curated external references with a reason to consult each. Prefer maintained links over copies. |

Keep integration behavior in the wiki and provider references in resources. Link approved external requirements directly and identify what applies. Avoid downloading manuals or importing sensitive examples.

## Domain knowledge

Keep approved business rules, exceptions and terminology independent of implementation details. Label observed behavior separately. Link rules to their authoritative requirements and affected checks. When recurring ambiguity warrants a glossary, map business terms (including translations) to precise meanings and code symbols. Distinguish similar concepts such as billing account and authenticated user. Prefer an existing area page for a few terms.

Optional [domain knowledge example](../examples/domain-knowledge.md).

## Contracts and decisions

Map affected interface operations to their maintained definition, implementation and relevant checks. For OpenAPI, connect operations or tags to routes, handlers and tests where applicable. Identify manual versus generated artifacts. Update the maintained contract or generation source for authorized interface changes and follow the project's permitted verification workflow. Never hand-edit generated output, invent a specification or install tooling to complete a map.

Keep rationale near the relevant rule. Use a separate decision record only when tradeoffs affect multiple areas or would be costly to reconstruct. Link superseded decisions to their replacements and preserve history.

Optional [architecture decision example](../examples/architecture-decision.md).

## Organize existing material

An explicit organization request covers routine, unambiguous moves and renames within scope. Setup alone does not. Check incoming links, build and publication paths, generators, tooling and external consumers first. Classify by purpose and authority. Keep required locations intact and link to them.

Preserve content and history, repair affected references and verify destinations. Ask before deletion, overwriting, replacing a required system or a move with unresolved consequences. Report ambiguous placements, inaccessible references and material left in place. At setup completion identify the entry point, changed paths, inspected scope and unknowns.
