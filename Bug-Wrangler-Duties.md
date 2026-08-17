## How to handle new issues

The wrangling should ensure that all incoming issues are looked at and properly triaged and the reporter gets to know whether their issue is going to be handled by the team or whether we depend on the broader community to resolve the issue. No issues should stay open for an indefinite period of time.

## Duty Roster

* Rotation Period: Every week  
* Why: Engineers are rotated regularly to ensure fresh perspectives and prevent burnout.  
* When is the next wrangler assigned: On Thursday on one of the stand ups depending on who is the assignee.  
* When the role starts and ends: From Monday wrangling meeting to the next Monday wrangling meeting _(As the Monday wrangling meeting is on Monday morning UTC, there can be leftover issues from the weekend to be wrangled by the new wrangler.)_

## Responsibilities

The responsibility is purely a triage of newly incoming issues in the openssl/openssl repository:

* Closing obvious spam or invalid issues  
* Triaging the type of the issue with the *triaged:* label  
* Triaging the initial priority of the issue for the team with the *help wanted* label  
* Contact (tag) an engineer if the issue appears to be urgent (i.e., a recent regression)  and it is clear who should be informed.

The Bug Wranglers look at every issue newly opened on or after the wrangling meeting they started their role. It is their responsibility to assign the *triaged* label and possibly the *help wanted* label on each new issue.

## Non-responsibilities

The Bug Wrangler **should not try** to do any of the following activities:

* Fixing the issue outright regardless of how simple the patch would be  
* Assigning the issue to a developer directly (except for obviously urgent regressions)  
* Investigating a bug report besides simple checking (by code inspection) which branches it possibly applies to

## Triage process in detail

- The Bug Wrangler **closes** the obvious spam or nonsensical issues. Optionally, you may include some warning or guidance to the poster in the closure message if appropriate. In the case of obviously offensive or advertising content, or in the case of repeat offenders, consider blocking the user by asking the admins or directors.  
- The Bug Wrangler **converts** questions about OpenSSL usage or building into GitHub Discussion entries in the "Q & A" Category. Do not use the *triaged: question* label, it is there only for historic purposes.  
- Other issues should be categorised into one of:  
  - **Bug** – The issue is reporting a bug in OpenSSL code.  
  - **Cleanup** – The issue deals with cleanup of comments/docs (i.e., reformatting a comment or other code, a minor typo fix not requiring code to be altered functionally, etc.).  
  - **Design** – The issue deals with a design document according to the [Design Process Policy](https://openssl-library.org/policies/technical/design-process/).  
  - **Documentation** – The issue reports problems or enhancements of the documentation.  
  - **Feature** – The issue requests or suggests a new feature or enhancement.  
  - **Performance** – The issue is related to performance.  
  - **Refactor** – The issues proposes or discusses code refactoring.  
  - **Test** – The issue is purely about a problem in a test or a missing coverage.

Each issue when opened will typically have an *issue: xxx* label automatically applied to it when the issue was created (depending on which issue template the original poster used when creating the issue). In some cases there may be no label at all if the user chose to open a "blank" issue. This label can be used as a "hint" as to the content contained within the issue according to the original poster. However these are often wrong, so treat them with caution. The Bug Wrangler **removes** the *issue: xxx* label and **replaces** it with an appropriate *triaged: xxx* label from one of the categories above. Exceptionally there might be multiple *triaged: xxx* labels applied.

If the issue describes a bug that is newly introduced compared to a previous version then the Bug Wrangler **applies** the *severity: regression* label.

For issues that are invalid or unwanted (i.e., RFEs for features that we do not want), the Bug Wrangler **applies** an appropriate *resolved: xxx* label. The Wrangler **adds** a comment with reasoning for applying the label.  If it is really obvious such an issue can **be closed** immediately, otherwise it will be closed at the Wrangling Meeting after a review.

For issues that the Wrangler considers to be unlikely a priority for the team the Bug Wrangler **applies** the *help wanted* label. If the resolution is likely to be very simple and easily understood by newcomers to the project then additionally the *good first issue* label should be **applied**. When adding the *help wanted* label, **add** the following comment:

*Please note we are looking for community help implementing this issue. Please comment if you are interested in fixing the bug/implementing the feature or if you have reasons why this bug or feature is important enough so we should consider it with higher priority than other requests. The issue will be closed after 1 year otherwise.*

Where the report is clearly related to a specific branch and the issue is unlikely to apply to all current branches, the relevant *branch: xxx* labels should be **applied**.

If it is obvious that the issue is missing information that is necessary for fixing the issue or implementing the feature, the Bug Wrangler **asks** the reporter for providing the missing information and **applies** the *waiting-for: contributor response* label. The Bug Wrangler **reviews** all the issues (not PRs) with this label periodically and **closes** those where there was no response in a week. The Bug Wrangler **clears** the label and **processes** the issues where the information was provided by the reporter appropriately. There should be no issues with the *waiting-for: contributor* label opened for an extended period of time.

If it is clear that the issue requires urgent attention of the team, the Bug Wrangler **brings up** the issue at the nearest engineering stand up meeting and applies the *severity: important* label. If the issue could be possibly assessed as a security issue, the Wrangler **notifies** the SRT team by sending an e-mail to openssl-security@openssl.org.

All the issues for which the Bug Wrangler does **not** assign the *help wanted* label must be **added** to the Development Board with the *Wrangling* state.

[List of issues to be still wrangled](https://github.com/openssl/openssl/issues?q=is%3Aissue%20state%3Aopen%20-label%3A%22help%20wanted%22%20no%3Aproject%20created%3A%3E2026-07-01)

## Wrangling Meeting

The Wrangling Meeting is a place where all the issues that the Bug Wrangler added to the Development Board are briefly reviewed and properly assigned to the development team backlog.

### Attendees

* The [current Bug Wrangler](https://github.com/openssl/project/issues/902) whose duty ends at the meeting  
* The next Bug Wrangler whose duty starts at the meeting  
* The Engineering Manager from the Corporation and/or additional people from the Corporation as designated by the respective manager  
* The Engineering Manager (CTO) from the Foundation and/or additional people from the Foundation as designated by the respective manager

### Responsibilities

* To **finish the triage** of the issues where the Bug Wrangler was not able to finish the triage on their own.  
* To **review the new issues** to be handled by the team and assign the priority on the Backlog  
* To **ensure** that the Backlog is kept at **manageable** size by **removing** low priority issues from the backlog and **assigning** the *help wanted* label to them  
* Tuning the process to achieve expected KPIs.

## Time periods

This is a summary of the time periods applicable to issues.

* Maximum period of initial response to a new issue – 1 week  
* Closure of an issue with *waiting for: reporter* – 1 week (with possible exceptions, if the reporter indicates in a comment that they won’t be able to respond in a week)  
* Service of an individual wrangler – 1 week  
* Closure of an issue with *help wanted* without any activity that would warrant extending the period – 1 year