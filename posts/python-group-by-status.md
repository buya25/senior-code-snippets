# Python: Group By Status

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
# {
#   "pending": [{"id": 1, ...}, {"id": 3, ...}],
#   "shipped": [{"id": 2, ...}],
#   "delivered": [{"id": 4, ...}],
# }
```

## Why this works

`defaultdict(list)` creates an empty list the first time a new status is seen, so there is no need for an `if status not in grouped` check or `setdefault` boilerplate. It is a single O(n) pass, preserves the order records appear within each group, and reads exactly like the intent: group these by status.

## When to reach for it

- Building API responses grouped by status, category, or owner.
- Aggregating events or logs before counting or summarising.
- Anywhere you would otherwise write a manual "check, create, append" loop.

One caution: accessing a missing key on a `defaultdict` creates it. Convert to a plain `dict` with `dict(grouped)` before passing it on if downstream code should not mutate it by accident.

---

By Yabs Mullo, senior software engineer (Doha / Kenya).

- Portfolio: https://portfolio-v2-zeta-tawny-88.vercel.app/
- LinkedIn: https://www.linkedin.com/in/yabs-mullo/
- GitHub: https://github.com/buya25
