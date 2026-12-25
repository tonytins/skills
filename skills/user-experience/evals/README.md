# Trigger evals

`trigger-evals.json` contains 22 prompts: 12 that should load this skill, and 10 near misses
that shouldn't. It's formatted for the skill-creator's `run_loop.py`:

```bash
cd /path/to/skill-creator
python3 -m scripts.run_loop \
  --eval-set /path/to/user-experience/evals/trigger-evals.json \
  --skill-path /path/to/user-experience \
  --model <model-id> \
  --runs-per-query 3 \
  --max-iterations 5 \
  --results-dir ./trigger-results
```

The positives mix reviews, complaints, and plain requests to build something, across apps,
command-line tools, and games, since most user-facing work never mentions UX. The negatives cover visual styling, internal code,
performance, and game work that isn't about friction, such as making a boss harder.

## Status

The trigger rate hasn't been measured yet.
