# Contributing to AToolZ

We're glad you're interested in contributing! Every toolkit in the AToolZ org follows the same structure and conventions, so once you know one, you know them all.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [VS Code](https://code.visualstudio.com/) (latest stable)
- Git

### Setup

1. Fork the repository you want to contribute to
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/TOOLKIT_NAME.git
   cd TOOLKIT_NAME
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Open the project in VS Code:
   ```bash
   code .
   ```
5. Press **F5** to launch the Extension Development Host and test your changes live

### Running Tests

```bash
npm run test:e2e
```

Tests run inside a VS Code instance using `@vscode/test-electron`. They cover completions, hovers, diagnostics, and other provider behaviors against real fixture files in `src/test/fixtures/`.

## Project Architecture

Each toolkit follows a consistent structure:

```
src/
├── data/           # JSON/TS data files (attributes, directives, schema definitions)
├── providers/      # VS Code language feature providers
│   ├── completions.ts
│   ├── hovers.ts
│   └── diagnostics.ts
├── utils/          # Shared helpers (parsing, document analysis)
├── test/
│   ├── suite/      # Test files
│   └── fixtures/   # Sample files for testing
└── extension.ts    # Entry point (registers providers)
```

**Data layer**: static or parsed data that describes the tool's API surface (attributes, config keys, CLI flags, etc.).

**Providers**: implement VS Code's API interfaces (`CompletionItemProvider`, `HoverProvider`, `DiagnosticCollection`, etc.) using the data layer.

**Utils**: document parsing, position analysis, and shared logic used across providers.

## How to Add a New Feature

### Adding a Completion

1. Add the data to the appropriate file in `src/data/`
2. Update the completion provider in `src/providers/completions.ts` to use the new data
3. Add a fixture file in `src/test/fixtures/` that exercises the new completion
4. Write a test in `src/test/suite/` that asserts the completion appears

### Adding a Hover

1. Add documentation content to `src/data/`
2. Update the hover provider in `src/providers/hovers.ts`
3. Add test coverage

### Adding a Diagnostic

1. Define the validation rule in the diagnostic provider (`src/providers/diagnostics.ts`)
2. Add fixture files that trigger the diagnostic
3. Write tests asserting the diagnostic message, range, and severity

## Code Style

- **TypeScript strict mode** is enabled in all projects
- **esbuild** bundles the extension for production
- Use `const` by default, `let` when mutation is needed
- Prefer early returns over deep nesting
- Keep functions focused and small
- No `any` types unless absolutely unavoidable (and document why)

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add completion for new hx-on:* attributes
fix: prevent false diagnostic on multi-line values
docs: update README with new hover screenshots
refactor: extract attribute parsing into shared util
test: add e2e tests for Zellij layout completions
chore: bump vscode engine to 1.95.0
```

The format is `type: description` in lowercase. Keep the subject line under 72 characters.

## Pull Request Process

1. Create a feature branch from `main`:
   ```bash
   git checkout -b feat/my-feature
   ```
2. Make your changes and ensure tests pass
3. Push to your fork and open a PR against the upstream `main` branch
4. Fill out the PR template
5. A maintainer will review your PR. We aim to respond within a few days.

## Proposing a New Toolkit

Think a developer tool deserves a proper VS Code toolkit? Open a [Feature Request](https://github.com/atoolz/.github/issues/new?template=feature_request.yml) with:

- The tool name and what it does
- Current state of VS Code support (existing extensions, gaps)
- What features a toolkit should include
- Links to the tool's documentation and schema (if any)

Good candidates are tools that have a configuration file format or DSL with no good editor support.

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## Questions?

Open a thread in [GitHub Discussions](https://github.com/orgs/atoolz/discussions). We're happy to help you get started.
