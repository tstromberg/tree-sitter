# Fork patches

The fork's nine unique commits, grouped by purpose as seven ordered, ports-style
unified patches. Paths are relative to the upstream source root (`patch -p0`).
Apply the complete series in the order in `series`; later patches can depend on
earlier patches touching the same files.

- Upstream: https://github.com/tree-sitter/tree-sitter
- Upstream HEAD (checked 2026-10-29): `ad067fddf76a32c3071f8f3a31e8719d348e2737`
- Fork snapshot: `b6a85b1062dac229f8008613d5017edeadbcfa97`
- Last shared upstream revision: `5b951eff4f8b1431e933ed0fe45e48fcd4036a38`

These patches carry only the fork's changes onto the recorded upstream HEAD.
Upstream changes made since the fork diverged are retained. The fork checkout
itself has not been rebased. During replay, the two query cursor reset conflicts
were resolved using upstream's `work_count` in place of `operation_count`.
The earlier merge commits were checked: their only fork change is the endian
portability fix included in patch 01.

| Patch | Purpose | Original fork commits |
| --- | --- | --- |
| [patch-01-portable-endian](patch-01-portable-endian) | Replace the Solaris byteorder header dependency with portable endian conversions. | `d6be92b1` |
| [patch-02-query-state-limits](patch-02-query-state-limits) | Cap in-progress states per pattern group and report which patterns exceeded their limits. | `fd2b2736`, `a88e37f7` |
| [patch-03-parser-stack-usage](patch-03-parser-stack-usage) | Bound stack traversal and parser work on large, ambiguous inputs; adjust the timeout regression check. | `8dbeeecc` |
| [patch-04-ambiguous-parse](patch-04-ambiguous-parse) | Preserve the needed parse version during ambiguous reductions, with a regression test. | `3c432e1a` |
| [patch-05-capture-predicates](patch-05-capture-predicates) | Add C and Rust capture predicates to reject matches during query execution, with regression tests. | `6e41dd90` |
| [patch-06-query-analysis-cache](patch-06-query-analysis-cache) | Reuse grammar analysis during query compilation. | `68fddc3e` |
| [patch-07-query-matching-performance](patch-07-query-matching-performance) | Add match-aware predicates, per-cursor pattern disabling and limit stopping, and optimize query state pruning, with regression tests. | `6e408e99`, `b6a85b10` |
| [patch-08-disable-wildcard-root-patterns](patch-08-disable-wildcard-root-patterns) | Keep the wildcard-root count in step with the pattern map when a pattern is disabled, with a regression test. | none yet |
| [patch-09-max-start-depth-per-pattern](patch-09-max-start-depth-per-pattern) | Judge each pattern's start depth by its own first step when patterns share a symbol, so a child-started wildcard pattern no longer hides rooted patterns from depth-limited cursors, with a regression test. | none yet |

## Applying

In a clean upstream checkout at the revision recorded above:

```sh
patch_dir=/absolute/path/to/this/fork/patches
while IFS= read -r name; do
    patch -p0 < "$patch_dir/$name" || exit 1
done < "$patch_dir/series"
```

Each patch includes its original source commit IDs. The numbered filenames
also sort in application order. These files are source patches, not `git am`
mailboxes.

## Validation

All seven patches applied with `patch --batch --fuzz=0 -p0` to a fresh checkout
of the recorded upstream HEAD. The resulting Git tree exactly matched the
replayed fork changes: `53178d2fcb73d0da6e3305cf630c5e119106f773`.
C syntax checking (with the project platform feature macros), Rust
`cargo check --locked` for the library, and whitespace checks passed.
The full runtime test suite was not run.

Patch 08 (added 2026-11-07) applied with `patch --batch --fuzz=0 -p0` after
patches 01-07 on the recorded upstream HEAD. Its regression assertions abort
with the `ts_query__pattern_map_search` assertion on that tree without the
patch and pass with it. The CLI test crate itself does not build at the fork
snapshot (`tree-sitter-highlight` transmutes `QueryCaptures` into a mirror of
the wrong size), so the assertions were run from a standalone harness.

Patch 09 (added 2026-11-07) applied with `patch --batch --fuzz=0 -p0` after
patches 01-08 on the recorded upstream HEAD. Its assertions, run from a
standalone harness for the same reason, fail without the patch (no match at
`max_start_depth` 0, 1 or 5) and pass with it. Found by cleave's
`ast-anchor-soundness` validator, which compares depth-limited anchored runs
with whole-tree walks.
