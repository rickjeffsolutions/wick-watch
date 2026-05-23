# CHANGELOG

All notable changes to WickWatch Pro will be documented here.

---

## [2.4.1] - 2026-04-30

- Hotfixed a crash that happened when you imported a fragrance blend with a flash point under 55°C and had the IFRA Category 12 limit warnings turned on at the same time — not sure how this slipped through, sorry about that (#1337)
- Fixed the OSHA report export silently dropping the second supervisor signature field in certain configurations
- Performance improvements

---

## [2.4.0] - 2026-03-14

- Reworked the scent blend compliance engine to cross-reference IFRA 51st Amendment limits instead of the 49th — this was overdue and I know at least a few of you were flagging it manually as a workaround (#892)
- Added batch-level fire suppression certificate expiry tracking; WickWatch will now warn you 30 days out before a cert lapses so you're not scrambling before an audit
- The pour floor dashboard now shows flash point deltas inline when you swap out a fragrance oil in an active formulation, which honestly should have been there from the start
- Minor fixes

---

## [2.3.2] - 2026-01-09

- Patched an edge case where wax melt formulations with more than 12 distinct fragrance components would miscalculate the aggregate IFRA concentration cap — the math was wrong in a specific summation step, affects blends heavy on top notes (#441)
- Improved load times on the batch history screen when you've got more than a few thousand production runs logged

---

## [2.3.0] - 2025-08-22

- Overhauled the non-compliant blend flagging logic to handle co-mingled natural and synthetic fragrance materials separately before rolling up to the final compliance verdict — the old approach was too blunt and was generating false positives for some naturals-heavy blends
- Added one-click OSHA 300A summary export; it pulls incident data straight from your logged batch events and formats it correctly, no more copying things by hand into a spreadsheet
- Flash point lookup database updated to include roughly 200 additional raw fragrance materials sourced from supplier SDS sheets
- Performance improvements