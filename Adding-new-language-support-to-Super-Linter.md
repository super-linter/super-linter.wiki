## What the Pull Request should include

If you want to propose a *Pull Request* to add **new** language support, it should include:

- Updated Documentation
  - `README.md`
  - `docs/disabling-linters.md`
- Updated codebase
  - `.github/linters/.<lintrc>`
  - `TEMPLATES/<template file for language>`
  - `Dockerfile`
  - Dependencies in the `dependencies` directory
  - `lib/linter.sh`
  - `lib/buildFileList.sh`
  - `lib/validation.sh`
  - `lib/worker.sh`
    - Only if your code scanning needs additional corner case work
- Updated test cases
  - `.automation/test/<LANGUGAGE>`
  - `.automation/test/<LANGUAGE>/<good-test-case>`
  - `.automation/test/<LANGUAGE>/<bad-test-case>`
- Updated the test suite to check for installed packages and the commands that your new linter needs:
  - `test/inspec/super-linter/controls/super_linter.rb`

All of these changes are needed to allow for the new language to be supported, documented, and tested.
