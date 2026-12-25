# CipherCompile

**CipherCompile** (@ciphercompile) — daily problem-solving snippets by **Yabs Mullo** (@buya25), senior software engineer based in Doha / Kenya.

Small, practical problems. Clear code. Honest explanations — the kind of patterns that come up in real production systems, interviews, and code reviews.

- Portfolio: https://portfolio-v2-zeta-tawny-88.vercel.app/
- LinkedIn: https://www.linkedin.com/in/yabs-mullo/
- GitHub: https://github.com/buya25
- DEV: https://dev.to/buya25

## How CipherCompile works

- A new problem-solving snippet is posted regularly.
- Some posts are questions first: try them before the answer is published.
- Others include the snippet and a short explanation of why it works.

## Latest posts

### #148 — Python Async Trap (question only)

**Posted:** December 25, 2026  
**Answer due:** December 27, 2026 — the answer is not revealed yet.

What does this print, and why?

```python
import asyncio

async def task(name, delay):
    await asyncio.sleep(delay)
    print(name)
    return name

async def main():
    results = await asyncio.gather(
        task("A", 0.3),
        task("B", 0.1),
        task("C", 0.2),
    )
    print(results)

asyncio.run(main())
```

Think about the order of the printed lines versus the order of `results` before you run it. Share your reasoning, and check back on December 27, 2026 for the answer.

Full post: [posts/148-python-async-trap.md](posts/148-python-async-trap.md)

### Python: Group By Status

Grouping records by a field is one of the most common data-shaping tasks in backend code — orders by status, tasks by owner, events by type. In Python, `collections.defaultdict` makes it a clean single pass:

```python
from collections import defaultdict

orders = [
    {"id": 1, "status": "pending"},
    {"id": 2, "status": "shipped"},
    {"id": 3, "status": "pending"},
    {"id": 4, "status": "delivered"},
]

grouped = defaultdict(list)
for order in orders:
    grouped[order["status"]].append(order)

print(dict(grouped))
```

**Why this works:** `defaultdict(list)` creates an empty list the first time a new status is seen, so there is no need for an `if status not in grouped` check or `setdefault` boilerplate. It is a single O(n) pass, preserves the order records appear within each group, and reads exactly like the intent: group these by status.

Full post: [posts/python-group-by-status.md](posts/python-group-by-status.md)

## About CipherCompile

CipherCompile (@ciphercompile) is the public notebook of Yabs Mullo, a senior software engineer working between Doha and Kenya: daily problem-solving in Python, async patterns, APIs, and practical engineering trade-offs.

- Portfolio: https://portfolio-v2-zeta-tawny-88.vercel.app/
- LinkedIn: https://www.linkedin.com/in/yabs-mullo/
- DEV: https://dev.to/buya25
