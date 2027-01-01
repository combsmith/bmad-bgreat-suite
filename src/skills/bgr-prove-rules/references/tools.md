# Mutation testing tools

Read only the part for your language. Checked on 2027-01-01 against each tool's documentation, and by running it where the table says so. Tools change: run the tool's own help before you rely on an option, and pin the version in CI.

**The same trap in all of them:** a tool's pass is not the standard's pass. Read the list of mutants, not the score.

| Tool | Checked | What its own result hides |
|---|---|---|
| StrykerJS | 10.3.0, run | A timeout counts as detected, so a run where every mutant timed out passes at 100. Runtime and compile errors are left out of the score. Numbers, entries of a table and the order of checks are not changed |
| mutmut | 3.10.0, run | `mutmut run` exits 0 when mutants survive. "Killed" includes crashes of pytest. Code outside functions is not changed at all |
| Gremlins | 0.10.2, run | Timeouts and errors are left out of both percentages. Constants, strings, plain assignments, `!x` and returned errors are not changed |
| cargo-mutants | docs only | Little: missed mutants and timeouts each have their own exit code |

**No finding is not a pass.** If the run tested no mutants, check the scope. A wrong path looks the same as a clean result.

**Diff modes miss a weakened test.** A pull request that changes only tests finds no mutants and passes. The standard counts the code that a changed or removed test covers as in scope. Run everything if it is quick enough; if not, add those domain files to the run by name.

## TypeScript and JavaScript: StrykerJS

```bash
npm init stryker@latest                                    # installs, and writes stryker.config.mjs
npx stryker run --mutate "src/domain/**/*.ts","!src/**/*.test.ts"
npx stryker run --mutate src/domain/tab.ts:10-40            # lines of one file
```

- `--mutate` replaces the setting in the config file; it does not add to it.
- The JSON report is off by default. Add `json` to `reporters`; it goes to `reports/mutation/mutation.json`. In CI, read that report:

  ```bash
  # fails if none was killed, or if any mutant is neither killed nor unable to compile
  jq -e '[.files[].mutants[].status] | any(. == "Killed") and all(. == "Killed" or . == "CompileError")' \
    reports/mutation/mutation.json
  ```

  An `Ignored` mutant fails this check on purpose: a `// Stryker disable` comment or a mutator excluded in the settings can hide a survivor. List the ignored mutants and compare them with the reviewed record. List each `CompileError` mutant too. Once a reviewer has accepted an ignored mutant as equivalent (or a timeout as non-ending), exclude exactly those mutants, matched by file, location and mutator, from the check, and fail on any other.

- If the tests run without type checking, as with vitest or Node's own type stripping, leave Stryker's TypeScript checker off. It would report mutants as `CompileError` that do run, and hide survivors among them.
- `thresholds.break` makes a low score exit 1. Its default is `null`, which never fails. It does not catch timeouts.
- `--incremental` reuses old results. It does not notice changes to dependencies, settings or other files. Use `--force` for the scheduled run.
- Comment for an equivalent mutant: `// Stryker disable next-line <Mutator>: <reason>`. It turns off every mutant of that kind on the line, not just one.

## Python: mutmut

```toml
[tool.mutmut]
source_paths = ["src"]
only_mutate = ["src/shop/domain/*"]     # a whole folder, so that a new file is not missed
```

```bash
pip install mutmut
mutmut run                          # everything in scope
mutmut run "shop.domain.tab*"       # only names that match
mutmut results                      # everything that was not killed
mutmut show <mutant>                # the change
```

`mutmut run` cannot fail the check, and its counts hide crashes. Read each mutant's exit code instead: 1 means that a test failed.

```bash
rm -rf mutants && mutmut run
find mutants -name '*.meta' -exec cat {} + |
  jq -es '[.[].exit_code_by_key[]] | length > 0 and all(. == 1)'
```

A recorded mutant, equivalent or non-ending, fails this check. Rewrite the code so that it goes away, or compare the names that are not 1 with the record.

- The documentation describes `mutmut run --exit-code`. Version 3.10.0 does not have it.
- It changes code inside functions only. Break limits, other constants and default values of fields by hand, one at a time, and check that a test fails.
- It has no option for a git diff. Turn the changed files into name patterns.
- It writes to `mutants/`. Ignore that folder in git, and delete it for a clean run.
- `# pragma: no mutate` turns off the whole line and takes no reason. Prefer a record.

## Go: Gremlins

```bash
go install github.com/go-gremlins/gremlins/cmd/gremlins@v0.10.2
gremlins unleash ./internal/tab/domain --output mutants.json \
  --threshold-efficacy 100 --threshold-mutant-coverage 100 \
  --fail-on timed-out,errored,flaky
```

- Exit codes: 10 for survivors, 11 for code that no test reaches, 12 for a status in `--fail-on`, 19 when every mutant timed out or errored, 20 when `--diff` changed Go files outside the run, and 0 when there was nothing to test.
- `--diff origin/main` limits the run to changed code. It needs the base branch's history. In CI, check out with `fetch-depth: 0`.
- An `apply` function that only copies fields gets no mutants. Break it by hand.
- Comment for an equivalent mutant, at the end of its line: `//nomutant:conditionals-boundary <reason>`. It is then reported as SKIPPED.
- `--confirm-kills 1` runs each kill again and reports a flaky one.
- By default only the tests in the mutant's own package run. Use `--cross-package` if the tests live elsewhere.
- `--invert-loopctrl` and `--invert-bitwise` are off by default. Turn them on if the domain code has loops or bit operations.

## Rust: cargo-mutants

```bash
cargo install --locked cargo-mutants
cargo mutants -f 'src/domain/*.rs'
git diff origin/main...HEAD > pr.diff && cargo mutants --in-diff pr.diff
```

- Exit codes: 0 all caught, 2 some missed, 3 some timed out, 4 the tests already fail without a mutant.
- Results are in `mutants.out/`: `missed.txt`, `timeout.txt`, `caught.txt`, `unviable.txt`. An unviable mutant does not compile, so it cannot run.
- `--in-diff` looks only at changed code. A change to tests alone runs nothing, so a weakened test is found only by the scheduled run.
- `#[mutants::skip]` skips a whole function. Do not use it for one equivalent mutant.
