This is a monorepo containing web projects.
Use `npm` as the package manager.
Apps live in `apps` and cannot import other app code.
Reusable packages live in `packages`, allowing the code inside to be shared.
TypeScript should be kept as strict as reasonably possible to prevent type issues.
Apps should own as much of their own commands and tooling as possible, only sharing when there is value added.