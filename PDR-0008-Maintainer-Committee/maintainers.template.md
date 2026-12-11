# [Project name] Maintainer Committee

This document sets out how the [Project name] Maintainer Committee shares work, makes decisions and keeps the project running when people are unavailable or leave.

> **Using this template:** Replace the bracketed fields with project details. The voting rules below are proposed defaults for ordinary decisions, not PRAGMA-wide requirements. Submit the completed committee regulations to the PRAGMA Administrative Board for approval. This template does not itself grant approval.

## Current committee

| Maintainer | Project account | Role |
| --- | --- | --- |
| [Name] | [Profile or handle] | Lead maintainer |
| [Name] | [Profile or handle] | Maintainer and backup |
| [Name] | [Profile or handle] | Maintainer |

## Sharing the work

- **Lead maintainer:** Coordinate priorities, decisions, releases, security response and reporting. The lead does not own all technical work.
- **Backup:** Cover coordination and urgent handoffs when the lead is unavailable.
- **All maintainers:** Share code review, testing, documentation, issue triage and contributor support. Assign an owner when an issue needs follow-through.

Flag absences or capacity limits early and hand over urgent work. These roles do not create fixed hours, guaranteed response times or a funding commitment. 

Submit quarterly reports to the [PRAGMA Board repository](https://github.com/pragma-org/board) **at least five days before quarter-end**, as required by [Article 29 of the PRAGMA Statutes](https://pragma.io/statutes/#article-29--reports) and [PDR 6](https://github.com/pragma-org/PDRs/tree/main/PDR-0006-Project-Reporting).

## Releases and security

Follow [project contribution and release instructions]. The lead or backup coordinates release readiness. A maintainer with the required permissions runs the release and verifies the published artifacts and notes.

Report suspected vulnerabilities through [private security reporting channel]. Do not file them in public issues. Share sensitive details only with those needed to respond. 

## Decisions and records

The committee organizes its work within the [PRAGMA Statutes](https://pragma.builders/statutes/) and applicable PRAGMA rules. Article 5(2) requires Administrative Board approval of the regulations defining the committee’s organization, responsibilities and authority. 

[PDR 8](https://github.com/pragma-org/PDRs/blob/main/PDR-0008-Maintainer-Committee/README.md) assigns the lead responsibility for submitting the initial regulations.

For ordinary decisions:

1. Share the proposal and reasons where all maintainers can see them. Seek consensus and set a response deadline.
2. If a vote is needed, quorum is participation by at least half of eligible maintainers, rounded up. A proposal passes if yes votes outnumber no votes. A recorded abstention counts toward participation but not as a yes or no; silence does not count as participation.
3. If yes and no votes are tied, the lead may cast the deciding vote if eligible. If the lead is not eligible or does not break the tie, the proposal does not pass.
4. Record the decision and any next step at [committee decision log]. Keep confidential matters in a restricted record.

These ordinary rules do not apply to removals. The initial roster and selection of later leads follow Article 27(1) and PDR 8.

## Collaboration and expected behavior

Invite input before making decisions that affect the project. Listen to differing views, explain decisions and give specific feedback about the work. Use the committee’s decision process when agreement is not possible.

The committee can address routine working issues directly. It can clarify expectations, reset an unproductive discussion or ask an uninvolved maintainer to facilitate if everyone involved agrees. Anyone can report possible Code of Conduct violations directly through [PDR 10](https://github.com/pragma-org/PDRs/blob/main/PDR-0010-Incident-Resolution/README.md) without first trying informal resolution. Formal investigation and remedies under that process remain with the Board.

## Membership and continuity

1. **Propose.** A maintainer may nominate a willing contributor, describing their contributions. A removal proposal must give reasons. A voluntary resignation needs no vote; record the effective date and arrange a handoff. Any current maintainer may submit a proposal for maintainer review and vote.
2. **Notify and hear.** For admission, share the nomination with all maintainers, set a voting deadline and use the ordinary voting rules. 
 * For removal, give written notice and reasons to the affected member and with the committee. Allow at least seven calendar days for response before voting. Announce both deadlines and hold a recorded vote for up to three calendar days. The vote may close once the required yes votes are recorded; this does not shorten the appeal period.
3. **Check removal eligibility.** Determine who can vote under [PDR 8](https://raw.githubusercontent.com/pragma-org/PDRs/refs/heads/main/PDR-0008-Maintainer-Committee/README.md). The person facing removal and anyone required to recuse are not eligible. If fewer than three members are eligible, refer the matter to the Administrative Board instead of holding a committee vote.
4. **Count removal votes.** Removing the lead requires every eligible voter to vote yes. Removing another member requires yes votes from at least two thirds of all eligible members. Nonresponses do not count as yes votes or reduce the number of yes votes required. There is no casting vote.
5. **Implement and record:** Record the proposal, eligible-voter count, tally, decision and effective date. For admission, confirm acceptance, update the roster, name an onboarding contact and introduce review, release, security and reporting procedures. For removal and operating in accordance with [PDR 8](https://raw.githubusercontent.com/pragma-org/PDRs/refs/heads/main/PDR-0008-Maintainer-Committee/README.md), notify the member and the Board of the committee’s decision and when it will take effect. Tell the member how to appeal to the Board within 14 days of receiving notice. Arrange the handoff of open work and responsibilities for releases and security. The Board records the decision at its next meeting.
   - **During the appeal window:** The committee may remove any administrator rights as an interim measure under PDR 8. Coordinate with the authorized account owners, including the appropriate GA infrastructure contacts for GA-managed systems. This includes any administrative access: ie. code hosting, publishing, websites and DNS, communications and shared credentials.
   - **When removal takes effect:** If no appeal is filed, update the roster and coordinate revocation of any remaining access when the appeal period ends. If appealed, follow the Board’s decision.  

Keep personnel and security details in the restricted record. If a public update is needed, publish only the outcome and information contributors need to continue their work.
