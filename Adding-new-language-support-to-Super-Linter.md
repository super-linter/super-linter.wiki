If you want to propose a *Pull Request* to add **new** language support, you will need to meet the following criteria:

## What the Pull Request should include

- Updated Documentation
  - `README.md`
  - `docs/disabling-linters.md`
- Updated codebase
  - `.github/linters/.<lintrc>`
  - `TEMPLATES/<template file for language>`
  - `Dockerfile`
  - `lib/linter.sh`
  - `lib/buildFileList.sh`
  - `lib/validation.sh`
  - `lib/worker.sh`
    - Only if your code scanning needs additional corner case work
- Updated test cases
  - `.automation/test/<LANGUGAGE>`
  - `.automation/test/<LANGUAGE>/<good-test-case>`
  - `.automation/test/<LANGUAGE>/<bad-test-case>`
- Updated the test suite
  - `test/inspec/super-linter/controls/super_linter.rb`

All of these changes are needed to allow for the new language to be supported, documented, and tested.

## Example Pull Request

[Enhancement: Add support for google-java-format](https://github.com/github/super-linter/pull/1969) is a good example of all the changes needed to add new language support.
