# Markdown navigation

## Make the index self-contained

When establishing or adapting an index, include brief guidance for readers without this skill. Reuse equivalent guidance. Explain how to find an area or task, follow conditional dependencies, recover from missing entries and verify or maintain facts. Optional [project index](../examples/project-index.md).

## Route by intent

Use the terms people search for, including symptoms and meaningful aliases. Group by responsibility. Give each entry a reason to open it and a route to the relevant source and check when known, directly or through an area page. Point directly to the source if a page would only restate the code. Use the path convention below.

Use only verified project paths in real documents. State material gaps. Keep the root map short. When independent questions require unrelated sections, route through an area page or propose a split if reorganization needs approval. Avoid file inventories, long summaries and lists of historical tasks.

## Write for a future change

Lead with the behavior or question the note resolves. Include only useful sections. Describe boundaries, flows, invariants, failure modes, rationale, implementation symbols and relevant checks. Prefer stable paths and symbols over brittle line numbers. Record an inspected revision or date when evidence is version-sensitive. Avoid timestamp churn on rereads.

Explain why a dependency matters and when to follow it. Optional [change impact example](../examples/change-impact.md). Keep the rule in one place. For reverse lookup, search incoming links and relevant notes for changed paths, symbols and domain terms, including former names after moves. Verify matches against actual consumers. Avoid duplicating this information in a separate registry. Avoid automatic traversal of every neighbor.

## Portable links and Obsidian

- Respect existing vault and publication conventions. Prefer relative Markdown links with explicit extensions, stable simple headings and encoded spaces. Preserve established wikilinks. Check anchors in the intended renderer when available. Do not assume identical heading normalization across tools.
- Distinguish paths relative to the containing note from code references relative to the repository root. If the vault covers only documentation, show outside code as repository-relative inline paths with symbols. Avoid machine-specific URLs. Do not change vault settings or expand access.
- Add optional YAML `aliases` only for real search synonyms, preserving existing properties. Keep important terms visible in prose for plain text search. No plugin, generated graph, required metadata or manual backlink list is necessary.
