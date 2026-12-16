# Quick Wins Scan (copy-paste prompt)

Use when you have one hour, not a full audit day. Still read-only.

```text
Read-only quick scan. Change nothing. Check only these ten, and for
each answer: found where (file:line) / not found / not relevant,
impact, effort, and the measurement that would prove it.

1. Duplicate API calls for the same data on one page
2. Unpaginated lists or unbounded queries
3. Oversized payloads or unused fields in API responses
4. N+1 queries or repeated full-file reads in loops
5. Sequential independent requests that could run in parallel
   (only if parallelising cannot overload the source or break locks)
6. Heavy work on request paths (PDF, mail, AI, image processing)
7. External calls without timeouts
8. Missing compression or cache headers on static assets
9. Heavy JS (charts, editors, maps) loaded on pages that do not use it
10. Blank screens or spinners instead of skeleton loading states

End with the top 3 by impact/effort and stop. No fixes without my
approval by number.
```
