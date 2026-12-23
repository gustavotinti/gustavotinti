# Case study: stopping form spam without a CAPTCHA and without losing a real lead

**Product:** HireBrazilDevs, a nearshore engineering studio. The contact form on the marketing site creates a lead, emails the studio and sends the buyer an automatic acknowledgement.
**Date:** December 2026
**Author:** Gustavo Tinti

## Problem

The form already had a honeypot: a hidden field that people never see and naive bots fill in. In December, bots started getting past it. Between 21 and 23 December, 12 fake leads arrived, each one emailing the studio and, worse, sending the "we got your request" email to a throwaway address, which slowly damages the sending domain's reputation.

Nothing about the fake leads was random noise. They followed patterns:

- Company names in the shapes that fake-data generators produce: `Streich, Romaguera and Bernhard`, `Pacocha - Kemmer`, `Gaylord Group`, `Hickle Inc`, `Considine and Sons`.
- A "project brief" that was a product-review sentence: `this product is top-notch.`, `My co-worker Fate has one of these. He says it looks tall.`
- Several arriving seconds apart, some from disposable email domains.

## Constraints

- **Never lose a real lead.** One missed buyer costs more than a month of spam.
- **No CAPTCHA.** The form is the last step before a buyer commits; friction there costs conversions.
- **Explainable.** If something is flagged, the reason must be visible.

## Design

A small scoring function on the server (`spam.js`), applied before the lead is stored:

| Signal | Points |
|---|---|
| Company matches a fake-data generator pattern | 2 |
| Brief is a product-review phrase | 2 |
| Brief is short and has no hiring vocabulary at all | 1 |
| Two or more links in the brief | 2 |
| Submitted less than 3 s after the page opened | 2 |

A lead is spam at **3 or more points**. Two decisions matter more than the weights:

1. **No single weak signal can flag a lead.** Timing alone scores 2, below the threshold, because a buyer with a wrong computer clock must still get through. A real company called "Hartwell Group" also scores 2 and passes.
2. **Spam is not deleted.** It is stored with `spam: true`, the reasons, and `handled: true`. It skips both emails and the AI pre-processing, but it is still visible in the admin panel. A false positive is a click away from being answered.

The page sends the time it was opened; the server computes the elapsed time. No new dependency, no third-party script.

## Verification

- Unit tests for every fake lead that had arrived, for real requests with and without a company or brief, for real companies whose names use `and` or `-`, and for a human-written sales pitch that is not a bot.
- A live test after deploy: a spam-shaped submission was stored as handled spam, and no email was sent.
- When a second wave showed new patterns (`X Group`, `X Inc`, `X and Sons`), they were added with tests and redeployed the same day.

## Result

From deploy onward, bot submissions stop generating email in either direction, and the inbox shows only leads a person should read. The next step, if bots adapt again, is an invisible challenge (Cloudflare Turnstile), not a visible CAPTCHA.

## Takeaways

- Look at the spam before writing the filter. These bots were consistent enough to score, and that is usually the case.
- Make the filter's output a label with reasons, not a delete.
- Protect the sender reputation: the automatic reply to a fake address was the most expensive part of the problem.
