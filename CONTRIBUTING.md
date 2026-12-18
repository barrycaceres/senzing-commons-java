# Contributing

Welcome to the project!

We encourage contribution in a manner consistent with the [Code of Conduct](CODE_OF_CONDUCT.md).
The following will guide you through the process.

There are a number of ways you can contribute:

1. [Asking questions](#questions)
1. [Requesting features](#feature-requests)
1. [Reporting bugs](#bug-reporting)
1. [Contributing code or documentation](#contributing-code-or-documentation)

## License

This repository is licensed under the Apache License, Version 2.0, as stated
in the [LICENSE](LICENSE) file.

By submitting a contribution, you agree that it is your own work, that you
have the right to submit it, and that it is licensed under the same Apache
License, Version 2.0 that covers this repository.

No separate contributor license agreement is required.

## Questions

Open a [GitHub issue](https://github.com/barrycaceres/senzing-commons-java/issues)
and describe what you are trying to do. Questions are welcome in the issue
tracker; there is no separate support channel for this repository.

If your question is about Senzing itself rather than this library, start with
the [Senzing documentation](https://docs.senzing.com/).

## Feature Requests

All feature requests are "GitHub issues".
To request a feature, create a
[GitHub issue](https://help.github.com/articles/creating-an-issue/)
in this repository.

When creating an issue, there will be a choice to create a "Bug report" or a "Feature request".
Choose "Feature request".

## Bug Reporting

All bug reports are "GitHub issues".
Before reporting on a bug, check to see if it has
[already been reported](https://github.com/barrycaceres/senzing-commons-java/issues).
To report a bug, create a
[GitHub issue](https://help.github.com/articles/creating-an-issue/)
in this repository.

When creating an issue, there will be a choice to create a "Bug report" or a "Feature request".
Choose "Bug report".

## Contributing code or documentation

Contributions of code and documentation are welcome, under the terms
described in [License](#license).

### Setting up a development environment

#### Set Environment variables

These variables may be modified, but do not need to be modified.
The variables are used throughout the installation procedure.

```console
export GIT_ACCOUNT=barrycaceres
export GIT_REPOSITORY=senzing-commons-java
```

Synthesize environment variables.

```console
export GIT_ACCOUNT_DIR=~/${GIT_ACCOUNT}.git
export GIT_REPOSITORY_DIR="${GIT_ACCOUNT_DIR}/${GIT_REPOSITORY}"
export GIT_REPOSITORY_URL="git@github.com:${GIT_ACCOUNT}/${GIT_REPOSITORY}.git"
```

#### Clone repository

Get repository.

```console
mkdir --parents ${GIT_ACCOUNT_DIR}
cd  ${GIT_ACCOUNT_DIR}
git clone ${GIT_REPOSITORY_URL}
cd ${GIT_REPOSITORY_DIR}
```

### Coding conventions

Java in this repository follows the shared
[`java-coding-standards`](https://github.com/senzing-garage/java-coding-standards),
pinned as the `.java-coding-standards` submodule. The headline rules are an
80-character line limit, Allman braces for type and method declarations,
same-line braces for control flow, and javadoc reflowed to fill the line.

Apply them as you write rather than reformatting afterwards. The canonical
formatter is in the submodule and accepts files or directories:

```console
python3 .java-coding-standards/tooling/scripts/format_file.py src/main/java
```

Checkstyle enforces the same rules and must pass before a pull request is
opened:

```console
mvn -Pcheckstyle validate
```

### Testing

Tests use JUnit Jupiter and run with Maven:

```console
mvn test                       # everything
mvn test -Dtest=ClassName      # one class
mvn test -Dtest=ClassName#method
```

Surefire runs test classes in parallel, so a test must not depend on another
test's state or on the order in which classes run.

Two patterns matter if you touch environment variables or standard output.
Use `system-stubs-jupiter` programmatically at the method level rather than as
an annotation, and mark any test that redirects `System.out` or `System.err`
with `@Execution(ExecutionMode.SAME_THREAD)` plus the relevant
`@ResourceLock` -- those streams are JVM-wide, so concurrent redirects race.
Where both locks are needed, declare `SYSTEM_OUT` before `SYSTEM_ERR` so the
ordering is consistent across the codebase and cannot deadlock.

### Pull Requests

Code in the main branch is modified via GitHub pull request.
Follow GitHub's
[Creating a pull request from a branch](https://help.github.com/articles/creating-a-pull-request/)
or
[Creating a pull request from a fork](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) instructions.

Accepting pull requests is at the discretion of the repository owner.
