# Offensive Security Studies

Hands-on notes from my journey into offensive security (red team / web pentesting).

I'm a Computer Engineering student building practical skills through labs — mostly
[PortSwigger Web Security Academy](https://portswigger.net/web-security) — and documenting
every lab in my own words: what the vulnerability was, what I tried (including what
failed), why the payload worked, and how a developer would fix it.

## How this repo is organized

One folder per topic, one file per lab:

```
sqli/     SQL injection
xss/      Cross-site scripting
auth/     Authentication flaws
ssrf/     Server-side request forgery
...
```

`modelo-anotacao-lab.txt` (inside `sqli/`) is the template I fill in for every lab.

## Progress

| Date | Topic | Lab | Level | Status |
|------|-------|-----|-------|--------|
| 2026-12-17 | SQLi | Hidden data in WHERE clause | Apprentice | ✅ Solved |
| — | SQLi | Login bypass | Apprentice | 🔜 Next |

## Method

1. Short theory first (15–20 min), just the concept.
2. Try alone for 30–45 min, writing down every attempt.
3. Stuck? Progressive hints, never the full solution first.
4. Write the note right after solving: root cause, payload breakdown, fix.
5. Redo the lab from memory 2–3 days later to check it actually stuck.

## Disclaimer

Everything here was done in authorized lab environments built for training.
Only test systems you own or have explicit written permission to test.
