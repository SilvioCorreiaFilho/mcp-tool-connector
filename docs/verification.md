# Verification

Run the test suite and the offline demo locally:

```bash
python -m pip install pytest
PYTHONPATH=src python -m pytest -q
PYTHONPATH=src python examples/demo_95_tools.py
```

Expected at this revision: **27 tests passing**. The demo slices a synthetic 95-tool catalog to 33 tools for one role, an estimated ~66% schema reduction at roughly 4 characters per token. That is a reproducible estimate, not a billing guarantee.

## What this proves

- Per-role catalog slicing with schema budgets keeps irrelevant tools out of context.
- A broken tool becomes a readable error instead of crashing the agent loop.
- Timeout, circuit breaker and read-only idempotent caching contain retries and duplicate effects.

## Known limits

This is a focused library, not a complete MCP gateway. Before broader use, review `tools/list` pagination, SSE parsing, thread-safety of cache/breaker state and token counting with a real tokenizer.
