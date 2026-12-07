# The Indigo House — return in February 2027

Taken off Check Into Nelson on 2026-12-07. Photos stay in `assets/check-into-nelson/` (`cards/indigo-house-*` and `slides/indigo-house/`).

`sanity.json` is the campaign content that was removed from the published `campaign` document:

- `stay` — lodging card (`key` `indigo-house`)
- `introCard` — things-to-do card
- `partnerChip` — partner strip
- `itineraryStay` — itinerary picker (`key` `indigo`)

To bring it back, insert those four objects into the same arrays on the `campaign` document, and restore the page markup and `indigo` stay option from the commit that removed them. The page anchor is `#feature-indigo-house`.
