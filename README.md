# CodeAtlas

You change a function in a Rust project. What else uses it, and which tests should you run? CodeAtlas reads the source code, traces those connections, and shows the files and lines behind each result. It helps you investigate a change before merging it.

```text
$ ./target/release/codeatlas diff /tmp/pr-shop --base main --head feature
PR impact   main..feature  (...)
Files       9 changed: 1 added, 1 removed, 6 modified, 1 renamed
Functions   4 modified, 1 added, 1 removed
Signatures  1 changed
Tests       1 modified
...
Potential impact (resolved calls and trait dispatch, depth <= 8)
  5 downstream symbols in 3 modules and 3 files; 3 tests to run

Changed symbols
...
  ~ method pr_shop::payments::PaymentService::authorize                 src/payments.rs:13-14
      signature before: pub fn authorize(&self, cents: u64) -> Result<String, String>
      signature after:  pub fn authorize(&self, amount: u64, currency: &str) -> Result<String, String>
...
Recommendation  run the selected tests (no known blind spot applies; this is a heuristic, not a guarantee)
```

(Trimmed output from the `pr-impact` fixture, which `scripts/make-pr-fixture.sh /tmp/pr-shop` builds.) Workspace, GraphQL API and server details: [Workspace and server in GUIDE](GUIDE.md#workspace-and-server).

![Impact view on the change-impact fixture](docs/images/impact.png)

## Try it

```bash
cargo build --release
./target/release/codeatlas analyze fixtures/simple-repo
./target/release/codeatlas evaluate fixtures/cross-module
```

For the interactive workspace, follow the [installation guide](GUIDE.md#installation).

## Main result: suggested tests against actual failures

Across ripgrep, serde_json, itertools and bytes (160 probes, 107 of them executed by some test, run in containers without network access), CodeAtlas's selection found 7.6% of the failing tests, or 23.8% when ambiguous calls are included; without ambiguous calls, 80% of the misses are tests that exist only after macro expansion, which it cannot see. On the same probes, two simple baselines found 51.2% of the failing tests (name-mention: every test in a crate that mentions the changed function's name) and 25.5% (file-dependency: every test in the changed file or in files that depend on it). The suggestions help with investigation; they cannot replace the full suite.

How the probes work, the package baseline and the safety check: [Decisions worth explaining in GUIDE](GUIDE.md#decisions-worth-explaining) · [external evaluation](benchmarks/external/README.md)

## Main limits

- Macros, conditional compilation (`#[cfg]`), and indirect calls can hide connections from the analysis.
- A dependency path shows what might be affected; it does not prove that a change breaks anything.
- The server has no authentication and is meant for local use: by default it listens only on your own machine (`127.0.0.1:8080`), which `CODEATLAS_HTTP_ADDR` changes.

Full list: [Known limitations](GUIDE.md#known-limitations) · [Limits, timing and test notes](GUIDE.md#limits-timing-and-test-notes)

[Architecture](docs/architecture.md) · [Symbol resolution](docs/symbol-resolution.md) · [GraphQL API](docs/api.md) · [Full guide](GUIDE.md) · [MIT license](LICENSE)
