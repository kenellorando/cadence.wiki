# Development
## Contributing
Please do a quick check-in with maintainers ([open a new issue](https://github.com/kenellorando/cadence/issues) or comment on an existing one) about your intentions before starting development.

## Building the Stack As-Is
If you changed code or updated a container image, append the `--build` flag to rebuild exactly what you have.

1. `docker compose down; docker compose up --build`

## Enabling Developer Mode API
Cadence provides an optionally-enabled API with special administrative controls that may be useful for testing. 

Don't enable development mode on a production server.

1. Edit `config/cadence.env`.
   1. Set `CSERVER_DEVMODE` to `1` (enabled).

# Code Style Guidelines

## Required

- Indentation: 4-width tabs.
- Line Endings: Unix-style `LF`.
- File Endings: End all files with an empty newline.

## Recommended
- Internal variables and function names: `camelCase`.
- Exported variables and function names: `PascalCase`.
- Constant variables and system environment variables: `SNAKE_CASE`.
- For certain names containing an acronym, and the acronym does not come first in the word, write each letter of the acronym in uppercase. If the acronym comes first, write the acronym lowercase.