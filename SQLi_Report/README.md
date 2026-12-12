# SQL Injection — North Pole Task Tracker (`termSqlInjection`)

**Category:** Web / SQL injection
**Target:** `https://sqli.2026.holidayhackchallenge.com/` (challenge `termSqlInjection`)
**Scenario:** Sparkle Redberry (in the Antechamber) is helping Angel and Tinsel, who are locked out of the North Pole Task Tracker. Get them back in and recover **both** to-do lists.
**Technique:** Two injections — a balanced-quotes **login auth bypass**, then a **search-box filter bypass** that widens the query to dump the whole task table.
**Flag:** `HHC{yOu_f0und_s0m30n3_3ls3s_t0d0_l1…}` (recovered from the second user's list)

---

## 1. Summary

The Task Tracker is a login-gated to-do app. Both of its interactive fields build SQL from raw user input, giving two injection points:

1. **The login form's password field** is "trusting" — injecting `') OR ('1'='1` makes the authentication `WHERE` clause always true, logging in as the first user with no valid password. The parenthesis-and-balanced-quote form is needed because the query wraps the input in `(...)` and commenting it out with `--` would unbalance a trailing paren.
2. **The search box** filters the task table by the current user. Injecting `' OR 1=1 -- -` forces that filter true, so instead of one user's slice it returns **every row in the table** — exposing the other elf's to-do list, which contains the flag.

Recovering the first list is just reading it after login (`GET /api/todo`); recovering the second is the filter-bypass search. The challenge is a clean demonstration of "same table, different list": don't change the `SELECT`, just widen the `WHERE`.

---

## 2. Recon — the Task Tracker

The challenge brief: Angel and Tinsel are locked out, and both of their lists need recovering.

![SQL Injection challenge intro — help Angel and Tinsel recover both to-do lists](images/01-challenge-intro.png)

The tracker is in "closed beta" behind a signup/login. The signup page performs a live username-availability check (itself a hint that input is being run against the users table):

![Signup page — "sparkleredberry" username is available](images/02-signup-username-check.png)

The three in-game hints map directly onto the two injections:

- **The Search Box Remembers Everyone** — *"A search filter built from raw input can be bent to look past its intended boundary. Think about what else lives in that same table."* → the filter-bypass on the search box.
- **The Password Field Believes You** — *"The username field checks itself carefully. The password field is far more trusting. Make the database say yes no matter what you typed."* → auth bypass via the password field.
- **Balance the Quotes** — *"You can't easily use `--`… Balancing the quotes may be your easiest option."* → the query wraps input in parentheses, so use a balanced `')  OR ('1'='1` instead of a comment.

---

## 3. Injection 1 — login auth bypass (password field)

The login query is roughly:

```sql
SELECT * FROM users WHERE username = '<user>' AND password = ('<pass>')
```

Because the password is wrapped in parentheses, a plain `' OR '1'='1' -- ` would leave the trailing `)` unbalanced and error. The balanced payload closes both the quote **and** the paren, then re-opens a true condition that the query's own trailing `')` completes:

```
') OR ('1'='1
```

This yields `… AND password = ('') OR ('1'='1')` — always true — so the database "says yes" and logs us in as the first user. The app loads that user's to-do list:

![Logged in via auth bypass — the first user's three tasks](images/03-login-bypass-first-list.png)

**First list recovered** (also available directly at `GET /api/todo`, returning `user_id: 1`):

```json
[
  {"id":1,"item":"Fetch Christmas Tree (the good one, not the Charlie Brown one)","user_id":1},
  {"id":2,"item":"Untangle Christmas Lights (again)","user_id":1},
  {"id":3,"item":"Stop re-gifting the fruitcake","user_id":1}
]
```

---

## 4. Injection 2 — search-box filter bypass (the second list)

The search box filters the task table by the logged-in user, with a query shaped like:

```sql
SELECT ... FROM items WHERE owner = '<search>' AND ...
```

Forcing the `WHERE` always true returns **every** row, not just the current user's slice. Since the query here tolerates a comment, the simplest payload works:

```
' OR 1=1 -- -
```

The list expands from three items to the full table — including the second elf's tasks, the last of which carries the flag:

![Search box with ' OR 1=1 -- - returning the whole task table, including the flagged task](images/04-search-filter-bypass-flag.png)

The additional (other-user) rows revealed:

- Water the frost ferns before they judge me
- Reroute cryo-ice shipment to Sub-level 3
- Return the toolkit I borrowed from Ginger
- Tidy the inspection logs before audit
- Pick up new stockings, mine caught fire, long story
- **URGENT before Christmas Eve — confirm delivery. `HHC{yOu_f0und_s0m30n3_3ls3s_t0d0_l1…}`**

> **Flag:** `HHC{yOu_f0und_s0m30n3_3ls3s_t0d0_l1…}` — the task text (and flag) is cut off behind the row's delete button in the screenshot; the readable portion is shown here. The full value reads out to "you found someone else's to-do list"; confirm the exact trailing characters from the row/`/api/todo` response rather than the truncated UI.

This is the **"same table, different list"** pattern — widen the `WHERE` rather than rewrite the `SELECT`, so the page renders normally on the same columns while returning hidden rows. The supporting technique note:

![Filter-bypass technique: force the WHERE true to reveal other users' rows](images/05-filter-bypass-technique.png)

> Variants for other contexts: `' OR '1'='1` (string field, balanced, no comment), `0 OR 1=1` (numeric field, no quotes), `%' OR '1'='1` (LIKE search box). If a `LIMIT` hides rows, add ordering (`' OR 1=1 ORDER BY id DESC -- -`); to target a specific hidden row, `' OR owner='admin' -- -` or `' OR id=1 -- -`.

---

## 5. Recovered values

| Item | Value |
|---|---|
| Host | `sqli.2026.holidayhackchallenge.com` (challenge `termSqlInjection`) |
| Login bypass (password field) | `') OR ('1'='1` (balanced quote + paren, no comment) |
| Search filter bypass | `' OR 1=1 -- -` |
| Data endpoint | `GET /api/todo` |
| First list (`user_id 1`) | Fetch Christmas Tree / Untangle Christmas Lights / Stop re-gifting the fruitcake |
| Flag | `HHC{yOu_f0und_s0m30n3_3ls3s_t0d0_l1…}` (truncated in UI) |

---

## 6. Key takeaways & remediation

- **Parameterize every query.** Both injections exist because input is concatenated into SQL. Prepared statements / bound parameters make `') OR ('1'='1` and `' OR 1=1 -- -` inert literal strings.
- **Never authenticate by "does a row match a string."** The password field should verify a hash of the submitted password against the stored hash in application code, not let the database decide truthiness of an injectable clause.
- **Enforce authorization in the query, server-side.** The search filter must scope to the session's user via a bound parameter that the client can't override — `WHERE owner = :current_user` with `:current_user` taken from the server session, not from input that can be OR-ed true.
- **Don't rely on `--` being hard to use.** The "balance the quotes" twist (wrapping input in parentheses) is not a defense — it only changes the payload shape, as `') OR ('1'='1` shows.
- **Least-data responses.** `/api/todo` returning rows keyed by `user_id` with no server-side ownership check means even the API alone leaks other users' data once the filter is bypassed.

---

