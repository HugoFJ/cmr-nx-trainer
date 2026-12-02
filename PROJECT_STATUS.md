# CMR NX Trainer - project checkpoint
Updated: 2026-12-02

## Baseline
- Repository: HugoFJ/cmr-nx-trainer; branch main; application index.html.
- Verified prior HEAD: 5cf1ed6fa29a134fc50a9011ac3ecbc83478b999 (Enable eight guided whole-train journeys on the Main NX panel).
- Previous session reported local tests passing, but local build is not recovered and publication of later changes is unverified.
- Original local PROJECT_STATUS.md was not accessible; this is a reconstruction from prior decisions, not a verbatim copy.

## Outstanding work (verify against repository first)
1. Put training mode, panel and named exercise selectors plus routes-set count in top bar.
2. Put operating exercise instructions/status bar below panel; prevent vertical panel movement when selections or instructions change.
3. Use clockwise/anti-clockwise terminology, not north/south.
4. Exercise 4 must accept both CSJ-04 and CSJ-05 routes (main/slow alternatives). Verify other legitimate alternative routes.
5. Parcels bay exercise destination must be Buddleia New Siding, not the separate Parcels track; prior exercise 7 alternate approaches BUD-02/BUD-03 require revalidation against corrected destination.
6. Preserve existing working routes, panel artwork, controls and CRS exercises. Test changes before publication.

## Working rules
- GitHub is authoritative; inspect small targeted sections of source only.
- Do one checkpoint at a time; test and commit each verified change, update this file.
- Do not reload full JMRI XML files or dump full application source into chat.
- Do not claim local tests or deployment without verification.
- Next checkpoint: inspect current index.html layout and implement only top-bar/below-panel layout changes; leave route logic for separate checkpoint.
