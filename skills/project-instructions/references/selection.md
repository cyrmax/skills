# Select project rules

Use only the questions that apply. Do not copy this list into AGENTS.md.

## Stack and checks

Use manifests, CI configuration, and documentation to identify the actual stack and commands. Is there a pinned SDK version, a nonstandard build procedure, or an important platform constraint? Point to the source rather than copying a value that may change.

For Python, point to the project's Ruff configuration if it uses Ruff; do not prescribe a strict Ruff setup for every project. For Flutter, use the existing Dart and Flutter settings, and mention FVM only if the project uses it. Require Android device checks when the change calls for them, not for every source edit.

## Domain

What incorrect result would cause harm or defeat the purpose of the product? What must the agent keep separate or not disclose?

- Games with hidden information: who may see each event, where the authoritative state lives, and how to verify reproducibility.
- Personal or medical data: what the product stores or transmits, which outputs are observations, calculations, or forecasts, and what the product actually claims. Do not infer legal obligations from the product name. For legal questions, check the applicable jurisdiction and sources separately.
- Accessibility: which user workflows depend on keyboard or screen reader interaction, and what can be checked automatically or must be verified manually. Avoid vague requirements such as “make it accessible.”
- Devices and research: the boundary between observation and recording, the conditions of the experiment, which raw data to retain, and where a result is still a hypothesis.

Include a rule only when its applicability is established. For other domains, derive rules from the actual workflows rather than forcing these examples to fit.

## Architecture and project stage

If a decision is already in force, which boundary must not be crossed, and why? Where is the current decision documented? Do not repeat a full class map.

If a decision is open, what constraints are known and what experiment could inform the choice? Do not turn an experiment into a permanent rule.

In a large repository, which subsystems actually need different rules? Point to entry points and contracts rather than listing every file.

In a third-party project, which rules belong to the team and which are personal? Do not make team instructions depend on a personal instructions file.
