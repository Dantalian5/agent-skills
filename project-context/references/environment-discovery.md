# Environment discovery

During setup, identify the project shape and sources of development guidance. Expand only for components whose tooling or interactions matter to the objective. A library, firmware project, data pipeline or documentation repository may have no running service.

## Identify the applicable scope

- Start with project instructions, workspace declarations and the nearest component documentation. Inspect permitted manifests, version pins, build definitions, lockfile names and relevant CI steps as needed. Avoid reading large lockfiles or generated trees by default.
- In a mixed repository, distinguish shared tooling from component-specific runtimes, package managers, build targets and checks. For cross-component work, identify the shared interface, producer, consumers and checks on each side. Respect nested instructions and separate ownership or access boundaries. Do not infer one stack from a root manifest or apply a sibling's commands globally.
- Follow relevant includes and overrides as text within allowed paths. Prefer the project's declared workflow. If declarations disagree, identify their scopes and report unresolved differences. Do not guess installed versions or select a tool by popularity.

## Record only useful evidence

Link the source of each important prerequisite, working directory, target and check. Explain when a component needs another service or generated artifact. Distinguish declared configuration, inspected runtime state and checks actually run. Avoid duplicating volatile settings or host-specific paths.

Where present, inspect relevant permitted mise declarations (`mise.toml`, `.mise.toml`, `.mise/config.toml`) and Compose files or equivalents. Identify non-sensitive task names, roles, mounts, ports and dependencies only when helpful. Do not require mise, containers, a package manager or a particular operating system.

## Keep discovery passive

Never evaluate templates, source shell files, read protected environment files, dump resolved configuration, run hooks, invoke trust operations or contact services to populate a page. Declared settings cannot prove isolation, a running service or a matching checkout. Follow applicable execution policy, including `local-execution-safety` where required, before selecting or running project commands or invoking mise. Report missing evidence without installing or starting anything.
