# Caigenix actions

GitHub Actions shared by Caigenix's projects. Each folder is one action. Pin them to a full commit
SHA, in place of `<sha>` below.

## setup-cmake

Puts CMake 4.4.6 and Ninja 1.13.2 on the PATH, from their makers' releases on GitHub, each checked
against its SHA-256. It downloads nothing when the runner already has these versions. For Linux
(x64, ARM64), Mac and Windows (x64) runners.

```yaml
- uses: caigenix/actions/setup-cmake@<sha>
```

The versions are fixed by the commit you pin. To move to newer ones, change them and their SHA-256s
in [`setup-cmake/setup.sh`](setup-cmake/setup.sh).

## benchmark

Compares [Google Benchmark](https://github.com/google/benchmark)'s JSON results with the latest
published ones, or publishes them as charts on GitHub Pages. It never fails a build for a slow
benchmark. It needs the repository checked out and `python3`.

On a pull request, a table in the job summary and a warning for each slower benchmark:

```yaml
- uses: caigenix/actions/benchmark@<sha>
  with:
    mode: compare
    name: My suite
    results: bench.json
```

On a push to the main branch, in a job with `permissions: contents: write`, the results join the
charts, and a slower benchmark gets a comment on the commit:

```yaml
- uses: caigenix/actions/benchmark@<sha>
  with:
    mode: publish
    name: My suite
    results: bench.json
```

The charts are in `benchmarks/` on the `gh-pages` branch. Turn Pages on once, under Settings ›
Pages › Deploy from a branch. The `threshold`, `branch` and `directory` inputs are described in
[`benchmark/action.yml`](benchmark/action.yml). The history (`data.js`) has the format of
`benchmark-action/github-action-benchmark`, so an existing one carries on.

Example: [Spanly's benchmarks](https://caigenix.github.io/spanly/benchmarks/).

## License

[MIT](LICENSE)
