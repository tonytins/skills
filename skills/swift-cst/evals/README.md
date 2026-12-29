# Trigger evals

`trigger-evals.json` contains 20 realistic prompts: 10 that should load this skill, and 10 near-miss negatives that should not. It is formatted for the skill-creator's `run_loop.py`:

```bash
cd /path/to/skill-creator
python3 -m scripts.run_loop \
  --eval-set /path/to/swift-cst/evals/trigger-evals.json \
  --skill-path /path/to/swift-cst \
  --model <model-id> \
  --runs-per-query 3 \
  --max-iterations 5 \
  --results-dir ./trigger-results
```

## What the set covers

Most positives don't name SwiftCST, because people rarely do. They describe the data, quote a function or error, or ask about lookup behavior. They cover:

- reading `.cst` files from a The Sims Online install
- looking up a key and getting `*** MISSING ***` or `nil`
- `%s` and `%d` placeholders not being substituted
- unclosed values and `unclosedValue`/`repeatedKey` reports
- multiline values with caret markers
- numbered keys and zero-based positions
- `CSTDirectory` and `CSTLayers` lookup order
- UTF-8/Windows-1252 decoding of old game files
- `UIText` catalogs and reference expansion
- replacing deprecated async lookups with the synchronous API

The negatives are adjacent but out of scope: DBPF and package files, other Sims formats, generic CSV and JSON parsing, Cocoa localization, ICU message formatting, YAML frontmatter, and unrelated Swift package setup.

## Status

The JSON parses and has 10 positives and 10 negatives. The trigger rate has **not** been measured yet. Run the loop above and record the results here.

When running through a harness other than `claude`, count a trigger only when the event stream shows a skill call naming `swift-cst` or a read of its `SKILL.md`. Don't count a final answer that just mentions the skill.
