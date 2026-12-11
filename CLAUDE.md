# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Go module `github.com/zr70v/test`: a small client for the OpenRouter API. It wraps `github.com/anthropics/anthropic-sdk-go` (v1.75.0) and points it at `https://openrouter.ai/api/v1` (`OpenRouterBaseURL` in `client/openrouter.go`).

Go version: `go.mod` declares `go 1.24.7`. The README says "Go 1.19 or higher", which is out of date. Treat `go.mod` as the source of truth.

## Layout

- `main.go` - entry point (package `main`). Sends one hardcoded prompt to `typesafe/jev-router` and prints the reply.
- `client/openrouter.go` - the client: `New(apiKey string) *Client` and `(*Client).SendMessage(ctx, model, message string) (string, error)`.
- `client/openrouter_test.go` - tests for the client package.
- `examples/basic.go` - standalone example (package `main`). Run it with `go run examples/basic.go`, not `go run ./examples`.

## Commands

Use the Makefile targets from the repo root:

- `make build` - builds `bin/openrouter-client` (verified working).
- `make test` - runs `go test -v ./...` (verified passing).
- `make run` - runs `go run main.go`. This makes a real API call and needs `OPENROUTER_API_KEY`.
- `make fmt` - runs `go fmt ./...`.
- `make lint` - runs `golangci-lint run ./...`. **Currently fails** with 2 staticcheck findings (SA5011, possible nil pointer dereference) in `client/openrouter_test.go`, one reported at line 22. Fix these before relying on the target in CI.
- `make clean` - removes `bin/` and runs `go clean`.

Plain Go equivalents also work: `go vet ./...` (currently clean), `gofmt -l .` (currently no output).

## Configuration

- `OPENROUTER_API_KEY` is read by `client.New("")` when no key is passed.
- `client.New` **panics** if no key is available. This is deliberate and documented in the README. Do not change it without asking.
- Never commit keys. `.env` and `.env.local` are git-ignored; keep it that way.

## Behavior to preserve

- `SendMessage` sets `MaxTokens: 1024` and sends a single user text message. It returns only the first content block, and only if that block is `text`. Changing any of this changes the public contract, so flag it first.
- Errors are wrapped with `fmt.Errorf("...: %w", err)`. Keep that so callers can use `errors.Is` and `errors.As`.

## Known gaps

- `bin/` is not in `.gitignore`. `make build` leaves an untracked `bin/` directory. Add `bin/` to `.gitignore` or avoid committing it.
- The README's Go version is stale (see above).

## Git

- Develop on `claude/optimistic-cray-6pmrip` unless told otherwise.
- Before committing, run `make test` and `go vet ./...`. Run `make lint` as well, but expect it to fail until the staticcheck findings above are fixed.
