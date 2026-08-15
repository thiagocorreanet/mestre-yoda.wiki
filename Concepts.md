# Concepts

Seven words carry most of the meaning in this project. Getting them straight
makes the rest of the wiki short.

```mermaid
flowchart TD
    P["Profile\nthe standard, versioned"] --> POL["Policies\nwhy"]
    P --> REC["Recipes\nhow"]
    P --> G["Gates\nwhen to stop"]
    P --> R["Rules\nwhat is checked"]
    R -->|reads| S["Signals\nwhat was observed"]
    S -->|from| PR["Your repository"]
    R --> REP["Report\nscore + status"]
    REP --> PL["Plan\nordered tasks"]
```

## Golden Path

The supported way to build something in a given organization. Not the only legal
way, and not a cage. It is the path where the tooling, the examples, the
libraries, and the on-call runbooks already exist, so choosing it is cheaper
than choosing anything else.

Mestre Yoda's contribution is making that path machine readable, so it can be
checked instead of merely published.

## Profile

One Golden Path, expressed as data. A profile has an `id`, a `version`, a
`description`, a stack, principles, and references to its policies, recipes,
gates, and rules. It also carries a `digest`, computed by the tool rather than
written by hand.

`dotnet-modular-react-postgresql@1.0.0` is the only profile in 0.1. See its
[reference page](Profile-dotnet-modular-react-postgresql).

## Policy

A decision and its rationale, written for a human. Policies are the "why" of the
profile. They are not evaluated by the tool, which is intentional: a policy such
as "start as a modular monolith and extract services only when metrics justify
it" cannot be checked by grepping a repository, and pretending otherwise would
produce confident nonsense.

The profile ships six policies: architecture, api, security, database, frontend,
and testing.

## Recipe

An ordered procedure for a recurring task, with its inputs, its steps, the
approvals a human has to give, and the conditions that mean it is done. Recipes
are the "how".

The four recipes are `create-system`, `add-api-module`, `add-react-feature`, and
`add-database-migration`. In 0.1 they are documentation. From 0.3 they are what
templates will be generated from.

## Gate

The checks that must pass before something moves. The gate set is split by
moment: `pullRequest`, `deployment`, and `releaseEvidence`. Gates describe what
your pipeline should enforce. Mestre Yoda does not run your pipeline.

## Rule

The part that is actually evaluated. A rule binds a human-readable expectation
to exactly one signal, an expected boolean, a severity, and a remediation
sentence.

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

A rule passes when the observed signal equals the expectation. That is the whole
logic, and keeping it that simple is what makes the result reproducible. All 21
rules are listed in the [rule reference](Rule-reference).

### Severity

| Severity | Weight | Effect on status |
|---|---|---|
| `blocking` | 5 | One failure makes the repository not compliant |
| `required` | 3 | Lowers the score, does not block |
| `recommended` | 1 | Lowers the score slightly, does not block |

## Signal

An objective, boolean observation about a repository. A signal is either found
or not found, and the detector that decides is a path pattern or a text pattern,
never a heuristic with a threshold.

`defaultDeny` is true when some `.cs` file mentions `FallbackPolicy`. That is
narrow and it is meant to be. A signal you can read the source of is a signal you
can argue with. The full list, with every pattern, is in the
[signal reference](Signal-reference).

Signals are shared across profiles. A future profile can reuse `unitTests`
without redefining detection, and adding a signal is a code change with a test,
not a catalog edit.

## Report

The result of evaluating a profile against an inspection. It contains the
per-rule outcome, a severity-weighted `score`, a `compliant` boolean driven only
by blocking failures, and a summary. See
[Scoring and compliance](Scoring-and-compliance).

## Plan

The failed rules, sorted by severity and then by rule id, turned into numbered
tasks. Every plan carries `readOnly: true`, an empty `effects` array, and a
`planId` that is a SHA-256 over the profile digest, the signals, and the tasks.

A plan is advice for a reviewer. Nothing in 0.1 can execute one, and the
protocol says consumers must not try to derive operations from the task text.

## Digest

A SHA-256 over canonicalized JSON: object keys sorted, arrays left in order.
Profiles get one, plans get one.

The point is pinning. A consumer approves `sha256:89963b03...` once, and any
later change to any policy, recipe, gate, or rule in that profile produces a
different digest and fails the comparison. Trust is granted to a specific
content, not to a name.

## Provider

Mestre Yoda calls itself a provider because it is designed to be consumed by
something else, not only by a person at a terminal. `handshake` announces the
protocol version, the mode, and the capability list, so an orchestrator can
discover what it is allowed to ask for. See the
[provider protocol](Provider-protocol).
