# Pyramid / 3D Jigsaw — Client-Side Result Signing (HMAC Key Leak)

**Category:** Web / Client-Side Crypto — *"The Key Ships With the Page"*
**Target:** 3D pyramid jigsaw speedrun game (Three.js front end)
**Endpoint:** `POST /api/level-result`
**Vulnerability:** HMAC signing key hardcoded in shipped client JavaScript → forgeable result signatures
**Outcome:** Submitted a forged, signed "winning" result to pass the server's integrity check.

---

## 1. Summary

The game asks the player to complete a 3D jigsaw pyramid within a time limit, then reports the result to the server. Each result is protected by an HMAC-SHA256 signature so the server can tell a "real" completion from a tampered one.

The flaw is structural: **the signing happens in the browser**, which means the signing key has to ship inside the page's JavaScript. Because the browser can read anything it runs, the key is recoverable — and once the key is known, any `level` / `elapsedMs` pair can be signed and accepted. The signature only proves "whoever submitted this had the key," and in this design *everyone* who loads the page has the key.

The one real server-side control is a **plausibility floor**: times that are impossibly fast are rejected with `"cheating is not allowed"`. Beating the challenge therefore means submitting a *forged but believable* time, not the absurd minimum.

---

## 2. Reconnaissance — finding the signing code

The client ships a bundled `game.bundle.js`. Using the accompanying source map (`.map`), the original modules were recovered and browsed directly in DevTools → **Sources**. The file tree exposes the challenge origin, the Three.js assets, and the recovered game source.

![DevTools Sources panel showing the recovered game source and the challenge file tree](images/01-sources-sourcemap-recovery.png)

*Recovering original source from the source map makes the rest of the analysis trivial — the logic reads like the author's own code rather than minified output.*

**Takeaway:** Shipping source maps to production hands an attacker the un-minified source. Even without them, the key would still be present in the bundle; the map just saves time.

---

## 3. The signing key leak

Scanning the recovered module for secrets immediately surfaces a module-scoped constant holding the HMAC key in plaintext:

```js
const RESULT_SIGNING_KEY = "Pr377ySur37hisIsS3cur3";
```

![Recovered source with RESULT_SIGNING_KEY highlighted on line 124](images/02-signing-key-leak.png)

That single line is the whole game. Any "signature" the server validates is computed with this key, and the key is now in our hands.

---

## 4. How the signature is built

The recovered `createResultSignature` and `postLevelResult` functions show exactly how a result is signed and submitted:

![Recovered createResultSignature and postLevelResult functions](images/03-recovered-signing-source.png)

Reconstructed scheme:

- **Payload:** the string `` `${level}:${elapsedMs}` `` — just the level number and the elapsed time, colon-separated.
- **Signature:** `HMAC-SHA256(payload, RESULT_SIGNING_KEY)`, encoded as lowercase hex.
- **Submission:** `POST /api/level-result` with a JSON body of `{ level, elapsedMs, signature }`.

Because the payload is fully attacker-controlled and the key is known, a valid signature can be produced for *any* values we choose.

---

## 5. Timer logic and the full flow

Viewing the signing functions alongside `startGameTimer` confirms the complete client-side flow and the values involved. The timer allows `blockCount * 5` seconds, and `elapsedMs` is derived from `Date.now()` deltas on the client — none of which the server can independently verify. It only sees whatever we POST.

![startGameTimer, createResultSignature and postLevelResult with the key highlighted](images/04-timer-and-signing-flow.png)

This is the key architectural weakness: **the client both measures the time and vouches for it.** The server's only defense is the signature (which we can forge) plus a sanity check on the value itself.

---

## 6. Analysis — why this is fully exploitable

With the key, the payload format, and the endpoint all known, the module-scoped functions don't even need to be called. The entire signing-and-submit flow can be replicated from scratch in the page console: sign a chosen `level:elapsedMs`, and POST it. The server trusts whatever is signed.

![Analysis: the server trusts whatever you sign, so replicate the flow in the console](images/05-exploit-analysis.png)

> Note: `createResultSignature` is module-scoped, so it isn't reachable from the console as a global (`undefined`). The fix is simply to reimplement it inline — it's a handful of Web Crypto calls — rather than fight with breakpoints or Local Overrides.

---

## 7. Exploit — forging a signed result

The following self-contained snippet, pasted into the game page's console, imports the leaked key, signs a chosen result, and submits it:

```js
(async () => {
  const KEY = "Pr377ySur37hisIsS3cur3";
  const level = 10;        // target level (set to currentLevels / the game's max)
  const elapsedMs = 1500;  // a *plausible* fast time — see §8

  const enc = new TextEncoder();
  const k = await crypto.subtle.importKey(
    "raw", enc.encode(KEY),
    { name: "HMAC", hash: "SHA-256" }, false, ["sign"]
  );
  const buf = await crypto.subtle.sign("HMAC", k, enc.encode(`${level}:${elapsedMs}`));
  const signature = [...new Uint8Array(buf)]
    .map(b => b.toString(16).padStart(2, "0")).join("");

  const res = await fetch("/api/level-result", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ level, elapsedMs, signature })
  });
  console.log(res.status, await res.text());  // response message
})();
```

The first attempt used the absurd minimum, `elapsedMs = 1`, to confirm the signature itself validates:

![Forged-result payload pasted into the console with elapsedMs = 1](images/06-forge-payload-console.png)

---

## 8. Anti-cheat tuning — the plausibility floor

Submitting an impossibly fast time passes the *signature* check but trips a server-side sanity check. With `elapsedMs = 3`, the server responds `200` with `{"message":"cheating is not allowed"}` — the signature was accepted as valid, but the value was rejected as implausible:

![Console response: 200 with "cheating is not allowed" for an impossibly fast time](images/07-plausibility-floor-rejected.png)

This is the important subtlety: a `200` here is **not** success — it's the server confirming our signature was valid while refusing the implausible time. The integrity layer is fully defeated; only the plausibility heuristic remains.

Sweeping the value upward, a believable fast time (around `elapsedMs = 1500`, near the fastest legitimate record) clears the floor and is accepted. The `level` is set to the game's maximum. Since we hold the key, the signature validates for whatever values we choose — the only constraint left is making the time look human.

**The win is a *plausible* forged time, not the absurd minimum.**

---

## 9. Key takeaways

- **Never sign on the client.** Any secret shipped to the browser — bundled, minified, or source-mapped — is public. HMAC with a client-held key provides zero integrity against the client.
- **Source maps in production** hand an attacker clean source. Strip or restrict them, though this only raises the effort, not the possibility.
- **Trust server-measured facts, not client-reported ones.** The server accepted a client-supplied `elapsedMs`; it should measure timing itself (e.g., issue a signed start-token server-side and compute elapsed time on receipt).
- **A plausibility check is a backstop, not a boundary.** It narrowed the exploit slightly but never stopped it. Signatures accepted here regardless of value prove the integrity control was cosmetic.
- **Module scope is not security.** `createResultSignature` being unreachable as a global was a five-minute speed bump — the logic was reimplemented inline from the recovered source.

### Remediation
- Move result validation server-side: generate and store a per-game nonce/start timestamp on the server; compute elapsed time from server-observed events.
- If signatures are kept, sign on the server with a key the client never sees, and bind the signature to a server-issued session nonce so a captured signature can't be replayed or forged.
- Treat the leaked value `Pr377ySur37hisIsS3cur3` as burned and rotate it — though rotation is meaningless while the key still ships to the browser.

---

**Leaked key:** `Pr377ySur37hisIsS3cur3`
**Signed payload format:** `` `${level}:${elapsedMs}` `` → `HMAC-SHA256` (hex)
**Endpoint:** `POST /api/level-result` — body `{ level, elapsedMs, signature }`
