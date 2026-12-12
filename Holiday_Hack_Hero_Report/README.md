# Holiday Hack Hero — "Backstage Pass" (Forging the End-of-Song Report)

**Category:** Web / client-side game — request forgery & replay
**Target:** `hero.2026.holidayhackchallenge.com` (challenge `termHero`) — a browser rhythm game
**Scenario:** Noel Boetie needs the **Holiday Hack Hero** finale cleared before the festival, but the hardest song is charted faster than any elf (or human) can play.
**Technique:** The game reports results to the server over unsigned API calls. Rather than play, forge a plausible winning end-of-song report straight from the browser.
**Result:** Submitted a crafted 95%-accuracy run for `winter_oveland_hard` → **Challenge Complete**.

---

## 1. Summary

Holiday Hack Hero is a rhythm game whose finale song is deliberately impossible to play by hand. The hints say the quiet part out loud: *"Anything the game can do, you can do too,"* and *"ask what else in your browser can press buttons."* In other words — don't play it, **forge the score report**.

Watching the Network tab shows the game streams its results to the server as plain `POST` requests with **no signature and no authentication** (`credentials: "omit"`). The client is fully trusted. So the exploit is to send a forged submission with a passing score.

The one subtlety is an anti-cheat heuristic hinted by *"Feel the Rhythm"*: **an impossibly perfect run looks as wrong as a sloppy one.** A 100% / zero-miss score is a red flag. The winning move is a *believable* run — the finale requires 95% accuracy, so the forged payload reports exactly **95.0%** (20 misses out of 402 notes), clearing the bar without looking superhuman.

---

## 2. The game and the wall

Each song ends with a grade and a pass/fail check against an accuracy threshold. The Easy song (`winter_oveland_short`) needs **60% accuracy**; a no-input run scores 0% → grade **F**, *"Score not high enough."* The leaderboard is already full of obviously-forged entries — note the top name is a SQL-injection-style string (`x' OR '1'…`) and every score is an identical `88,250 / 100%`:

![Easy song fail screen (F grade, need 60%) with a forged-looking leaderboard](images/01-game-wall-easy.png)

The **finale** (`winter_oveland_hard`, *"Winter Oveland — But Harder"*) raises the bar to **95% accuracy**. Even a strong manual attempt (92.8%, grade A) falls short:

![Hard song fail screen: 92.8% accuracy, grade A, "Need 95% accuracy"](images/05-hard-song-fail-95.png)

This is the challenge: 95% on a chart too fast to play. The answer is in the network traffic.

---

## 3. Mapping the traffic

The game talks to a small REST API. The leaderboard is a simple GET:

```
GET /api/leaderboard/winter_oveland_short?limit=8
```

![Leaderboard request headers showing the /api/leaderboard path and termHero referer](images/03-leaderboard-endpoint.png)

Scores are reported to `POST /api/session/submit-score`. During play the game sends **many** `submit-score` requests — one per note / progress tick — each carrying the running tally (`accuracy`, `hits`, `current_time`, `is_passing`, `score`). A single play produces dozens of them:

![DevTools Network tab: a long stream of submit-score POSTs, one payload expanded](images/02-submit-score-stream.png)

A representative in-progress payload:

```json
{
  "session_id": "7877e21a-a5f6-452c-a93a-e8f4a11c8ed8",
  "song": "winter_oveland_short",
  "accuracy": 0,
  "current_time": 40041.6,
  "hits": { "perfect": 0, "great": 0, "good": 0, "miss": 60 },
  "is_passing": false,
  "max_combo": 0,
  "score": 0
}
```

Crucially, "Copy as fetch" on one of these shows there's **no signature, token, or HMAC** anywhere — just a JSON body, and even `credentials: "omit"`:

![Copy-as-fetch of submit-score: application/json body, no signature, credentials omit](images/04-submit-score-fetch-unsigned.png)

```js
fetch("https://hero.2026.holidayhackchallenge.com/api/session/submit-score", {
  "headers": { "content-type": "application/json", /* ... */ },
  "body": "{\"session_id\":\"7877e21a-...\",\"song\":\"winter_oveland_short\",\"accuracy\":0,\"score\":0,\"hits\":{\"perfect\":0,\"great\":0,\"good\":0,\"miss\":353},\"max_combo\":0,\"total_notes\":353,\"is_passing\":false,\"difficulty\":\"Easy\"}",
  "method": "POST", "mode": "cors", "credentials": "omit"
});
```

Because the server trusts whatever the client sends, the score can simply be dictated.

---

## 4. How a "win" is recorded

Two observations from the traffic define the winning condition:

1. **Only the final `submit-score` of a run has `is_passing: true`.** The stream of per-note updates ends with one report that flips `is_passing`.
2. **A separate "complete" request fires to a different endpoint.** After the passing `submit-score`, the game posts to `complete-challenge` — this is the call the server treats as "challenge cleared."

So the forgery target isn't just any `submit-score`; it's a **passing submission followed by the `complete-challenge` call**, both carrying a believable score.

---

## 5. The anti-cheat subtlety — don't be perfect

The *"Feel the Rhythm"* hint — *"a performance that's impossibly perfect can look just as wrong as a sloppy one"* — is a real constraint. The server (or heuristic) rejects results that are too clean: a 100% / zero-miss run, or timing that no human could produce. The forged payload therefore reports a **plausible** result rather than a flawless one:

- Accuracy **95.0%** — just over the 95% threshold, not above it by a suspicious margin.
- A realistic hit distribution with **misses present** (`miss: 20`) and a mix of perfect/great/good.
- A score consistent with that accuracy and the chart's note count (`total_notes: 402`).

---

## 6. The exploit — forge a plausible winning report

Using the captured request as a template (Copy as fetch / cURL, or Edit-and-Resend), submit a crafted passing result for the finale, then let/replay the `complete-challenge` call. The forged payload that cleared the challenge:

![Forged complete-challenge payload: 95% accuracy, miss 20, score 32575, total_notes 402](images/06-forged-complete-payload.png)

```json
{
  "session_id": "af0b4445-9032-417b-a3db-3f6fd326408b",
  "song": "winter_oveland_hard",
  "accuracy": 95,
  "hits": { "perfect": 136, "great": 129, "good": 117, "miss": 20 },
  "resource_id": "a6cde6cd-2f69-4ec1-8866-853b6beaa95e",
  "score": 32575,
  "total_notes": 402
}
```

Every field is internally consistent: 136 + 129 + 117 + 20 = 402 notes, and the weighted hits land at ~95% accuracy for a score of 32,575 — a result that reads as a genuinely good (not impossible) run.

> Because the submission is unsigned and same-origin, this can be fired straight from the console with `fetch`, or replayed with `curl` using the captured headers. No auto-play or key-event simulation is needed, though those are valid alternatives (dispatch `KeyboardEvent`s on an interval, call the game's judge function directly, or slow `performance.now`).

---

## 7. Result — challenge complete

The crafted submission is accepted: grade **S**, score **32,575**, **CHALLENGE COMPLETE!**

![Winter Oveland But Harder: 95.0% accuracy, grade S, CHALLENGE COMPLETE](images/07-challenge-complete.png)

The `complete-challenge` response confirms it server-side:

![complete-challenge response JSON: challenge_completed true, success true](images/08-complete-challenge-response.png)

```json
{
  "accuracy": 95.02,
  "challenge_completed": true,
  "duration": 80.5,
  "leaderboard": { "is_new_high": true, "rank": 390, "score": 32575, "total_players": 428 },
  "message": "Challenge completed. Great work!",
  "success": true
}
```

---

## 8. Recovered values

| Item | Value |
|---|---|
| Host | `hero.2026.holidayhackchallenge.com` (challenge `termHero`) |
| Finale song | `winter_oveland_hard` — pass threshold **95% accuracy** |
| Leaderboard endpoint | `GET /api/leaderboard/{song}?limit=8` |
| Score endpoint | `POST /api/session/submit-score` (streamed per note; **unsigned**, `credentials: omit`) |
| Completion endpoint | `POST .../complete-challenge` (the "different URL" that marks it cleared) |
| Winning payload | `accuracy 95`, `hits {136/129/117/20}`, `score 32575`, `total_notes 402` |
| Result | grade **S**, `challenge_completed: true`, rank 390 / 428 |

---

## 9. Key takeaways & remediation

- **Never trust the client for score/authority.** The whole break is that `submit-score` and `complete-challenge` accept whatever JSON the browser sends. The server must compute or validate results from authoritative inputs, not accept a client-declared `score`/`is_passing`.
- **Sign and bind submissions.** Each result should carry a server-issued, per-session token/HMAC tied to the actual gameplay stream, so a fabricated or replayed body is rejected. There was no signature field at all.
- **Validate server-side plausibility *and* provenance.** The "impossibly perfect" heuristic is a good instinct, but it's a weak backstop — a forged 95% sails right through it. Verify the submission against the recorded note-timing stream the server itself served, not against a loose accuracy ceiling.
- **Rate-limit and correlate the stream.** Dozens of `submit-score` posts per song, endable at any point by a single forged "passing" one, means the server should require the full, consistent progression (and the matching `session_id`/`resource_id`) before honoring `complete-challenge`.
- **The leaderboard is already evidence.** Entries like `x' OR '1'…` and uniform `88,250 / 100%` scores show the endpoint was being tampered with broadly — a signal the trust boundary was missing, not just bypassable.


