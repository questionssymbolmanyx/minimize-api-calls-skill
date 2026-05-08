---
name: minimize-api-calls
description: "Use when optimizing AI agent efficiency. Smart batching, tool selection, and speed optimization to reduce API calls without sacrificing quality."
version: 6.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [efficiency, optimization, api-calls, cost-saving, performance, speed]
    related_skills: [plan, writing-plans]
---

# Minimize API Calls (Without Sacrificing Quality)

> Every tool call = 1 LLM inference. Reduce calls where batching is lossless. Stay sequential where reasoning matters.

## Table of Contents

1. [Core Principles](#core-principles)
2. [Decision Framework](#decision-framework)
3. [Batching Patterns](#batching-patterns)
4. [Speed Optimization](#speed-optimization)
5. [Quality Preservation](#quality-preservation)
6. [Advanced Patterns](#advanced-patterns)
7. [Anti-Patterns & Pitfalls](#anti-patterns--pitfalls)
8. [Case Studies](#case-studies)
9. [Quick Reference](#quick-reference)

---

## Core Principles

### The Three Laws

1. **Batch when independent.** No data dependency -> batch is strictly better.
2. **Sequence when dependent.** Each step's output determines the next -> sequential preserves reasoning.
3. **Hybrid when possible.** Batch-gather -> reason -> batch-act. Best quality-to-calls ratio.

### The Golden Rule

If batching loses the information the LLM needs to make the same decision as sequential, don't batch. If the information is preserved, always batch.

### The Speed Rule

Every token in context is processed on every call. The fastest call = smallest input + smallest output + fewest network round-trips.

### The Cost Model

Each API call has two costs:
- **Token cost**: input + output tokens processed by the LLM
- **Latency cost**: round-trip time for tool execution + LLM inference

Batching saves latency but may increase token count. The sweet spot depends on output size and downstream calls.

---

## Decision Framework

### Decision Flowchart

```
START: Need to do X
  |
  +-- Can I answer from context/memory?
  |   +-- YES -> Just answer. 0 calls.
  |
  +-- Single tool call, no follow-up?
  |   +-- YES -> Make the call. 1 call.
  |
  +-- Same operation on N items?
  |   +-- YES -> execute_code loop. 1 call.
  |
  +-- Need info from multiple sources?
  |   +-- Independent? -> Batch in execute_code. 1 call.
  |   +-- Dependent? -> Progressive disclosure. 2-3 calls.
  |
  +-- Verifying a write/patch?
  |   +-- Risky edit? -> 1 targeted read.
  |   +-- Safe edit? -> Trust return status. 0 extra calls.
  |
  +-- Browsing a website?
  |   +-- Static content? -> web_extract. 1 call.
  |   +-- Interactive? -> Browser, plan sequence first.
  |
  +-- Recurring task?
  |   +-- No reasoning needed? -> cronjob(no_agent=True). 0 calls/run.
  |   +-- Needs reasoning? -> cronjob(no_agent=False). 1 agent run.
  |
  +-- Re-searching known info?
      +-- YES -> session_search / honcho_search. 1 call.
```

### Three Tiers

**Tier 1 - Always Batch (Lossless):**
- Multiple independent file reads (read_file loop)
- Multiple independent web searches (web_search loop)
- Multiple URL extractions (web_extract([...], max 5))
- Multiple independent file writes
- Independent subtasks (delegate_task(tasks=[...]))

**Tier 2 - Batch with Caution:**
- Multiple patches on same file (use V4A multi-file patch)
- Multiple terminal commands (if independent, with error handling)
- Web search + extract pipeline (batch searches, then batch extracts)

**Tier 3 - Stay Sequential:**
- Debugging (each step determines the next)
- Code review (reason between files)
- Browser interactions (state changes unpredictably)
- Operations where error isolation matters

---

## Batching Patterns

### Pattern: Multi-File Search + Read

```python
from hermes_tools import search_files, read_file

# Step 1: find locations (1 call)
matches = search_files("def handle_error", file_glob="*.py", limit=10)
# Step 2: read only relevant sections (1 call)
for m in matches.get("matches", [])[:5]:
    path = m.get("path", m.get("file", ""))
    line = m.get("line", 1)
    data = read_file(path, offset=max(1, line-5), limit=20)
    print(f"=== {path}:{line} ===")
    print(data["content"])
# Result: 2 calls instead of 10+
```

### Pattern: Terminal Command Chaining

```python
from hermes_tools import terminal

# Dependent chain (stops on first failure)
terminal("cd /project && npm install && npm run build && npm test")

# Independent commands (continues on failure)
terminal("echo '=== Lint ===' && eslint . ; echo '=== Test ===' && jest")

# Data pipeline
terminal("find . -name '*.py' | xargs wc -l | sort -rn | head -20")

# Multi-step with variables
terminal("""
cd /project
branch=$(git branch --show-current)
echo "Branch: $branch"
git log --oneline -5
""")
```

**Key:** `&&` = stop on failure, `;` = continue, `|` = pipe

### Pattern: Bulk Edit with V4A Patch

```python
# 1 call for N files
patch(mode="patch", patch="""
*** Begin Patch
*** Update File: src/a.py
@@ function foo @@
-old line
+new line
*** Update File: src/b.py
@@ function bar @@
-old line
+new line
*** End Patch
""")
```

### Pattern: Progressive Disclosure

Start small, expand only if needed:

```python
# Level 1: What exists? (1 call)
search_files(target="files", pattern="*.py")
# Level 2: Where is the code? (1 call)
search_files("def main", file_glob="*.py")
# Level 3: Read specific section (1 call)
read_file("app/main.py", offset=45, limit=30)
# Stop if Level 1 answered the question
```

### Pattern: Batch-Gather -> Reason -> Batch-Act

The highest-quality hybrid pattern:

```python
from hermes_tools import search_files, read_file, patch

# Phase 1: Gather (1 call)
matches = search_files("deprecated_function", file_glob="*.py", limit=20)
# [LLM reasons about patterns across all matches]

# Phase 2: Act (1 call)
for m in matches.get("matches", [])[:5]:
    path = m.get("path", "")
    line = m.get("line", 1)
    data = read_file(path, offset=max(1, line-3), limit=10)
    old = data["content"]
    new = old.replace("deprecated_function", "new_function")
    if old != new:
        patch(path, old.strip(), new.strip())
        print(f"Fixed: {path}:{line}")
```

### Pattern: Avoid Re-Discovering Known Facts

1. **Memory is auto-injected** - don't ask for known preferences/env facts
2. **session_search before re-researching** - 1 call vs N calls
3. **honcho_search for factual recall** - cheaper than honcho_reasoning
4. **Don't re-read config files** - already in context from earlier turns

### Pattern: Cronjob no_agent for Watchdogs

```python
# Zero token cost per run - script stdout IS the message
cronjob(action="create", no_agent=True, script="check_disk.sh", schedule="every 2h")
```

Use for: disk/memory watchdogs, CI pings, health checks.
Don't use for: feed summarization, daily briefings (need reasoning).

---

## Speed Optimization

### Tool Speed Tiers

| Tool | ~Latency | Best For |
|---|---|---|
| memory / honcho_search | instant | Known facts |
| skills_list | instant | Check available skills |
| terminal (simple) | 1-2s | File ops, git, packages |
| read_file | ~1s | Reading specific files |
| search_files | 1-2s | Finding code patterns |
| patch / write_file | ~1s | Editing files |
| web_search | 2-3s | Finding URLs |
| web_extract | 3-5s | Reading web pages |
| execute_code | 3-10s | Batched operations |
| delegate_task | 10-30s | Parallel subtasks |
| browser_* | 3-5s/call | Interactive web |

**Rule: Always pick the fastest tier that can do the job.**

### Fast-Path for Common Tasks

```python
# File exists? FASTEST: terminal (1s)
terminal("test -f config.yaml && echo yes || echo no")
# Count matches? FASTEST: terminal (1s)
terminal("grep -c 'TODO' src/*.py 2>/dev/null")
# Git status? FASTEST: compound (1s)
terminal("git status -sb && echo '---' && git log --oneline -3")
# Package installed? FASTEST: direct check (0.5s)
terminal("python -c 'import requests; print(requests.__version__)' 2>/dev/null || echo N/A")
# Project structure? FASTEST: find (1s)
terminal("find . -maxdepth 2 -type f -name '*.py' | head -30")
```

### Context Window Slimming

Smaller context = faster inference. Every token is processed on every call.

```python
# BAD: dump 500-line file
data = read_file("large.py")
print(data["content"])

# GOOD: extract only signatures (~5% of file)
data = read_file("large.py")
for i, line in enumerate(data["content"].split("\n"), 1):
    if line.strip().startswith(("class ", "def ")):
        print(f"{i}: {line.strip()}")
```

**Token budget:**
- < 2K tokens: fast
- 2-5K: normal
- 5-10K: slower
- \> 20K: avoid

**Target: < 5KB output per execute_code block, < 10K tokens total per conversation.**

### Input Token Reduction

```python
# BAD: print 200 lines of npm install
r = terminal("npm install 2>&1")
print(r["output"])

# GOOD: print only outcome
r = terminal("npm install 2>&1")
if r["exit_code"] == 0:
    lines = r["output"].split("\n")
    added = [l for l in lines if "added" in l.lower()]
    print(f"Install OK: {added[-1] if added else 'done'}")
else:
    print(f"FAIL: {r['output'][-500:]}")
```

### Minimize LLM Output Tokens

Output tokens are generated one-at-a-time. Fewer = faster.

```python
# BAD: verbose
print("Based on my analysis, all tests have passed successfully!")

# GOOD: direct
print("PASS")

# BAD: per-item verbose
for svc in services:
    print(f"The service {svc} is currently {status}.")

# GOOD: table
print(f"{'SERVICE':<12} {'STATUS':<10}")
for svc, status in zip(services, statuses):
    print(f"{svc:<12} {status:<10}")
```

### Streaming-Friendly Patterns

Front-load the most important info so users see value immediately:

```python
# Print summary FIRST, then details
r = terminal("pytest 2>&1")
lines = r["output"].split("\n")
passed = len([l for l in lines if "PASSED" in l])
failed = len([l for l in lines if "FAILED" in l])
print(f"Results: {passed} passed, {failed} failed")  # user sees this first
if failed > 0:
    for l in lines:
        if "FAILED" in l:
            print(f"  {l.strip()}")
```

### Early Termination

Stop the moment you have enough information:

```python
# First-match stop
for m in matches:
    data = read_file(m["path"], offset=m["line"], limit=5)
    if "def target" in data["content"]:
        print(f"Found: {m['path']}:{m['line']}")
        break

# Threshold stop
terminal("grep -rn 'TODO' src/ | head -3")  # only need 3 examples

# Sufficiency stop in research
pages = web_extract(urls[:2])  # if first 2 answer the question, skip the rest
```

### Background Pre-Computation

```python
# Run slow ops in background while doing other work
terminal("npm run build 2>&1 | tail -20", background=True, notify_on_complete=True)
# Meanwhile, do quick work
terminal("npm test -- --listTests 2>&1")
```

### execute_code Internal Optimization

```python
# Use Python stdlib instead of tool calls
import json
with open("/tmp/data.json") as f:
    data = json.load(f)  # 0 tool calls

# Single pass over data
imports, defs, classes = [], [], []
for line in content.split("\n"):
    if "import" in line: imports.append(line)
    elif "def " in line: defs.append(line)
    elif "class " in line: classes.append(line)

# Built-in functions
count = content.count("TODO")  # fast
exists = os.path.isfile("config.yaml")  # fast
```

### Skill Loading Strategy

Each skill_view = ~2s + tokens that stay in context forever.

- **Load when:** task is complex (>3 steps), skill matches exactly
- **Skip when:** simple tasks, partially related, already loaded this session
- **Use references:** `skill_view(name, file_path="references/api.md")` loads less
- **Never load** to answer "what skills exist?" - use skills_list() (free)

---

## Quality Preservation

### The Golden Rule in Practice

| Scenario | Batch? | Why |
|---|---|---|
| N independent file reads | YES | LLM sees all at once, can cross-reference |
| Search + read pipeline | YES | Same info, fewer calls, MORE context available |
| Web research (multi-query) | YES | Can deduplicate URLs, sequential can't |
| Debugging (step-by-step) | NO | Each step determines the next |
| Large output + many follow-ups | MAYBE | Must trim output first |

### Output Formatting for Reasoning

```python
# Summary-first, details-second
print(f"SUMMARY: {passed} passed, {failed} failed")
if failed:
    print(f"FAILURES: {failures[:5]}")

# Table for comparisons
print(f"{'SVC':<10} {'STATUS':<8} {'MEM':<8}")
print("-" * 28)
for svc in services:
    print(f"{svc:<10} {status:<8} {mem:<8}")

# Annotated code blocks
print(f"// File: {path}, Lines {offset}-{offset+limit}")
for i, line in enumerate(data["content"].split("\n"), start=offset):
    print(f"{i:>4} | {line}")
```

### Preserve Decision Points

```python
# Surface pass/fail clearly (same info as sequential)
results = {}
for cmd, label in [("go build", "BUILD"), ("go test", "TEST")]:
    r = terminal(cmd)
    status = "PASS" if r["exit_code"] == 0 else "FAIL"
    results[label] = {"status": status, "output": r["output"][:500]}
    if status == "FAIL" and label == "BUILD":
        break

for label, info in results.items():
    print(f"[{info['status']}] {label}")
    if info["status"] == "FAIL":
        print(info["output"])
```

### Fallback: When Batching Degrades

- **Ambiguous results** -> do a focused sequential pass on 2-3 candidates
- **Output too large** (>20 items) -> narrow the query
- **Anomaly found** -> investigate immediately in the SAME block
- **Contradictions** -> sequential investigation required

### Scope Isolation

```python
# Prevent cross-contamination between items
for f in files:
    data = read_file(f)
    print(f"\n{'='*40}")
    print(f"FILE: {f} ({data['total_lines']} lines)")
    print(f"{'='*40}")
    for line_num, line in enumerate(data["content"].split("\n"), 1):
        if "def " in line or "class " in line:
            print(f"  {line_num:>4}: {line}")
```

---

## Advanced Patterns

### Adaptive Batching (Probe-then-Commit)

```python
matches = search_files("TODO|FIXME", file_glob="*.py", limit=50)
count = len(matches.get("matches", []))

if count == 0:
    print("No issues found!")
elif count <= 5:
    # Batch all
    for m in matches["matches"]:
        # process each
elif count <= 15:
    # Chunk by 5
    for i in range(0, count, 5):
        chunk = matches["matches"][i:i+5]
        # process chunk
else:
    # Sample first, categorize
    print(f"Found {count} issues, sampling top 10...")
```

### Hybrid Sequential-Batch

```python
# Parallel-gather -> sequential-refine
all_results = []
for q in ["query A", "query B", "query C"]:
    r = web_search(q, limit=5)
    all_results.extend(r["data"]["web"])
# [LLM picks best URLs]
pages = web_extract(top_urls[:3])

# Incremental batch with checkpoint
for i in range(0, len(files), 5):
    chunk = files[i:i+5]
    for f in chunk:
        data = read_file(f)
        # extract findings
    print(f"Chunk {i//5+1}: {len(findings)} issues so far")
    # LLM can adjust strategy between chunks
```

### Batch Error Recovery

```python
# Collect-then-report
results = {"ok": [], "fail": []}
for svc in services:
    r = terminal(f"systemctl is-active {svc}")
    if r["exit_code"] == 0 and "active" in r["output"]:
        results["ok"].append(svc)
    else:
        results["fail"].append({"name": svc, "error": r["output"].strip()})

print(f"Healthy: {len(results['ok'])}/{len(services)}")
if results["fail"]:
    for f in results["fail"]:
        print(f"  DOWN: {f['name']}: {f['error']}")

# Retry-on-failure
for url in urls:
    for attempt in range(3):
        r = terminal(f"curl -sf {url}")
        if r["exit_code"] == 0:
            print(f"OK: {url} (attempt {attempt+1})")
            break
        time.sleep(2 ** attempt)
    else:
        print(f"FAIL: {url} after 3 attempts")
```

### Chunking: Optimal Batch Sizes

| Operation | Safe Chunk | Why |
|---|---|---|
| read_file (small <100L) | 8-10 | Low output |
| read_file (large >500L) | 2-3 | High output, context risk |
| web_search | 5-8 | Compact results |
| web_extract | 3-5 | Full page content |
| terminal (simple) | 5-8 | Varies |
| terminal (build/test) | 1-2 | Long output |
| patch (diff files) | 5-10 | Small patches |
| search_files | 1-2 | Can be verbose |

### Context-Aware Batching

```python
# Tag results with metadata the LLM needs
files_with_risk = [
    ("src/auth.py", "high risk"),
    ("src/ui.py", "low risk"),
]
for path, risk in files_with_risk:
    data = read_file(path)
    if risk == "high risk":
        # Show all signatures
        for line in data["content"].split("\n"):
            if line.strip().startswith(("def ", "class ")):
                print(f"[HIGH] {path}: {line.strip()}")
    else:
        # Show count only
        defs = data["content"].count("def ")
        print(f"[LOW] {path}: {defs} functions")
```

### Direct Action Patterns

Push logic into code instead of LLM reasoning:

```python
# Pre-compute project type
r = terminal("""
if [ -f package.json ]; then echo "node"
elif [ -f pyproject.toml ]; then echo "python"
elif [ -f Cargo.toml ]; then echo "rust"
else echo "unknown"
fi
""")

# Batch decision-making
r = terminal("""
for svc in nginx postgres redis; do
    status=$(systemctl is-active $svc 2>/dev/null)
    echo "$svc:$status"
done
""")
down = [l.split(":")[0] for l in r["output"].split("\n") if ":active" not in l]
if down:
    print(f"DOWN: {', '.join(down)}")
else:
    print("All healthy")
```

### Caching and Deduplication

```python
# Deduplicate URLs before extracting
all_urls = set()
for q in queries:
    r = web_search(q, limit=5)
    for item in r["data"]["web"]:
        all_urls.add(item["url"])
pages = web_extract(list(all_urls)[:5])

# Cache expensive results to /tmp
terminal("pip list --format=json > /tmp/deps.json")
# Later: read instantly without re-running
```

### Conversation-Level Optimization

```python
# Front-load exploration (1 turn), then act (1 turn)
# Turn 1: gather everything
tests = terminal("pytest 2>&1 | tail -30")
readme = read_file("README.md")["content"][:2000]
structure = terminal("find src -name '*.py' | head -20")

# Turn 2: fix based on Turn 1 findings

# Batch across user questions (1 call for 3 questions)
node_ver = terminal("node --version")["output"].strip()
eslint = terminal("test -f .eslintrc* && echo yes || echo no")["output"].strip()
test_cmd = terminal("grep '"test"' package.json | head -1")["output"].strip()
```

---

## Anti-Patterns & Pitfalls

### Anti-Pattern Detection (Self-Check)

| Signal | Problem | Fix |
|---|---|---|
| Same tool 3+ times in a row | Should be batched | execute_code loop |
| Search->Read->Search->Read | Interleaved waste | Batch searches first |
| write_file -> read_file | Redundant verify | Trust return status |
| Read spiral (a.py -> b.py -> ...) | No strategy | search_files first |
| browser_click -> snapshot repeat | Could be scripted | browser_console JS |
| Asking user for lookup-able info | Wasting a turn | terminal / search_files |

### Speed Pitfalls

1. **Large context = slow inference.** 20K context takes ~2x longer than 10K.
2. **Verbose output = slow generation.** "PASS" (0.1s) vs "All tests passed!" (1s).
3. **Network 10x slower than local.** web_search (3s) vs grep (0.5s).
4. **Skill content bloats context permanently.** 10K skill = 10K extra on EVERY call.
5. **Re-reading known info.** Already in context from earlier turns.
6. **Not using background for slow ops.** 60s build blocks everything.
7. **Printing full tool output.** 200 lines of npm install = waste.
8. **Browsing when web_extract works.** 4 browser calls vs 1 extract call.

### Batching Pitfalls

1. **Batching dependent operations.** If B needs A's output, they must be sequential.
2. **50KB stdout cap.** Split large batches.
3. **5-minute timeout.** Use background+notify for >4min tasks.
4. **Browser state is session-bound.** Can't batch browser calls in execute_code.
5. **Adjacent patches conflict.** Combine into single patch or use V4A multi-hunk.
6. **Output huge but saved 1 call.** Context cost may exceed call savings.
7. **Errors buried in output.** Print failures prominently.

---

## Case Studies

### "Check if project builds"
- Before: 5 calls (read configs + install + build + test)
- After: 2 calls (read package.json + `npm install && npm build && npm test`)
- Saved: 3 calls

### "Find and fix all TODOs"
- Before: 8 calls (search + 3x read+patch + verify)
- After: 3 calls (search + batch read+patch + verify)
- Saved: 5 calls

### "Research topic and summarize"
- Before: 6 calls (3x search+extract)
- After: 2 calls (batch search + batch extract with dedup)
- Saved: 4 calls, plus deduplication bonus

### "Debug failing tests"
- Correct: 6 sequential calls (each step depends on previous)
- Compromise: 2-3 calls (batch gather -> reason -> batch fix)
- NOT: 2 calls (loses reasoning quality)

### "Explore unfamiliar codebase"
- Before: 10+ calls (exploratory spiral)
- After: 3 calls (search_files structure + read key files + find entry points)
- Saved: 7+ calls

---

## Quick Reference

### Strategy Table

| Situation | Strategy | Calls | Quality | Speed |
|---|---|---|---|---|
| N independent file reads | execute_code loop | 1 | = seq | faster |
| N independent web searches | execute_code loop + dedup | 1 | > seq | faster |
| N URLs to extract | web_extract([...]) | 1 | = seq | faster |
| N independent subtasks | delegate_task(tasks=[...]) | 1 | = seq | faster |
| N patches, different files | patch(mode="patch") V4A | 1 | = seq | faster |
| Search then read | search_files + read loop | 2 | = seq | faster |
| Browser interaction | sequential | N | = opt | normal |
| Debugging | probe -> reason -> act | 2-3 | = seq | faster |
| Codebase exploration | search_files -> reads | 2-4 | = seq | faster |
| Service health check | scan + conditional deep-dive | 1-2 | = seq | faster |
| Build pipeline | chain with && | 1 | = seq | fastest |
| Research + summarize | batch search -> extract | 2 | > seq | faster |
| Recurring watchdog | cronjob(no_agent=True) | 0 | N/A | instant |
| Simple question | answer from context | 0 | = seq | instant |
| File existence | terminal("test -f") | 1 | = seq | fastest |
| Count matches | terminal("grep -c") | 1 | = seq | fastest |

### Target Call Counts

| Task | Target | Stretch |
|---|---|---|
| Simple question | 0-1 | 0 |
| File read + edit | 2-3 | 2 |
| Multi-file refactor | 3-5 | 3 |
| Research + summarize | 2-3 | 2 |
| Debug + fix | 4-6 | 4 |
| Codebase exploration | 2-4 | 2 |
| Complex multi-step | 5-8 | 5 |

### Verification Checklist

**Call Efficiency:**
- [ ] Batched only truly independent operations
- [ ] Kept sequential where reasoning matters
- [ ] Applied probe-then-commit for unknown counts
- [ ] Followed the Three Laws

**Quality:**
- [ ] Output is structured (summary-first, clear boundaries)
- [ ] Decision points preserved (pass/fail, errors)
- [ ] Used /tmp for cross-batch state
- [ ] Deduplicated URLs before extraction

**Speed:**
- [ ] Used fastest tool tier
- [ ] Output < 5KB per execute_code block
- [ ] Terminal for simple checks (not read_file)
- [ ] Background for slow operations
- [ ] Summary before details (streaming)
- [ ] Logic in code, not LLM reasoning
- [ ] Python stdlib inside execute_code
- [ ] No re-reads from previous turns
- [ ] No unnecessary skill loads
- [ ] Total context < 10K tokens from tools

---

## Version History

- v6.0.0 - Consolidated 42 sections into 9. Added ToC, fixed formatting, removed duplication.
- v5.0.0 - Added speed optimization: tool tiers, context slimming, streaming, early termination.
- v4.0.0 - Added quality preservation: equivalence proofs, fallback patterns, chunking.
- v3.0.0 - Added anti-pattern detection, terminal chaining, cronjob no_agent, progressive disclosure.
- v2.0.0 - Added decision framework with three tiers, quality-aware batching.
- v1.0.0 - Initial release: basic batching patterns.
