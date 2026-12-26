<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
  <img alt="consigne" src="docs/logo-light.svg" height="64">
</picture>

consigne manages your global agent instructions: the user-level files that
coding agents such as Claude Code and Codex load in every session.

It is at an early stage: the command does nothing yet beyond `--version` and
`--help`. Backups of those files come first, then an audit of what is in them,
then rendering each agent's file from small fragments. The
[design](docs/design.md) describes the plan.

## Install

Needs Go 1.26 or later, on macOS or Linux:

```bash
go install github.com/chocs-cat/consigne/cmd/consigne@latest
```

## Development

`make check` runs golangci-lint (with gofumpt and goimports), the tests, and
`go vet` for macOS, as CI does; `make fmt` formats the code.

## License

MIT; see [LICENSE](LICENSE).
