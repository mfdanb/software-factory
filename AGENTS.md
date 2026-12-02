# Software factory

This repository supplies the blueprint for the OpenCode skill `@initialize-factory`. The skill should be usable from any Git repository: find the target Git root, inspect its instructions, language, build and test commands, and conventions, then generate the project-local `@factory` skill, subagents, and starter history there. Preserve existing files and report conflicts.

Use [`factory-loop.canvas`](factory-loop.canvas) as the single source of truth for the generated factory: its workflow, roles, files, and rules. Bundle the canvas with the initializer so it is readable wherever the skill runs. Generate the factory definitions at invocation time.

Keep the canvas small enough to understand in a few minutes. Update it directly when the factory changes.
