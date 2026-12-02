# Hamilton — handoff

## Now (2026-12-02)

Parked until Thunder Bay is done. Nothing is running.

Conflation re-ran 2026-12-02 on the neighbourhood tiles (658/658 green,
OSM extract 2026-12-01): 173,301 civic candidates, 3.4% MATCH, 0.2%
MATCH_FAR, 96.4% MISSING; **4,653 review items OPEN**. State is in
`data/hamilton/tool.db`. Nothing uploaded; "APPROVED" is pipeline stage only.

## Next (2026-12-02)

1. Triage the review queue (`python run.py --city-dir ../hamilton-address-import`
   from the engine).
2. Decide `addr:city` (amalgamation leftovers: Dundas, Stoney Creek) and
   `addr:province` — engine `future-work/multi-city/TODO.md` §2.
3. Contact Kevo (2022 LODE infill) before anything visible.
4. Write the wiki proposal from Toronto's `IMPORT_PROPOSAL.mediawiki`, publish
   it, post on the forum, wait out the feedback window. None of this is done.
5. Engine `onboarding-queue.md` row still quotes the August baseline 2 numbers.
