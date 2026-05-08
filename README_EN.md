# minimize-api-calls

A Hermes Agent skill that minimizes AI API calls during conversations through smart batching, tool selection, and speed optimization.

## What It Does

- Reduces API calls **5-60%** without sacrificing quality
- Provides decision framework: when to batch vs stay sequential
- Speed optimization: tool tiers, context slimming, streaming
- Quality preservation patterns for batched operations
- Anti-pattern detection for mid-conversation self-correction
- Real-world case studies with before/after call counts

## Quick Example

```python
# BEFORE (8 calls): find and fix TODOs
search_files("TODO") -> read_file("a.py") -> patch("a.py")
read_file("b.py") -> patch("b.py")
read_file("c.py") -> patch("c.py") -> terminal("pytest")

# AFTER (3 calls): same quality, 5 fewer calls
search_files("TODO")  # find all at once
execute_code:  # batch read + fix
  for match in matches:
      data = read_file(match.path, offset=match.line-2, limit=10)
      patch(match.path, old, new)
terminal("pytest | grep -E 'FAILED|passed'")  # verify
```

## Installation

```bash
# Copy to Hermes skills directory
cp -r minimize-api-calls ~/.hermes/skills/

# Or use the skill manager
hermes skill install ./minimize-api-calls
```

## Key Principles

1. **Batch when independent** - no data dependency -> batch is better
2. **Sequence when dependent** - each step determines next -> sequential
3. **Hybrid when possible** - batch-gather -> reason -> batch-act

## Version

6.0.0 - Consolidated and polished for public release.

## License

MIT
