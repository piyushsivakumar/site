# Beehiiv signup: setup steps

Status: waiting on the Owner to create the Beehiiv account. Nothing below needs a key or password in this repo.

## Owner steps (Claude does not create accounts or accept terms)

1. Create a Beehiiv free account and a publication named for the brand (own name, per PLAYBOOK section 1).
2. In Beehiiv, open the subscribe form / embed tool and copy the embed code for the signup form. Menu names change, so go by what you see.
3. Check on the Beehiiv pricing page that the free plan still covers what you need (UNVERIFIED until checked).
4. Send the embed code to the Builder, or paste it yourself (step 3 below). Embed code is public by design, but never paste an API key.

## Builder steps once the embed code exists

1. In `public/index.html`, replace the `<p>Email signup opens soon.</p>` line inside `<div class="card" id="signup">` with the embed code.
2. Open the site locally (any static server on `public/`) and confirm the form shows, submits and the confirmation email arrives.
3. Test source tracking: visit `/ig`, sign up with a test address, and check whether Beehiiv records the `utm_source`. Whether the embed captures UTM values is UNVERIFIED; if not, use Beehiiv's own UTM or referral options and log the result in the Ledger Leads tab.
4. Add a short privacy line under the form (what the emails are, how to unsubscribe).
5. Commit to `main`; the site deploys itself. Re-check `https://piyushsivakumar.com/#signup`.

## Not done here

- No form is live: a form pointing nowhere would collect nothing.
- No API integration with Beehiiv (Ledger sync of signups) until the Owner approves it and the manual flow has run 3 times.
