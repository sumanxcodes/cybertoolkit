# Building the Project

> Fill in actual commands once the project is scaffolded — this is a placeholder structure for the agent to populate during initial setup, then keep current.

## Setup
```bash
npm install
```

## Dev server
```bash
npm run dev
```

## Run test vector suite
```bash
npm run test
```

## Standard production build (hosted multi-file)
```bash
npm run build
```

## Offline single-file build
```bash
npm run build:offline
```
Output: a single self-contained `.html` file with network-dependent tools (DNS/WHOIS) excluded. Must be smoke-tested by opening directly via `file://` protocol with network access disabled, not just `localhost`. See `docs/REQUIREMENTS.md` §4.7.2.

## License check (run before any release)
```bash
npm run license-check
```
Fails the build if a new dependency introduces an unreviewed GPL/AGPL/copyleft license. See `docs/DECISIONS.md` #3, #4.

## Lint / format
```bash
npm run lint
```
(Use the linter/formatter for style — don't ask the agent to manually enforce formatting that a tool should handle.)
