# CI integration

Mestre Yoda never fails your build on its own. `check` exits `0` whether or not
the repository is compliant, because whether a finding should stop a pipeline is
your policy, not the tool's.

That means every recipe on this page is a small piece of glue that reads the
JSON and decides.

## The gating decision

Pick one before writing any YAML.

**Report only.** Publish the score, block nothing. The right starting point for
an existing codebase, where turning everything on at once produces a red
pipeline nobody can fix this sprint.

**Block on blocking failures.** Fail when `compliant` is `false`. This is the
intended production posture, and the six blocking rules were chosen to be
defensible at exactly this level.

**Block on a score floor.** Fail below a threshold, and raise the threshold over
time. Useful as a ratchet, but remember the score is severity-weighted, so a
floor of 80% still permits a blocking failure if enough other rules pass.

**Block on regression.** Fail when the score drops below the previous run.
Stricter than a fixed floor in practice, and it needs somewhere to store the
previous value.

## GitHub Actions

Report only:

```yaml
name: Golden Path

on:
  pull_request:

permissions:
  contents: read

jobs:
  golden-path:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false

      - uses: actions/setup-node@v4
        with:
          node-version: "24"

      - name: Install Mestre Yoda
        run: npm install --global github:thiagocorreanet/mestre-yoda#v0.1.0

      - name: Check the Golden Path
        run: mestre-yoda check dotnet-modular-react-postgresql --root .
```

Pin the tag. Installing from `main` means a catalog change can move your score
without a commit in your own repository.

### Gate on blocking failures

```yaml
      - name: Check the Golden Path
        run: |
          mestre-yoda check dotnet-modular-react-postgresql --root . --json > report.json
          node -e '
            const r = require("./report.json").result;
            console.log(`Score ${r.score}%, ${r.summary.blocking} blocking failure(s)`);
            for (const rule of r.rules.filter(x => !x.passed)) {
              console.log(`- [${rule.severity}] ${rule.id}: ${rule.remediation}`);
            }
            if (!r.compliant) process.exit(1);
          '
```

`node -e` avoids adding `jq` as a dependency, and Node is already on the runner.

### Write the findings into the job summary

```yaml
      - name: Publish the report
        if: always()
        run: |
          node -e '
            const r = require("./report.json").result;
            const failed = r.rules.filter(x => !x.passed);
            const lines = [
              `## Golden Path: ${r.profile.id}@${r.profile.version}`,
              "",
              `**Score** ${r.score}% · **Status** ${r.compliant ? "compliant" : "not compliant"}`,
              "",
              "| Severity | Rule | Remediation |",
              "|---|---|---|",
              ...failed.map(x => `| ${x.severity} | \`${x.id}\` | ${x.remediation} |`),
            ];
            require("fs").appendFileSync(process.env.GITHUB_STEP_SUMMARY, lines.join("\n"));
          '
```

### Pin the profile digest

A tag pins the tool. It does not pin what the catalog said, if you ever vendor
your own catalog or track a branch. Pin the digest when the result matters:

```yaml
      - name: Verify the approved profile
        run: |
          mestre-yoda describe dotnet-modular-react-postgresql --json > profile.json
          node -e '
            const expected = "sha256:89963b03fac95b7af4972176a46b92143948ddf280b3bc627d53539af797b56f";
            const actual = require("./profile.json").result.digest;
            if (actual !== expected) {
              console.error(`Profile digest changed.\n  expected ${expected}\n  actual   ${actual}`);
              process.exit(1);
            }
          '
```

When this step fails, somebody changed the standard. That is sometimes correct
and always worth a human reading the diff before the build goes green again.

## GitLab CI

```yaml
golden-path:
  image: node:24
  script:
    - npm install --global github:thiagocorreanet/mestre-yoda#v0.1.0
    - mestre-yoda check dotnet-modular-react-postgresql --root . --json > report.json
    - |
      node -e '
        const r = require("./report.json").result;
        console.log(`Score ${r.score}%`);
        if (!r.compliant) process.exit(1);
      '
  artifacts:
    when: always
    paths:
      - report.json
```

## Storing the report as evidence

The plan id is a SHA-256 over the profile digest, the observed signals, and the
tasks. Keeping the plan alongside a release means you can later answer which
standard, against which observed state, produced which advice.

```yaml
      - name: Archive the plan
        run: mestre-yoda plan dotnet-modular-react-postgresql --root . --json > plan.json

      - uses: actions/upload-artifact@v4
        with:
          name: golden-path-plan
          path: plan.json
```

`inspect.result.root` is an absolute path from the runner. Strip it if the
artifact leaves your infrastructure.

## A score ratchet

Fail when the score drops. Store the previous value in a file the pipeline
caches, or read it from the default branch:

```bash
#!/usr/bin/env bash
set -euo pipefail

FLOOR_FILE=.golden-path-floor
mestre-yoda check dotnet-modular-react-postgresql --root . --json > report.json
SCORE=$(node -p 'require("./report.json").result.score')
FLOOR=$(cat "$FLOOR_FILE" 2>/dev/null || echo 0)

echo "Score ${SCORE}%, floor ${FLOOR}%"

if [ "$SCORE" -lt "$FLOOR" ]; then
  echo "The Golden Path score regressed."
  exit 1
fi

if [ "$SCORE" -gt "$FLOOR" ]; then
  echo "$SCORE" > "$FLOOR_FILE"
  echo "Floor raised to ${SCORE}%."
fi
```

Commit `.golden-path-floor` so the ratchet only ever moves up.

## Running it against many repositories

The catalog is local and there is no network call, so a fleet scan is a loop:

```bash
#!/usr/bin/env bash
set -euo pipefail

printf 'repository,profile,confidence,conformity\n'

for repo in ~/code/*/; do
  result=$(mestre-yoda recommend --root "$repo" --json 2>/dev/null) || continue
  node -e '
    const r = JSON.parse(process.argv[1]).result;
    if (!r.recommended) process.exit(0);
    const name = process.argv[2].replace(/\/$/, "").split("/").pop();
    console.log([name, r.recommended.id, r.recommended.confidence, r.recommended.conformity].join(","));
  ' "$result" "$repo"
done
```

Sorting that output by confidence tells you which repositories the profile
actually applies to, which is usually more interesting than the scores
themselves on the first pass.

## Pre-commit hook

Cheap enough to run locally, since nothing is compiled and nothing is fetched:

```bash
#!/usr/bin/env bash
# .git/hooks/pre-push
set -euo pipefail

if ! command -v mestre-yoda >/dev/null; then
  exit 0
fi

mestre-yoda check dotnet-modular-react-postgresql --root . --json > /tmp/gp.json
node -e '
  const r = require("/tmp/gp.json").result;
  if (r.compliant) process.exit(0);
  console.error("Golden Path: blocking failures");
  for (const x of r.rules.filter(x => !x.passed && x.severity === "blocking")) {
    console.error(`  ${x.id}: ${x.remediation}`);
  }
  process.exit(1);
'
```

## Handling failures correctly

The failure envelope goes to `stderr`, not `stdout`. A pipeline that only
captures `stdout` will see an empty file and a JSON parse error rather than the
real message:

```bash
mestre-yoda check some-profile --root . --json > report.json 2> error.json || {
  node -e 'console.error(require("./error.json").error.summary)'
  exit 2
}
```

Exit code `2` means the request was invalid: an unknown profile, a bad option,
an unreadable root. It never means the repository failed the check.
