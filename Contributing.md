# Contributing

The short version lives in
[CONTRIBUTING.md](https://github.com/thiagocorreanet/mestre-yoda/blob/main/CONTRIBUTING.md)
and
[AGENTS.md](https://github.com/thiagocorreanet/mestre-yoda/blob/main/AGENTS.md).
This page explains what those constraints are protecting.

## Setup

```bash
git clone https://github.com/thiagocorreanet/mestre-yoda.git
cd mestre-yoda
npm ci
npm run verify
```

Node 24. No editor plugins, no build step, no watch mode. `npm run verify` runs
the tests and then the catalog integrity check, and it is the only gate.

## The rules that are not negotiable

**The provider stays read-only in the `0.1.x` line.** Do not add filesystem
mutation behind an existing command. If you believe a command needs to write,
that is a protocol conversation before it is a code change.

**No runtime dependencies.** A tool that reads other people's repositories
should have a minimal supply-chain surface. A test asserts `dependencies` and
`devDependencies` are both absent, so adding one fails the build rather than
sliding through review.

**No NestJS or Next.js profiles.** Not a judgement about those tools. This
catalog describes one Golden Path, and a catalog that describes everything
guides nobody.

**No Kratos runtime dependency.** Integration happens through versioned JSON
contracts. Mestre Yoda must stay consumable by anything, not only by one
harness.

**Never execute code from an analyzed repository.** Not a build, not a package
manager, not a dynamic import. This is the constraint that makes the tool safe
to point at a repository you do not trust.

**English everywhere.** Prose, identifiers, CLI output, commit messages, catalog
content, and comments. The project is open source and reads as one language to
someone arriving from outside.

## What a good change looks like

Small, deterministic, and covered by the built-in Node.js test runner.

Determinism is the one people miss. Sorting before iterating is not a style
preference here: reports carry digests, and a digest that changes because a
filesystem returned entries in a different order makes the evidence worthless.
If your change introduces an iteration over anything unordered, sort it.

Match the surrounding code. It uses `Object.freeze` on returned structures,
named helpers over inline cleverness, no comments explaining what a line does,
and the occasional comment explaining why something is deliberately narrow.

## Working on the catalog

Profiles, rules, recipes, and schemas are public contracts. A profile change
must say which of these it is:

**Compatible.** Wording, a new recipe, a clarified policy. The digest still
changes.

**A version bump.** Adding a rule, raising a severity, or anything that can flip
a previously compliant repository to non-compliant.

**Needing an upgrade recipe.** A change consumers cannot absorb by rerunning.
Nothing has needed one yet, and `catalog/upgrades/` is where it would go.

Run `node bin/mestre-yoda.mjs validate` after any catalog edit. Note that
`tests/catalog.test.mjs` asserts exact counts for the shipped catalog, so adding
a profile means updating those assertions. That friction is intentional.

Details in [Authoring a profile](Authoring-a-profile).

## Working on detection

Signals live in `signalMap` in `src/core/project.mjs`. Keep them to a path
pattern or a text pattern. A signal needing a threshold, a parser, or a
heuristic produces results nobody can predict from reading the source, and
predictability is what makes these reports worth storing.

The order matters:

1. Implement detection in `signalMap`.
2. Add the name to `SUPPORTED_SIGNALS` in `src/core/catalog.mjs`, alphabetically.
3. Extend the fixture in `tests/evaluator.test.mjs` so the signal is exercised
   in both states.
4. Only then reference it from a rule, which is a profile version bump.

`validate` rejects a rule naming an unknown signal, so the wrong order fails
immediately.

## Tests

Twelve tests, no framework, `node --test`.

`tests/boundary.test.mjs` reads source files as text and asserts the read-only
literals are still present. If you are refactoring `protocol.mjs` or
`evaluator.mjs` and that test fails, do not adjust the assertion to match your
code. It is telling you the guarantee moved.

`tests/evaluator.test.mjs` has the fixture that satisfies all 21 rules. It is
the right place to add coverage for a new signal, and the fastest way to
understand what a rule actually requires.

`scripts/verify.mjs` parses every JSON file in the repository, asserts no
generated directory is committed, and runs three CLI commands as subprocesses.

## Reporting a detection gap

The most useful contribution right now. If a rule fails on a repository that
genuinely does the thing, that is data for 0.2.

Include the rule id, the signal, what your repository does instead, and the
relevant path or snippet with anything private removed. A pattern that is wrong
for one team is usually wrong for many.

## Pull requests

Run `npm run verify` before opening one. Keep the diff to a single concern. Say
in the description whether the change is compatible, needs a version bump, or
needs an upgrade recipe.

CI runs on pull requests and on pushes to `main`, with `contents: read` and
credentials not persisted. It runs `npm ci` and `npm run verify`, which is the
same thing you just ran.

## Security

Report vulnerabilities privately to the maintainers rather than in a public
issue. Do not include credentials, customer code, private repository contents,
or production data. See
[SECURITY.md](https://github.com/thiagocorreanet/mestre-yoda/blob/main/SECURITY.md).

## License

MIT. Contributions are accepted under the same terms.
