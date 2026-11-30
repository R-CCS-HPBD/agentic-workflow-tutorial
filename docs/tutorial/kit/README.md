# Tutorial hand-off kit

Dated 2026-11-23 · R4 + UMRS tutorial, Parts 1–2 on the local stand-alone
stack (`./r4-local up`, `./r4-local check --tutorial`).

Use this kit to prepare attendees, test macOS and Windows 11 + WSL2, and
review the Japanese tutorial. The handbook (`../en/`, `../ja/`) and deck are
ready; these remaining tasks need people. Send the files yourself—nothing in
this folder is sent automatically.

## Choose the material for each role

| File | Audience | Purpose |
|---|---|---|
| [English pre-work email](prework-email.en.md) | Attendees (EN) | Announce the tutorial, explain machine requirements and pre-work, link to `00-prework.md`, and request the self-check results |
| [Japanese pre-work email](prework-email.ja.md) | Attendees (JA) | Provide the same announcement in natural, polite business Japanese rather than a line-by-line translation |
| [Tester runbook](tester-script.md) | Testers on macOS and Windows WSL2 | Time the pre-work, Lab 1.1, and Lab 2.2; check known platform caveats; capture failures |
| [Tester report template](tester-report-template.md) | Testers | Record and return the test results |
| [Japanese review checklist](ja-review-checklist.md) | Native Japanese reviewer | Review the agreed scope, terminology, language, and high-risk passages, then report findings |

## Fill the placeholders before sending

| Placeholder | Where | Fill with |
|---|---|---|
| `<REPO_URL>` | Both emails, tester runbook | Use `https://github.com/R-CCS-HPBD/r4` (the public export), without `.git` or a trailing slash. This works for both `git clone` and the emails' `/blob/main` links. Prework §2 shows the equivalent clone URL with `.git` |
| `<CONTACT>` | Both emails, tester runbook, report template, Japanese review checklist | The support channel or address |
| `<EVENT_NAME>`, `<EVENT_DATE>`, `<VENUE>` | Both emails | The event line, also shown on slide 1 of the deck |
| `<REPLY_BY>` | Both emails | The deadline for attendees to report a failure (suggested: T−5) |
| `<REPORT_BY>` | Tester runbook | The deadline for tester reports (suggested: T−17; at the latest T−10) |
| `<REVIEW_BY>` | Japanese review checklist | The review deadline |

Also replace the bracketed support lines under “Troubleshoot setup failures” in
`../en/00-prework.md` and 「セットアップで問題が起きたとき」 in
`../ja/00-prework.md` (`[support channel / e-mail — to be announced]` and
`[サポート窓口 / メールアドレス — 後日案内]`). The emails direct attendees to
that page.

## Follow the hand-off schedule

T is the event day. The facilitator guide asks for the announcement "about
two weeks ahead" (`../en/03-facilitator-guide.md`, "Before the session"); one
week is the floor.

| When | Who | Action |
|---|---|---|
| T−28 or earlier | Maintainer | Complete the preconditions below; send `ja-review-checklist.md` to the reviewer. Allow a week to review the Japanese pages, email, and deck notes |
| T−24 | Maintainer | Send `tester-script.md` and `tester-report-template.md` to at least one macOS (Apple silicon) tester and one Windows 11 + WSL2 tester |
| T−17 (target) | Testers | Complete and report the pre-work and Lab 1.1 (plus Lab 2.2) by `<REPORT_BY>` |
| T−17 to T−15 | Maintainer | Fold tester and reviewer findings into the handbook; publish the export attendees will clone |
| T−14 (floor: T−7) | Maintainer | Send `prework-email.en.md` or `prework-email.ja.md` |
| T−10 at the latest | Testers | Complete the last useful tester run. A later fix rarely reaches attendees before they install; send any fix as a short follow-up to the announcement |
| T−5 | Attendees | Report failures by `<REPLY_BY>` |
| T−3 | Maintainer | Triage the returned tables and prepare the offline mirror listed in the facilitator guide |
| T | Everyone | Run the 5-minute check in `00-prework.md` §4 |

For the 1.5-hour Hyogo lecture (2026-12-03 in the facilitator guide's
run-of-show table), the presenter demonstrates the labs live. Use the pre-work email for
courses where attendees run the labs on their own laptops. For that lecture,
T−10 is 2026-11-23.

## Complete the maintainer preconditions before T−24

These checks reflect the facilitator guide's "Before the session" list and the
code on 2026-11-23.

- [ ] **Give attendees the 2026-11-23 code.**
  `./r4-local check --tutorial`
  (`deploy/standalone/lib/tutorial_check.sh`) and the handbook's 7B prompts
  landed on 2026-11-23. An older public export responds to `check --tutorial`
  with a usage error. Before sending anything, confirm that the public export
  ran after that date.
- [ ] **Confirm the re-pinned stand-alone image.** This was done on
  2026-11-23 (umrs `cf437b53`, digest `sha256:257766…3b52` in
  `deploy/standalone/compose.yaml`). `00-prework.md` no longer tells attendees
  to expect the "predates umrs-docmodels" or "has no umrs.extensions entry
  points" warnings. If a tester sees either warning, they are running an old
  image; ask them to report it.
- [ ] **Fill the support line** in both the English and Japanese
  `00-prework.md` files.
- [ ] **Check the venue network connection to the ISC FDSN service.** The
  facilitator guide requires the `fetch_isc_picks.py` line to end with
  `25 stations within 2.5°; farthest JHT at 268 km`.

## Act on the returned reports

- **Attendee FAIL row:** In most cases, the row's DETAIL column names the fix
  (`deploy/standalone/lib/tutorial_check.sh`). For a `stack doctor` failure,
  also ask for `./r4-local doctor`.
- **Tester platform caveat:** Add it to `../en/00-prework.md` and
  `../ja/00-prework.md`. When a path has now run live, also update the "Not yet
  run live" list in `deploy/standalone/README.md`. Change the "best effort" row
  of `00-prework.md` §1 only after a fresh-machine run passes.
- **Reviewer findings:** Apply them to `../ja/*.md`. Edit deck notes in the
  `(EN, JA)` tuples of `../slides/slides_*.py`, then rebuild and check the deck:

  ```bash
  .venv/bin/python docs/tutorial/slides/build_tutorial_deck.py
  .venv/bin/python docs/tutorial/slides/check_deck.py
  ```
