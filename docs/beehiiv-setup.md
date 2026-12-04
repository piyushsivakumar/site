# Beehiiv signup: setup notes

Status: live since Dec 4, 2026. The signup form is embedded on the home page, and double opt-in and the welcome email are on. Nothing here needs a key or password in this repo.

## What is in place

- The Beehiiv form (ID in `public/index.html`) sits in the `#signup` card, with a consent line under it and Beehiiv's `attribution.js` before `</body>`.
- The form asks for an email and an optional first name. Beehiiv edits to the form happen in Beehiiv (Subscribers, then Subscribe forms), not in this repo.
- After confirming, subscribers land on `/thanks` (`public/thanks.html`, noindex). The same URL is set as the Opt-in Redirect URL in Beehiiv.
- The welcome email greeting is `Hi {{first_name | there}},`, so it reads "Hi there," when no name is given. It is edited in Beehiiv (Settings, then Emails).
- Source tracking: a signup that arrived through `/yt` showed in Beehiiv as `embed: youtube / social` (tested Dec 4, 2026). A direct signup showed as `embed: piyushsivakumar.com / referral`.

## Testing a signup

- Beehiiv hides the form for a browser that has already subscribed. Test in a private window, or clear the site's data first.
- Delete test subscribers in Beehiiv (Delete, not Unsubscribe) so they can sign up again.
- Check the Acquisition source column under Audience, then Subscribers, then All subscribers.

## Not done here

- No API integration with Beehiiv (Ledger sync of signups) until the Owner approves it and the manual flow has passed its dry-run (PLAYBOOK section 9).
