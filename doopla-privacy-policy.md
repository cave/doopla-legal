# Privacy Policy

**Last updated:** 15 May 2026

Doopla is a mobile app that helps Panini FIFA World Cup 2026 sticker collectors find each other, swap doubles, chat, and rate completed swaps. This document explains what data the app collects, why we collect it, and the choices you have over it. It applies to the Doopla iOS and Android apps and the API at `46-101-149-61.nip.io`.

If anything below is unclear, write to me at **vedrankapetanovic@gmail.com**. I will reply.

## Who runs Doopla

Doopla is operated by Vedran Kapetanović, an individual developer based in Croatia. There is no company behind the app yet — this policy refers to "we" and "us" out of habit but in practice it's a one-person operation. When the app grows up and incorporates, this section will be updated.

## What we collect

We collect only the data we need to run the features users actually use. Concretely:

- **Account info.** Your name, username, email address, and password (hashed with bcrypt). If you sign in with Google or Apple, we receive a verified identifier (Google `sub` or Apple `sub`) and, on the first sign-in, your name and email — Apple users can also choose to share a private relay email instead of their real one.
- **Profile content.** Bio text and the avatar / cover photos you upload.
- **Location.** Your precise GPS coordinates are used to show nearby collectors. Coordinates are stored as a single point on the server and are never shared in raw form with other users — only the rounded distance ("3 km away") is shown to anyone else.
- **Sticker collection.** Which stickers you own and which are duplicates, so the matching algorithm can rank potential swaps.
- **Posts and messages.** The content of feed posts, chat messages, and the timestamps around them.
- **Follows, blocks, reports, and ratings.** The social graph and moderation events.
- **Push tokens.** A device-specific Expo push token so we can deliver new-message notifications. We do not store device names, IPs, or carrier info alongside it.
- **Diagnostic data.** Crash reports and unhandled exceptions, captured through Sentry. These are not linked to your account; we only see the stack trace, app version, and OS version.

We do not collect:

- Your contacts or address book
- Your browsing history outside the app
- Your photos beyond what you explicitly upload as avatar / cover
- Health, financial, or biometric data
- Anything for advertising — there are no ads in Doopla

## Why we collect it

| Data | Purpose |
|---|---|
| Account info, password | Authenticating you on subsequent sign-ins |
| Profile content | Showing your profile to other collectors |
| Location | Ranking nearby collectors in Discover |
| Sticker collection | Computing mutual-swap potential with other collectors |
| Posts, messages | Powering the feed and chat features |
| Follows, blocks, ratings | Social graph + reputation system |
| Reports | Moderating abuse, harassment, scams |
| Push tokens | Delivering chat notifications |
| Diagnostic data | Finding and fixing crashes |

Nothing here is used for profiling, advertising, or "monetisation". If that ever changes, this policy will be updated and you'll get an in-app notice.

## Who we share it with

The data lives on a server I rent from DigitalOcean (Frankfurt region). The only third parties who handle any of it are:

- **Apple and Google** — for Sign in with Apple and Sign in with Google, respectively. Their privacy policies cover that exchange. We verify the tokens they issue us on our server and do not pass any further data back to them.
- **Expo** — for the push notification relay. When a chat message arrives for you, the server sends your Expo push token and the notification body (sender name and message preview) to Expo's servers, which deliver it to APNs (Apple) or FCM (Google). Expo's policy is at https://expo.dev/privacy.
- **Sentry** — for crash reports. Sentry receives stack traces and app/OS version. We have configured the SDK to not attach personally identifiable information to events.
- **DigitalOcean** — the hosting provider for the database, files, and API.

We do not sell, rent, or trade user data. We do not have analytics SDKs, ad networks, or "marketing partners".

If we are ever served with a valid legal request that compels disclosure (a court order in our jurisdiction), we will comply but will try to notify the affected user first, unless the order forbids that.

## How long we keep it

- Account data is kept as long as your account exists.
- Chat messages and posts are kept for as long as the conversation / post exists. If the other person in a conversation deletes their account, their messages are anonymised but kept so your half of the conversation still makes sense.
- Push tokens that fail to deliver three times in a row are removed automatically.
- Diagnostic data in Sentry is kept for 30 days, then deleted by Sentry on a rolling window.
- Database backups are kept for 7 days and then deleted automatically by a nightly cron.

## Your choices and rights

You can, at any time:

- **See your data.** Open the app — your profile, your messages, your stickers, your activity is all visible there. If you want a machine-readable export, email me and I'll send you a JSON dump within 30 days.
- **Edit your data.** Settings → Edit profile lets you change name, username, bio, avatar, and discovery radius.
- **Stop sharing location.** Revoke the Location permission in iOS or Android system settings. The Discover feature will stop working for you but the rest of the app still works.
- **Stop receiving push notifications.** Settings → toggle Notifications, or revoke the permission system-wide.
- **Block another user.** Tap the more-options icon on their profile. They will not be able to message you and vice versa.
- **Report another user.** Same menu, "Report". Reports go to the moderation queue.
- **Delete your account.** Settings → Delete account. This triggers the deletion described in the next section.

If you live in the EU/EEA, UK, or California, you have additional rights under GDPR, UK-GDPR, and CCPA — including the right to ask us to delete your data, to object to certain processing, and to lodge a complaint with your data protection authority. To exercise any of these, email vedrankapetanovic@gmail.com from the address tied to your account. There is no charge for the first request in any 12-month window.

## Account deletion

When you delete your account, this is what actually happens on the server, in one database transaction:

1. Your avatar and cover photo files are deleted from storage.
2. Every API token issued to you is revoked.
3. Your name is replaced with "Deleted user".
4. Your username, email, password hash, Google ID, Apple ID, bio, location name, and push token are overwritten with nulls or random placeholders. The original values are not recoverable.
5. Your spatial location coordinates are cleared.
6. Your row is marked deleted (`deleted_at` set to the current timestamp) and `is_active` is set to false, so you cannot log back in.

We keep the row itself rather than `DROP`ping it, because other users have chat history and ratings that reference your user ID. Deleting the row would break their view of past conversations. None of the data left on that row identifies you — the row is a permanent anonymous stub.

If you want the row physically deleted too (rather than anonymised), email me and I'll do it manually within 30 days, subject to retention rules in the jurisdictions where I have data subjects.

## How we secure it

- All traffic between the app and the server is over HTTPS with a Let's Encrypt certificate.
- Passwords are hashed with bcrypt at cost factor 12. We never store them in plain text and there is no way for us to recover a forgotten password — only reset it.
- API access tokens expire 30 days after issue. Stale tokens are pruned daily.
- The Redis cache and queue server is password-protected and bound to localhost.
- The MySQL database is bound to localhost and is not reachable from the internet.
- The server gets unattended security updates from the Ubuntu repositories.
- Production database backups are encrypted at rest by the hosting provider.

No system is perfectly secure. If we ever discover a breach affecting your data we will notify you in-app and by email within 72 hours of discovery, as required under GDPR.

## Children

Doopla is intended for users aged 13 and over. We do not knowingly collect data from children under 13. If you believe a child under 13 has created an account, email me and the account will be removed.

In jurisdictions where the digital age of consent is higher (e.g. 16 in some EU member states), users below that age should only use the app with parental consent.

## International transfers

The Doopla server is in Frankfurt (EU). If you use the app from outside the EU, your data is processed in the EU. The third parties we share data with (Apple, Google, Expo, Sentry, DigitalOcean) may process data in the US under standard contractual clauses or equivalent.

## Changes to this policy

If we change anything that affects how your data is handled, the new policy will be published at the same URL, the "Last updated" date at the top will change, and you'll see a notice in the app the next time you open it. Continued use after the notice constitutes acceptance.

Substantive changes (e.g. adding analytics, sharing data with new third parties) will require a fresh consent step inside the app, not just a notice.

## Contact

Questions, requests, complaints — anything related to your data:

**vedrankapetanovic@gmail.com**

I usually reply within a few days. If you need a formal data subject access request under GDPR, put "GDPR DSAR" in the subject line and I'll prioritise it.
