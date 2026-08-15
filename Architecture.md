# Architecture

Roughly 700 lines of JavaScript across six modules, no runtime dependencies, and
one hard rule: nothing from the analyzed repository is ever imported or
executed.

The normative version of this page is
[`docs/architecture.md`](https://github.com/thiagocorreanet/mestre-yoda/blob/main/docs/architecture.md).

## Responsibility

Mestre Yoda is the versioned source of the Golden Path. It answers which
decisions, policies, recipes, and gates should guide a system, and it evaluates
objective signals found in a repository. It does not drive agents, does not hold
the state of a task, and does not modify projects.

Kratos, the harness it is designed to be consumed by, stays in a separate
repository. The dependency points from Kratos to the public contract of Mestre
Yoda, never the other way. Mestre Yoda knows nothing about Kratos internals.

```mermaid
flowchart TD
    U["User or agent"] --> K["Kratos, workflow and safety"]
    K -->|"versioned JSON protocol"| Y["Mestre Yoda, Golden Path"]
    Y --> C["Catalog and rules"]
    K -->|"after future approval"| P["User project"]
```

In 0.1 the CLI is also run directly by people and pipelines, and every command
is read-only in that mode too.

## Modules

| Component | Responsibility |
|---|---|
| `catalog/profiles` | Versioned profiles, policies, recipes, and quality gates |
| `schemas` | Public JSON Schema contracts |
| `src/core/project.mjs` | Safe inventory and deterministic signal detection |
| `src/core/catalog.mjs` | Profile loading, validation, and digests |
| `src/core/evaluator.mjs` | Conformity, recommendation, and read-only planning |
| `src/core/protocol.mjs` | Stable envelope for external consumers |
| `src/cli.mjs` | Human and JSON interfaces over the same core |
| `src/version.mjs` | Provider id, provider version, protocol version |

Dependencies run one way: `cli` imports the core modules, the core modules
import `version`, and nothing in `core` imports `cli`. `protocol.mjs` knows
nothing about profiles or projects, which is why the envelope shape is stable
across everything.

## The pipeline

```mermaid
flowchart LR
    subgraph read["Read"]
        W["walk\nsorted, bounded"] --> CORP["corpus\ntext files only"]
        CORP --> SIG["signalMap\n21 booleans"]
    end
    subgraph load["Load"]
        M["manifest.json"] --> V["validateProfile"]
        V --> REF["assertReferences"]
        REF --> D["digest\ncanonical SHA-256"]
    end
    SIG --> EV["evaluate"]
    D --> EV
    EV --> REP["report"]
    REP --> PL["plan"]
```

### Inspection

`walk` reads directory entries, sorts them by name, and descends. Sorting at
every level is what makes the file list identical across filesystems, which is
the base of every downstream digest.

Symbolic links are recorded and skipped before anything else, because a link can
point outside the requested root. Nine directories are skipped by name, the
walk fails loudly past 5000 files, and the corpus stops at 512 KiB per file and
8 MiB overall. A file containing a null byte is dropped as binary.

`signalMap` then applies path patterns and text patterns. Dependencies are
derived from every `package.json` found, with a parse failure treated as absence
rather than as something to run.

### Catalog loading

`loadProfiles` reads every directory under `catalog/profiles`, in sorted order,
parses each `manifest.json`, and runs `validateProfile`, which collects errors
rather than throwing on the first one so the message names everything wrong at
once.

`assertReferences` then checks each referenced path against
`^(policies|recipes|gates)/[a-z0-9-]+\.json$` **before** opening it. Path
traversal is rejected by pattern, not by resolving and comparing, so there is no
window where a crafted path is opened and then judged.

The digest is a SHA-256 over canonicalized JSON of the manifest plus every
referenced file, with object keys sorted recursively and array order preserved.
Two catalogs with the same digest have the same content regardless of key order
or whitespace.

### Evaluation

`evaluate` maps each rule to its observed signal and compares against
`expected`. Nothing else happens. The score is severity-weighted, and
`compliant` counts blocking failures only. See
[Scoring and compliance](Scoring-and-compliance).

`recommend` runs `evaluate` for every profile and ranks by stack confidence,
then conformity, then id.

`plan` filters to failures, sorts by severity and then id, numbers them, and
hashes the profile digest plus the serialized signals plus the serialized tasks
into a `planId`.

Every returned object is `Object.freeze`d, including nested arrays. A consumer
inside the same process cannot mutate a report and pass it on as if the tool had
produced it.

## Determinism

Five things guarantee byte-identical output on identical input:

- directory entries sorted before descending;
- profiles loaded in sorted directory order;
- rules kept in manifest order;
- plan tasks sorted by severity, then by rule id;
- digests computed over canonicalized JSON with sorted keys.

Nothing reads the clock, generates a random value, or depends on locale. A
changed result means the repository changed or the catalog changed.

## The CLI layer

`src/cli.mjs` is presentation and nothing else. `execute` returns plain data,
and then one of two things happens to it: `human` renders text, or `envelope`
wraps it for JSON. The same call produces both, so the two views cannot drift.

Two details are worth knowing. `publicProfile` strips the internal `directory`
field before output, so a consumer never learns where the catalog lives on disk.
And `--json` is detected from the raw argument list before parsing, so a
malformed command still returns a JSON failure envelope to a parser instead of
prose.

Errors set `process.exitCode` rather than calling `process.exit`, letting
buffered writes flush.

## Testing

Twelve tests on the built-in Node.js runner, no framework.

`tests/boundary.test.mjs` is the interesting one. It reads the source of
`protocol.mjs` and `evaluator.mjs` as text and asserts that `mutations: false`,
`readOnly: true`, and `effects: Object.freeze([])` are literally present. It
also asserts the package declares no dependencies of any kind. A refactor that
removes the read-only guarantee fails the build even if every behavioral test
still passes.

`tests/evaluator.test.mjs` builds a temporary fixture that satisfies all 21
rules, checks it scores 100, and separately checks that an empty directory
produces tasks with no effects. It also runs `plan` twice and asserts deep
equality, which is the determinism test.

`scripts/verify.mjs` walks the repository, parses every JSON file, asserts no
`dist`, `node_modules`, or `.next` directory is committed, and runs three CLI
commands as subprocesses to confirm the binary works end to end.

## The boundary for future integration

Kratos will call `handshake`, select a profile by id, validate its version and
digest, obtain a plan, and store it as evidence. A future protocol version may
declare typed file operations. Even then, Mestre Yoda only plans. Approval,
backup, application, validation, and rollback stay with the harness.

That split is the whole design. A component that recommends and a component that
mutates should not be the same component, because the review step between them
is the only thing standing between an architectural opinion and an unreviewed
change to somebody's repository.
