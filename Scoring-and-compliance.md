# Scoring and compliance

Two numbers come out of `check`, and they answer different questions. Mixing
them up is the most common way to misread a report.

## Status is not the score

`compliant` is true when there are **zero blocking failures**. The score plays
no part in it.

A repository at 95% with one blocking failure is not compliant. A repository at
60% with no blocking failures is compliant. That is deliberate. The score
measures distance from the standard, which is a planning number. The status
measures whether something dangerous is missing, which is a gating number.

```js
compliant = rules.filter(r => !r.passed && r.severity === "blocking").length === 0
```

## How the score is computed

Each rule carries a weight by severity:

| Severity | Weight |
|---|---|
| `blocking` | 5 |
| `required` | 3 |
| `recommended` | 1 |

The score is the fraction of available weight that was earned, rounded to the
nearest integer:

```js
possible = sum(weight(r.severity) for r in rules)
earned   = sum(weight(r.severity) for r in rules if r.passed)
score    = round(earned / possible * 100)
```

A profile with no rules scores 100, which never happens in practice because
`validate` rejects a profile whose `rules` array is empty.

## Worked example

`dotnet-modular-react-postgresql@1.0.0` has 6 blocking, 14 required, and 1
recommended rule:

```text
possible = 6 × 5 + 14 × 3 + 1 × 1 = 30 + 42 + 1 = 73
```

Take a repository that fails five rules: `api.version-v1` (blocking),
`security.default-deny` (blocking), `database.migrations` (required),
`quality.integration-tests` (required), and `quality.architecture-tests`
(recommended).

```text
lost   = 5 + 5 + 3 + 3 + 1 = 17
earned = 73 − 17 = 56
score  = round(56 / 73 × 100) = round(76.7) = 77
```

Which is exactly what the CLI reports:

```text
Profile: dotnet-modular-react-postgresql@1.0.0
Status: not compliant
Score: 77%
Rules: 16 passed, 5 pending, 2 blocking
```

Note how much a single blocking rule is worth: fixing `api.version-v1` alone
moves the score from 77% to 84%, and fixing the recommended rule moves it by one
point. The weights are what make the score track risk rather than counting
checkboxes.

## What the summary block means

```json
"summary": { "passed": 16, "failed": 5, "blocking": 2, "total": 21 }
```

| Field | Meaning |
|---|---|
| `passed` | Rules whose observed signal matched the expectation |
| `failed` | Rules that did not match. The CLI calls these "pending" |
| `blocking` | The subset of `failed` with blocking severity |
| `total` | Every rule in the profile |

`blocking` counts failures, not blocking rules. A fully compliant repository
reports `blocking: 0` even though the profile has six blocking rules.

## Stack confidence is a third number

`recommend` reports something else again:

```text
Profile: dotnet-modular-react-postgresql@1.0.0
Stack confidence: 100%
Conformity: 77%
```

Confidence is computed from three signals only, each worth a third:

```js
stackSignals = [signals.modularDotnet, signals.reactWeb, signals.postgresEfCore]
confidence   = round(stackSignals.filter(Boolean).length / 3 * 100)
```

So confidence is always 0, 33, 67, or 100. It answers "is this the right
standard for this repository", while conformity, which is just the score,
answers "how well does it already comply".

A typical existing project scores high confidence and mediocre conformity. The
reverse, low confidence and high conformity, means the profile is checking
things that happen to be present in a repository built on a different stack, and
the recommendation should not be trusted.

Candidates are ranked by confidence, then conformity, then alphabetically by
id, so the order never shifts between runs on unchanged input.

## Reproducibility

The same repository against the same catalog produces the same bytes. Every
piece of ordering in the pipeline is explicit:

- directory entries are sorted by name before the walk descends;
- profiles are loaded in sorted directory order;
- rules keep their order from the manifest;
- plan tasks sort by severity, then by rule id;
- digests canonicalize JSON by sorting object keys before hashing.

That is why a report is safe to store as evidence and safe to diff. A changed
score between two runs means the repository changed or the catalog changed,
never that the tool felt differently about the same input.

## Pinning the catalog

The report carries the profile digest:

```json
"profile": {
  "id": "dotnet-modular-react-postgresql",
  "version": "1.0.0",
  "digest": "sha256:89963b03fac95b7af4972176a46b92143948ddf280b3bc627d53539af797b56f"
}
```

Any edit to the manifest or to a referenced policy, recipe, or gate file changes
that digest. A pipeline that pins the digest will notice a catalog change even
when the profile version was not bumped, which is the failure mode version
numbers alone do not catch. See [CI integration](CI-integration).

## What the score does not measure

It counts rules, and rules check signals, and signals are path and text
patterns. A repository can score 100% and still be badly built, and a
well-built repository can score poorly because it names its test directories
differently.

Read the score as a conversation starter about a specific list of gaps, not as
a quality metric. The per-rule output is where the actual information is, which
is why `check --json` returns every rule with its observed value rather than
only the number.
