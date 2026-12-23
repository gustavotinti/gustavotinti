# Postmortem: three weeks without cloud billing on a live payments app

**Product:** Desafio Pago, a paid-challenge platform (Flutter web, Firebase, Cloud Functions, Pix payments).
**Window:** 7 Sep 2026 to 28 Sep 2026 without billing; backlog shipped on 23 Oct 2026.
**Author:** Gustavo Tinti

## Summary

The Google Cloud billing account behind the project stopped on 7 September. Firebase Hosting kept serving the static app, but everything that runs on the paid plan stopped: Cloud Functions, which hold all the money logic, the payment webhook, the server-rendered SEO pages and the sitemap. Billing came back on 28 September.

During those weeks two releases were finished and could not ship: a hardening release from a code audit (v3.8.0) and a feature release (v3.9.0). Shipping them later safely was harder than writing them.

## What broke and what did not

- **Stayed up:** the Flutter web app itself, served from Hosting.
- **Stopped:** every Cloud Function, including the Pix webhook that credits deposits and the scheduled job that closes challenges and pays prizes. Server-rendered pages and `/sitemap.xml` answered `503`.
- **Could not happen by design:** a half-applied balance. Every money movement runs inside a Firestore transaction, so an operation that cannot run does not run at all; there is no state where a deposit is credited but not recorded, or a prize paid twice.

## Why recovery was risky

When billing returned, production was running old functions, and the repository held a new app plus new functions. Deploying them in the wrong order would put a new client in front of old server code, or the reverse, while real users were moving money.

## What we did

1. **One cheap health signal.** `curl -s -o /dev/null -w "%{http_code}" https://desafiopago.com.br/sitemap.xml`: `503` means no billing, `200` means functions are serving. It became the first step of every deploy.
2. **A fixed deploy order**, written in the repo: functions, then Firestore and Storage rules, then the site build, then Hosting. The new app never runs against old functions.
3. **No partial deploys.** The rule was written down because a single-function deploy that "only fixes one thing" is exactly how app and server drift apart.
4. **Two deploy problems found on the way, and fixed:**
   - The functions bundle took 3.2 s to load because a large Google APIs client was imported at the top level, and the Firebase CLI's analysis step timed out. Loading that client lazily brought it to 0.6 s.
   - Aggregation queries (sums over challenges) failed in production until the composite indexes declared the summed field as ascending.

## What I would do earlier next time

- A billing budget alert with a low threshold, and a second payment method on the billing account.
- An uptime check on a function endpoint, not on the static site: the static site looked healthy the whole time.
- A reconciliation job between the payment provider and the ledger, so a webhook outage produces a list of deposits to credit instead of relying on users to report them.

## Takeaways

- Atomic transactions are what make an outage a delay instead of a data incident.
- Release order is part of the system. Write it down next to the code.
- Monitor the part of the system that carries the risk, not the part that is easiest to ping.
