# CMR NX Trainer - project checkpoint
Updated: 2026-12-02

## Baseline
- Repository: HugoFJ/cmr-nx-trainer; branch main; application index.html.
- Verified prior HEAD: 5cf1ed6fa29a134fc50a9011ac3ecbc83478b999 (Enable eight guided whole-train journeys on the Main NX panel).
- Previous session reported local tests passing, but local build is not recovered and publication of later changes is unverified.
- Original local PROJECT_STATUS.md was not accessible; this is a reconstruction from prior decisions, not a verbatim copy.

## Completed
- Layout and named exercise selector committed as d450e5a. GitHub Actions applied a small server-side patch to avoid the 5.8 MB HTML upload failure. Embedded data preservation, layout order and JavaScript syntax checks passed before commit. Browser testing and Pages deployment remain unverified.

- Main header correction: selectors and route count moved into the actual header; no change to script or panel data. Static structure validated. Live deployment and visual verification pending.

- Header action buttons bottom-aligned with selectors and given matching control heights. CSS-only change; browser verification pending.

## Outstanding work (verify against repository first)
1. Browser-test layout, exercise selection, panel stability and Pages deployment.
3. Use clockwise/anti-clockwise terminology, not north/south.
4. Exercise 4 must accept both CSJ-04 and CSJ-05 routes (main/slow alternatives). Verify other legitimate alternative routes.
5. Parcels bay exercise destination must be Buddleia New Siding, not the separate Parcels track; prior exercise 7 alternate approaches BUD-02/BUD-03 require revalidation against corrected destination.
6. Preserve existing working routes, panel artwork, controls and CRS exercises. Test changes before publication.

## Working rules
- GitHub is authoritative; inspect small targeted sections of source only.
- Do one checkpoint at a time; test and commit each verified change, update this file.
- Do not reload full JMRI XML files or dump full application source into chat.
- Do not claim local tests or deployment without verification.
- Next checkpoint: browser-test published layout; then address direction terminology and route alternatives separately.
