<!-- openrabbit:review-template v1 -->
# Review rules for RESMP-DEV/ultratab

## What matters

- A change under `mac/` or `ios/` treats `lapis/` as a pinned submodule: change lapis in its own repository, then move the submodule.
- A change that reads lapis state uses only the files and gateway routes lapis publishes, never a private lapis path.
- A change to card state keeps the colour rule: red needs you, yellow could use a nudge, green is running and needs nothing; a pending request is always red.
- A change to key handling keeps a send at two Tabs on the same card, so a quick Tab during the slide cannot answer an unread card.

## Blocking

- A change that commits credentials, private transcripts, or machine identities (host names, addresses, account IDs, usernames in paths).
- A change that edits files under the `lapis/` submodule in this repository instead of moving the pinned submodule.
- A change that makes a card waiting on a permission request answerable from the overlay instead of lapis.

## Accepted

- Accepted: voice input is not built yet; typing is the answer path (`README.md`).
- Accepted: with Reduce Motion on, cards change without sliding and the dots do not pulse (`README.md`).

## Severity calibration

- **critical:** Credentials, a private transcript, or a machine identity committed, or a reply sent to the wrong agent.
- **high:** The lapis-only read boundary or the two-Tab send rule is broken.
- **medium:** A missing `ctest`, `unittest`, or `check_ultratab_ios.py` run for the changed surface.
- **low:** Clarity and maintainability with no behavioral defect.

## Verification

- `cmake --preset dev && cmake --build build/dev && ctest --preset dev` passes, with its exit code in the PR body.
- `uv run --no-project python -m unittest discover -s scripts/tests` passes.
- `uv run --no-project python scripts/check_ultratab_ios.py` passes in the headless simulator.

<!-- Tool settings live in .openrabbit.yaml under reviews.tools, never in this file. -->
