# Contributing to Coding Pilot

Thanks for your interest in Coding Pilot (DevPilot), a Visual Studio Code
extension for code scanning, fixes, explanations, and test generation.
Issues and pull requests are welcome.

For a new feature, please open an issue first so it can be discussed before
you build it. For a small bug fix, a pull request with a clear description
is fine on its own.

Security vulnerabilities are the one exception: never report them in a
public issue. See [SECURITY.md](SECURITY.md) for private reporting.

## Prerequisites

- Node.js 20 LTS or newer (with npm)
- Visual Studio Code 1.85 or newer
- Git

## Setup

```bash
git clone https://github.com/datascientist970/CodingPilot-.git
cd CodingPilot-
npm install
npm run compile
```

`npm run compile` bundles the TypeScript source in `src/` into
`dist/extension.js` using esbuild (see `esbuild.js`).

## Running and debugging the extension

1. Open this repository folder in VS Code.
2. Run `npm install` and `npm run compile` once.
3. Press **F5** (Run > Start Debugging). This opens an Extension
   Development Host window with Coding Pilot loaded from your working copy.
4. Open any project or file in that window and try the Coding Pilot
   commands from the Command Palette, for example
   `DevPilot: Scan Current File`.

While developing, `npm run watch` rebuilds the bundle on every change.
Reload the Extension Development Host window (Developer: Reload Window)
to pick up a new build.

## Tests

Run the analysis test suite before opening a pull request:

```bash
npm run test:analysis
```

This bundles `scripts/test-entry.ts` and runs it with Node. It must pass
with no failures. If you change analysis behaviour, add or update a test
case in `scripts/test-entry.ts` that covers the change, and say so in your
pull request description.

Also make sure the code type-checks under the project's strict settings:

```bash
npx tsc --noEmit
```

## Branches and pull requests

- Branch from `main`. Use a short descriptive branch name, for example
  `fix/scan-timeout` or `feature/new-language`.
- Keep each pull request focused on one change. Unrelated cleanups belong
  in their own pull request.
- Describe what changed, why, and how you tested it. Link the related
  issue if there is one.
- Make sure `npm run compile`, `npx tsc --noEmit`, and
  `npm run test:analysis` all pass. Continuous integration runs the same
  checks on every pull request.
- Update `CHANGELOG.md` with a short entry under an "Unreleased" heading
  for any user-visible change. Do not bump the version number in
  `package.json`; releases are versioned by the maintainer.

## Commit messages

Write commit messages in the imperative mood with a short summary line,
for example:

```text
Fix duplicate-code detection on short files

The duplicate block check now ignores blocks shorter than the
configured duplicateBlockSize instead of flagging every short file.
```

## Code style

- TypeScript with `strict: true` (see `tsconfig.json`). New code must
  type-check without weakening the compiler settings, and `any` should be
  avoided unless there is no practical alternative; explain it in a
  comment when you use it.
- Target is ES2022 with Node16 modules.
- Match the style of the file you are editing: naming, indentation, and
  comment density.
- Prefer small, focused functions. The extension analyses other people's
  code for long functions and high complexity, so it should hold itself to
  the same standard.

## Secrets rule

Never commit secrets. That means no API keys, tokens, passwords, or
`.env` files, in code, tests, examples, or documentation. Coding Pilot
lets users configure their own AI provider keys; those keys belong in
VS Code secret storage on the user's machine, never in this repository.
Use dummy values in tests and examples. If you accidentally commit a
secret, tell the maintainer immediately so it can be revoked and rotated;
deleting the commit afterwards is not enough.

## License

Coding Pilot is released under the MIT License. By contributing, you agree
that your contribution is licensed under the same terms. See
[LICENSE](LICENSE).
