## 2026-10-01

### Changes to existing attractions
- **Run limitation**: web fetches to operator sites are blocked by the sandbox egress proxy, and search snippets did not literally state current figures, so no price or hours change could be confirmed. Leave all page values as they are.
- **Polokwane Game Reserve**: could not confirm current entry price. A search summary suggested the Limpopo Wildlife Resorts rates page (https://www.lwr.gov.za/RatesAndFees) may list a different per-adult fee plus a per-vehicle fee than the page's "approx. R50 per adult / R30 per child"; a human should check that page directly.
- Other attractions (Bakone Malapa, Hugh Exton Photographic Museum, Meropa Casino, Polokwane Golf Club, The Ranch Golf Course, Magoebaskloof & Debengeni Falls): could not confirm; leave as is.

### Closures and notices
- None found.

### Suggested new attractions
- None this run (could not verify any with 2 sources).

### Tooling note
- `scripts/routines/next.mjs` reads `src/site-content/tourism.ts`, which does not exist; Polokwane's content is `src/site-content/polokwane/tourism.ts` (different structure), so the work packet's `currentPicks` was empty. Attractions were taken from that file instead.

## 2026-11-01

### Changes to existing attractions
- **Run limitation**: operator sites are still blocked by the sandbox egress proxy (SANParks returned 403), and search snippets did not literally state current operator figures, so no price or hours change could be confirmed. Leave all page values as they are.
- **Mapungubwe National Park**: could not confirm. The page shows "R120 conservation fee", but search results suggest SANParks lists per-person rates well below and above that by visitor type (SA resident, SADC, international), so the single figure may be misleading. A human should check the SANParks tariff PDF https://www.sanparks.org/wp-content/uploads/2026/02/daily_conservation_fees_2026_27.pdf directly.
- **Polokwane Game Reserve**: could not confirm current entry price; third-party guides report about R50 adult / R30 child and conflicting hours (06:00-18:00 vs 07:00-16:30). Page shows R60 per adult. Human to check https://www.lwr.gov.za/RatesAndFees.
- **Bakone Malapa Open-Air Museum**: could not confirm the entry fee (none stated in results). Third-party listings give Mon-Fri 08:00-15:30 or 16:00 with weekends by arrangement; leave as is.
- Other attractions (Modjadji Cycad Reserve, Peter Mokaba Stadium, Tzaneen & the Magoebaskloof, Hugh Exton Photographic Museum, Meropa Casino, Polokwane Golf Club, The Ranch Golf Course): could not confirm; leave as is.

### Closures and notices
- None found.

### Suggested new attractions
- None this run (could not verify any with 2 sources).

## 2026-12-01

### Changes to existing attractions
- **Run limitation**: operator sites are still unreachable from the sandbox (lwr.gov.za returned 503) and search results gave no operator-stated figures, so no price or hours change could be confirmed. Leave all page values as they are.
- **Polokwane Game Reserve**: could not confirm. A third-party listing (https://www.tourtravelworld.com/south-africa/limpopo/polokwane-game-reserve.htm) gives R50 adult / R30 under-12 / R40 senior and 06:00-18:00 daily, against R60 shown on the page; it is not the operator, so no change is proposed. A human should check https://www.lwr.gov.za/RatesAndFees.
- **Mapungubwe National Park**: could not confirm; the single R120 figure may not reflect per-visitor-type SANParks rates. Check https://www.sanparks.org/wp-content/uploads/2026/02/daily_conservation_fees_2026_27.pdf.
- Other attractions (Bakone Malapa, Modjadji Cycad Reserve, Peter Mokaba Stadium, Tzaneen & the Magoebaskloof, Hugh Exton Photographic Museum, Meropa Casino, Polokwane Golf Club, The Ranch Golf Course): could not confirm; leave as is.

### Closures and notices
- None found.

### Suggested new attractions
- None this run (could not verify any with 2 sources).

## 2027-01-01

### Changes to existing attractions
- **Run limitation**: operator sites are still blocked by the sandbox egress proxy (SANParks returned 403) and no search result carried an operator's own Polokwane figure, so no price or hours change is confirmed. Leave all page values as they are.
- **Mapungubwe National Park**: a search summary of the SANParks 2026/27 fee schedule (valid 1 Nov 2026 to 31 Oct 2027) read the park's row as R76 adult / R38 child for South African residents, R158 / R78 for SADC nationals and R358 / R179 for other nationalities. The column labels were inferred, not read directly, so no change is proposed; the page's single "R120 conservation fee" matches none of these and likely needs to become a per-visitor-type figure. A human should check https://www.sanparks.org/wp-content/uploads/2026/02/daily_conservation_fees_2026_27.pdf.
- **Polokwane Game Reserve**: could not confirm. The only figure found is a third-party listing (https://www.tourtravelworld.com/south-africa/limpopo/polokwane-game-reserve.htm) giving R50 adult / R30 under-12 and 06:00-18:00 daily, undated, against R60 shown on the page. No change proposed; a human should check https://www.lwr.gov.za/RatesAndFees.
- Other attractions (Bakone Malapa, Modjadji Cycad Reserve, Peter Mokaba Stadium, Tzaneen & the Magoebaskloof, Hugh Exton Photographic Museum, Meropa Casino, Polokwane Golf Club, The Ranch Golf Course): could not confirm; leave as is.

### Closures and notices
- None found.

### Suggested new attractions
- None this run (could not verify any with 2 sources).
