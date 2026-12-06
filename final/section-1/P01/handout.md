# P01: Student Profiles and Internship Interests (S1-Team 1)

**Team:** Nurtore Arynuruly (Project Manager and Scrum Master), Temiko Machavariani (tech lead and integrator), Mohamed Hamdan Abdelhalim Farag (backup integrator, data dictionary), Anel Murat (Product Owner liaison, acceptance), Mohamed Soua (QA and tests, presenter), Ananthicha Vimalkumar (UI owner)

**Objective:** One reviewed student profile that every other team can trust. Students say what they can do and what they want, a coordinator reviews it, and other teams receive only the reviewed version.

**Hand-off:** P01 is step 1 of the student journey. Only the reviewed version leaves P01, as a p01-profile/1 row in the class database's format: P05's matching reads it unchanged (0 differences in 14 fields), and the export is ready for P04's applications. P01 reads the 44 shared skills, profile versions and P06's evidence reviews from Team 5's class database; edits to the demo students stay in the browser, because the database protects them.

## Key user stories

**US1.** As a student, I want to see the coordinator's comment and answer it in a new version, so that my profile gets reviewed and the old version stays as it was.  
Acceptance criteria:
- The coordinator's comment and the profile's status show on /p01/profile.
- A revision is a new version. Submitted and reviewed versions never change.
- Missing fields and impossible dates block submission, with a message beside the field; the draft is kept.
- The profile assistant only proposes changes to the draft. Nothing changes until the student applies it.
Status: done, live.

**US2.** As a coordinator, I want to ask for clarification or mark a version reviewed, so that only a checked profile reaches other teams.  
Acceptance criteria:
- /p01/coordinator shows what changed since the last version. Asking for clarification needs a comment.
- A page that is out of date is refused and shown the new state.
- Only a reviewed version is handed off, in the class database's own format (contract p01-profile/1).
- Check: versions 2 and 3 of COOP-B001 match the class database, 0 differences in 14 fields.
Status: done, live.

**US3.** As a coordinator, I want to accept a skill only when P06 found the evidence demonstrated, so that other teams can trust the skills they read.  
Acceptance criteria:
- Accept shows only for evidence that P06 found demonstrated and that belongs to the student being reviewed.
- Pending, revision-requested or another student's evidence shows the reason instead of a button, and the skill stays self-declared.
- Accepting records the reviewer, the date and the original evidence ID, and the skill becomes reviewed in a new version.
Status: done, live (Accept rule updated in PR #25, 6 Dec).

## Impediment and mitigation

| Field | Detail |
|---|---|
| ID | IMP-P01-01: P05 could not read P01's skills (Sprint 2, resolved in Sprint 3) |
| Description | Our app had its own 14 skill IDs and four sample profiles; the class database has 44 skills and versioned profiles. |
| Impact | Matching ran on sample data only, and integration testing was delayed. |
| Owner | Team 1 and Team 5 product engineers. |
| Resolution | One contract, p01-profile/1, in the database's own field names. Skills are read live, and P05's engine reads our versions in a test: 0 differences in 14 fields. |
| Escalation | Scrum of Scrums, 17 Nov. On 23 Nov Teams 1, 3 and 5 agreed to use Team 5's database. Resolved 24 Nov. |
| Retrospective | Agree interfaces and the shared database in week one. Keep decisions in one pinned place. Test the screen, not only the rules. |

## Links

- Live app (P01): https://ipp-coop-preview.noel-clara.workers.dev/p01/profile and /p01/coordinator
- Code: github.com/ipp-coop-2026/ipp-coop (P01 module: pull requests #12 and #25)
