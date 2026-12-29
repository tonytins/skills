# Trigger evals

`trigger-evals.json` contains 20 realistic prompts: 10 that should load this skill, and 10 near-miss negatives that should not. It is formatted for the skill-creator's `run_loop.py`:

```bash
cd /path/to/skill-creator
python3 -m scripts.run_loop \
  --eval-set /path/to/swiftcrossui/evals/trigger-evals.json \
  --skill-path /path/to/swiftcrossui \
  --model <model-id> \
  --runs-per-query 3 \
  --max-iterations 5 \
  --results-dir ./trigger-results
```

## What the set covers

Most positives don't say "SwiftCrossUI", because people rarely do. They describe the app, quote an error, or ask about cross-platform Swift UI behavior. They cover:

- setting up a new app with `DefaultBackend` on macOS and Linux
- `@State` changes not refreshing the view
- `ObservableObject` changes not updating and missing `@Published`
- `@AppStorage` trapping before the environment provider exists
- duplicate identifiers in `ForEach`
- choosing or overriding the backend with `SCUI_DEFAULT_BACKEND`
- Android and Windows backend setup
- `@Environment` and `@Entry`
- logging with `swift-log` and `App/logHandler`
- hot reload not working for an app built with Swift Bundler

The negatives are adjacent but out of scope: SwiftUI-only apps, UIKit and AppKit views, Tauri, Electron, Flutter, Compose, GTK in C, React, WinUI in C#, and SwiftUI-focused questions that are really about general Swift concurrency.

## Status

The JSON parses and has 10 positives and 10 negatives. The trigger rate has **not** been measured yet. Run the loop above and record the results here.

When running through a harness other than `claude`, count a trigger only when the event stream shows a skill call naming `swiftcrossui` or a read of its `SKILL.md`. Don't count a final answer that just mentions the skill.
