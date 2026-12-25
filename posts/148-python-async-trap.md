# #148 — Python Async Trap (question only)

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

---

By Yabs Mullo, senior software engineer (Doha / Kenya).

- Portfolio: https://portfolio-v2-zeta-tawny-88.vercel.app/
- LinkedIn: https://www.linkedin.com/in/yabs-mullo/
- GitHub: https://github.com/buya25
