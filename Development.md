> This page describes the methods and guidelines developers should follow while working with the Cadence codebase.

# Contributing
**Please check-in with maintainers ([open a new issue](https://github.com/kenellorando/cadence/issues) or comment on an existing one) about your intentions before starting development.**

## Workflow


### Branches
The default branch is `master`. 

- New releases are cut from the `master` branch.
- New development branches should checkout from from master.

### Versioning
Cadence releases are tagged and named using a `v` plus `major.minor.patch` convention, e.g. `v5.3.1`. 

- `major` is a change which breaks any API defined in the [API Reference](https://github.com/kenellorando/cadence/wiki/API-Reference).
- `minor` is a new feature, or any significantly large modification.
- `patch` is a trivial (not unimportant) change or small bug fix.

Pre-releases are named more arbitrarily, using the expected version with a `-prototype` label appended, e.g. `v5.2.0-prototype`. Multiple pre-releases of the same version append incrementing letters, such as `v5.2.0-prototype.b` or `v5.2.0-prototype.c`.


## Rebuilding the Stack As-Is
If you changed code or updated a container image, append the `--build` flag to rebuild exactly what you have.
```bash
$ docker compose down; docker compose up --build
```

## Using the Developer API
Cadence provides an optionally-enabled API with special administrative controls that may be useful for testing.

- Check the [API Reference](https://github.com/kenellorando/cadence/wiki/API-Reference) for API endpoints labeled `[DEVMODE]`.
- Don't enable development mode on a production server.

To enable developer mode, edit `config/cadence.env`. Set `CSERVER_DEVMODE` to `1` (enabled).

## Code Style Guidelines

### Required

- Indentation: 4-width tabs.
- Line Endings: Unix-style `LF`.
- File Endings: End all files with an empty newline.

### Recommended
- Internal variables and function names: `camelCase`.
- Exported variables and function names: `PascalCase`.
- Constant variables and system environment variables: `SNAKE_CASE`.
- For certain names containing an acronym, and the acronym does not come first in the word, write each letter of the acronym in uppercase. If the acronym comes first, write the acronym lowercase.