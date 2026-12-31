# Contributing

## Setup

`mise install` installs the pinned tools ([mise](https://mise.jdx.dev)), and `prek install` turns on the commit hooks. The test also needs docker, or podman with `CONTAINER=podman`, and `jq`.

```sh
make check          # lint, test, secrets, fleetlint; what CI runs
make check-fast     # without the test
```

## Making a change

- One concern per pull request, against `main`. Open an issue first for a new input or a change to an existing one.
- A change users notice gets a line under `[Unreleased]` in CHANGELOG.md. The inputs are the component's interface.
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).

## Reporting a vulnerability

See [SECURITY.md](SECURITY.md); do not open a public issue.
