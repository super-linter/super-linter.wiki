# Versions

## Version 1.X
This was the initial release of the **Github Super-Linter**. It had all basic functionality and worked as a single Action ran against your codebase. This is the legacy format of the code and will be broken down in newer versions to allow for more granular usage and streamline of Action.

### Logic of ENV vars
In this version, all `ENV` vars pertaining to the running of linters were defaulted to **true**, and you could set individual linters to **false**. The plus side of this was that if any new languages were added to the **GitHub Super-Linter**, the next run of your code would have the new language being validated as well. This could prove to be problematic to many codebases and was decided to go the other direction in future versioning.

## Version 2.x
This is the newest iteration of the codebase. It changes some default logic to allow for running the linters more granularly to allow for future improvements. The main change in this logic was changing the way `ENV` flags are passed to the **GitHub Super-Linter**. In previous versions, all `ENV` flags were defaulted to **true** and you had to specify which linters to specifically disable by setting to **false**. In the new logic, all linters are defaulting to `true` unless you specify any `ENV` variables. At that point, only the specified linter will run for that run of the **GitHub Super-Linter**. This will allow for breaking apart the linter into multiple concurrent runs and streamline the linting process.

### Upgrading from v1.x to v2.x
- If no env configs option were being used in v1.x, no action needed
- If env configs options were being used in v1.x, take action below
  - For all languages in your codebase, you should explicitly set a true or false value for each
  - EX: codebase with Ansible and Go code: `VALIDATE_ANSIBLE=false`  ➡ `VALIDATE_ANSIBLE=false VALIDATE_GO=true`