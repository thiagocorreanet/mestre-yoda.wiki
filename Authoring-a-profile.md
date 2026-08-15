# Authoring a profile

A profile is data. Adding one means creating a directory, writing JSON, and
running `validate`. No code changes, as long as every rule uses a signal that
already exists.

## Directory layout

```text
catalog/profiles/<your-profile-id>/
  manifest.json
  policies/
    architecture.json
    security.json
  recipes/
    create-system.json
  gates/
    default.json
```

The loader reads every directory under `catalog/profiles/`, so a new directory
is discovered without registering it anywhere.

Reference paths must match `^(policies|recipes|gates)/[a-z0-9-]+\.json$`
exactly. Anything else, including a path with `..` in it, is rejected as an
unsafe reference before the file is opened.

## The manifest

```json
{
  "$schema": "../../../schemas/golden-path-manifest.v1.schema.json",
  "contractVersion": "1.0.0",
  "id": "dotnet-api-only",
  "name": ".NET API only",
  "version": "1.0.0",
  "description": "Golden Path for backend-only ASP.NET Core services with no web client.",
  "stack": {
    "backend": "ASP.NET Core .NET 10",
    "database": "PostgreSQL",
    "architecture": "Modular monolith"
  },
  "optionalCapabilities": ["PostGIS", "SignalR"],
  "principles": [
    "Contracts before implementation",
    "Security by default and least privilege"
  ],
  "policies": ["policies/architecture.json", "policies/security.json"],
  "recipes": ["recipes/create-system.json"],
  "gates": ["gates/default.json"],
  "rules": []
}
```

`id` must match `^[a-z0-9]+(?:[.-][a-z0-9]+)*$`. `version` must be three dotted
integers. `policies`, `recipes`, `gates`, and `rules` must each be non-empty:
a profile with no rules would score 100% against everything, so the validator
refuses it.

The `$schema` line is for your editor. The loader does not fetch it, and
validation at runtime is done by `validateProfile` in
[`src/core/catalog.mjs`](https://github.com/thiagocorreanet/mestre-yoda/blob/main/src/core/catalog.mjs).

## Writing rules

```json
{
  "id": "security.default-deny",
  "severity": "blocking",
  "description": "Authorization uses default deny.",
  "signal": "defaultDeny",
  "expected": true,
  "remediation": "Set an authenticated FallbackPolicy and grant anonymous access only where it is declared."
}
```

Every field is required. `signal` must be one of the 21 in
`SUPPORTED_SIGNALS`, listed in the [signal reference](Signal-reference).
`severity` must be `blocking`, `required`, or `recommended`. `expected` must be
a real boolean, not `"true"`. Rule ids must be unique inside the profile.

Four habits worth keeping:

**Write the remediation as an instruction.** It becomes the task text in the
plan, so somebody will read it while deciding what to do next. "Version public
routes under /api/v1" beats "API is not versioned".

**Name rules `<area>.<thing>`.** Plan tasks tie-break alphabetically by id, so
consistent prefixes group related work together in the output.

**Reserve `blocking` for stack mismatches and dangerous defaults.** Everything
blocking makes the repository non-compliant on its own. A profile where nine
rules block is a profile whose status field carries no information.

**Do not restate the signal in the description.** The description is what the
rule means to a person; the signal is how it happens to be detected today. Those
should be free to diverge when detection improves.

## Inverted signals

Two signals are already inverted: `forbiddenNestAbsent` and
`forbiddenNextAbsent` are true when the forbidden thing is absent. Rules using
them still say `expected: true`.

`expected: false` is supported but rarely the clearest choice. A rule reading
"expect `reactWeb` to be false" says something different from "expect no
frontend", and the first is easy to misread in a report.

## Validating

```bash
node bin/mestre-yoda.mjs validate
```

```text
Catalog is valid: 2 profile(s).
```

`validate` checks that every manifest parses and passes field validation, every
referenced file exists and matches the safe pattern, rule ids are unique, every
signal is supported, and every severity is legal. It fails on the first invalid
profile with a message naming the directory.

Then run the full suite:

```bash
npm run verify
```

Note that `tests/catalog.test.mjs` asserts the catalog has exactly one profile
and that the initial profile has 6 policies, 4 recipes, and 1 gate. Adding a
second profile to the shipped catalog means updating those assertions. That
friction is deliberate: the shipped catalog is a public contract, and growing it
should be a decision rather than a side effect.

## Versioning

The catalog is consumed by machines that pin what they approved, so changes
follow rules:

**Changing any content** changes the digest, always. There is no such thing as
an invisible catalog edit.

**Adding a rule, or raising a severity,** is breaking for consumers, because
repositories that were compliant may stop being compliant. Bump the profile
minor at least, and say so in the release notes.

**Removing a rule, or lowering a severity,** is compatible for compliance but
still moves every score. Bump the minor.

**Fixing a typo in a remediation** is a patch. The digest still changes, and a
pipeline pinning the digest will still stop. That is working as intended.

**Changing the meaning of `id`** is not a version bump, it is a new profile.
Give it a new id and leave the old one in place until consumers migrate.

`contractVersion` is not yours to bump. It describes the manifest shape and
moves with the schema, not with your content.

## Testing a profile against a real repository

The fastest loop is a scratch fixture:

```bash
mkdir -p /tmp/fixture/src/Modules/Orders/{Domain,Application,Infrastructure}
touch /tmp/fixture/App.sln
node bin/mestre-yoda.mjs inspect --root /tmp/fixture
node bin/mestre-yoda.mjs check your-profile-id --root /tmp/fixture
```

Check the signals first. If a rule fails, confirm the signal is actually false
before assuming the rule is wrong. Most surprises are detection, not logic.

For anything you intend to ship, add a fixture to
`tests/evaluator.test.mjs` that exercises the profile both ways: a conforming
tree that scores 100, and an empty directory that produces tasks without
effects. The existing tests are a working template.

## When you need a signal that does not exist

A new signal is a code change:

1. Implement detection in `signalMap` in `src/core/project.mjs`.
2. Add the name to `SUPPORTED_SIGNALS` in `src/core/catalog.mjs`, alphabetically.
3. Extend the fixture so the signal is exercised in both states.
4. Then reference it from a rule.

Keep detection to a path pattern or a text pattern. A signal that needs a
threshold, a parser, or a heuristic is a signal whose result nobody can predict
from reading the source, and predictability is the property that makes these
reports worth storing.

`validate` rejects a rule naming an unknown signal, so doing this in the wrong
order fails immediately instead of silently evaluating nothing.

## Keeping a private catalog

Profiles ship inside the package, and there is no external catalog path in 0.1.
Teams with an internal standard have two options: fork the repository and
maintain the catalog directory, or vendor the catalog and run from a clone.

Either way, pin the digest in your pipeline. That is what tells you the standard
moved. See [CI integration](CI-integration).
