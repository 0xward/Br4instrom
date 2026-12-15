# Verdict Ledger per Vector
| # | Vector | Hypothesis | A/B/unauth test | Real response | Verdict | Evidence |
|---|---|---|---|---|---|---|
| 1 | Mass assignment | extra field escalates | one field at a time | 200, field dropped | ignored | traffic id |
| 2 | Stored XSS | markup executes for other role | profile/title/filename | escaped | blocked | traffic id |
| 3 | BOLA/IDOR | swap ID | B token, A object | 403 | blocked | traffic id |

Zero bugs is legitimate when vectors are closed with evidence.
Nine clean beat ninety messy. Transport 400/422 is logged as noise, not a vuln.
