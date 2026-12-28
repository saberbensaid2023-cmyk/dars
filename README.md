# DARS

**DARS — كل تجربة تعلّمنا درساً.**

A mobile-first, Arabic-first consumer-experience platform prototype for Tunisia, with French and Spanish interface options.

## Current state

- `index.html` is the current static landing-page prototype.
- Arabic is the default language (RTL); French and Spanish are available from the language selector.
- The experience form is a local preview only. It does not submit, store, or publish reports.
- No seller ratings, public complaints, accounts, or evidence uploads are live yet.
- Reports must not be published as facts without review, supporting context, and a fair right of reply for the seller.

## Render Static Site settings

- Branch: `main`
- Root directory: leave empty
- Build command: leave empty
- Publish directory: `.`
- Environment variables: none required for this static prototype

## SEO files

- `robots.txt` allows public crawling and points to `sitemap.xml`.
- `sitemap.xml` currently lists the homepage only.

## Next implementation stages

1. Review and improve the landing page on mobile and desktop.
2. Add clear community rules, privacy information, and a contact/reporting route.
3. Design secure accounts and a moderated report workflow before collecting real evidence.
4. Add seller response and appeal flows with audit history.
5. Add search only after verified business/report data exists.

Do not collect sensitive personal data or identity documents in this prototype.
