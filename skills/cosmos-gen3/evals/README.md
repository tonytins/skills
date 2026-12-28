# Trigger evals

`trigger-evals.json` contains 20 realistic prompts: 10 that should load this skill, and 10 near-miss negatives that should not. It is formatted for the skill-creator's `run_loop.py`:

```bash
cd /path/to/skill-creator
python3 -m scripts.run_loop \
  --eval-set /path/to/cosmos-gen3/evals/trigger-evals.json \
  --skill-path /path/to/cosmos-gen3 \
  --model <model-id> \
  --runs-per-query 3 \
  --max-iterations 5 \
  --results-dir ./trigger-results
```

## What the set covers

Most positives don't say "Cosmos gen3" by name, because people rarely do. They describe kernel work, quote an error, or ask about a Cosmos API. They cover:

- a kernel that stops with no screen output and a serial log ending at `[KMAIN]`
- reviewing a boot diff that mixes a `BeforeRun()` filesystem call, a locking timer callback, and a feature switch
- a `COSMOS0002` build error on a raw packet API
- `TimerManager` vs `AlarmManager` and a callback that hangs
- an API renamed from Cosmos 3.0.87 to 3.0.94
- guarding networking when no network card is present
- writing a panic handler and understanding `Power.Halt()`
- a plug that compiles but doesn't patch anything
- NativeAOT/ILC failures from reflection or LINQ
- checking whether a newer Cosmos CLI or package is available without changing the project

The negatives are adjacent but out of scope: .NET target framework and language questions, a C Linux kernel module, Cosmos DB, plain QEMU, Godot C#, UEFI Secure Boot, Swift packaging, a .NET `.gitignore`, and a Swift `Sendable` question. None of the positives involve ordinary .NET API guidance or Swift skills, which have their own skills.

## Status

The JSON parses and has 10 positives and 10 negatives. The trigger rate has **not** been measured yet. Run the loop above and record the results here.

When running through a harness other than `claude`, count a trigger only when the event stream shows a skill call naming `cosmos-gen3` or a read of its `SKILL.md`. Don't count a final answer that just mentions the skill.
