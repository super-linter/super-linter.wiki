# Versions

## Version 1.X
This was the initial release of the **Github Super-Linter**. It had all basic functionality and worked as a single Action ran against your codebase. This is the legacy format of the code and will be broken down in newer versions to allow for more granular usage and streamline of Action.

## Version 2.x
This is the newest iteration of the codebase. It changes some default logic to allow for running the linters more granularly to allow for future improvements. The main change in this logic was changing the way `ENV` flags are passed to the **GitHub Super-Linter**. In previous versions, all `ENV` flags were defaulted to **true** and you had to specify which linters to specifically disable by setting to **false**. In the new logic, all linters are defaulting to `true` unless you specify any `ENV` variables. At that point, only the specified linter will run for that run of the **GitHub Super-Linter**. This will allow for breaking apart the linter into multiple concurrent runs and streamline the linting process.