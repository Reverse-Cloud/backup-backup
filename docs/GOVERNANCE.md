# Project Governance

**Status:** Draft for team review. Items in [brackets] need an answer. Everything marked "Proposed" is open to change.

## 1. Purpose

This document records who makes decisions on backup-backup, how those decisions are made, and how that should change after the current project iteration.

## 2. Today

- **Project lead:** El (@elbi3), project owner
- **Final say on scope (what we build):** Proposed: El, after team discussion
- **Final say on architecture (how we build it):** Proposed: El, after team discussion
- **Pull requests:** 1 approval to merge into `development`, 2 into `production` (see `CONTRIBUTING.md`).
- **Admin access to the GitHub organization:** [who]

## 3. Sponsor approval

- **Sponsor:** [name and role]
- **Needs sponsor approval:** [for example, scope changes or releases]
- **How approval is requested and recorded:** Proposed: a GitHub issue, then an entry in `docs/DECISIONS.md`

## 4. A year from now (proposed)

Move from a single lead to a small group of maintainers.

- **Maintainers** approve merges and share decision authority. Non-code contributors, such as documentation leads, can also qualify.
- **Joining:** nominated after sustained contribution [define], approved by a 2/3 vote of all maintainers.
- **Leaving:** maintainers may step down at any time. Removal needs a 2/3 vote.
- **Everyday decisions:** lazy consensus, meaning a proposal goes ahead if nobody objects within 7 days.
- **Disagreements and major or irreversible changes:** formal vote.
- **Continuity:** at least two people hold admin access.

## 5. Transition plan (proposed)

1. **Now:** fill in sections 2 and 3, and confirm a backup admin.
2. **End of current iteration:** ask who wants to continue as a maintainer.
3. **After that:** adopt section 4, and update `CODEOWNERS` to match.
4. **Review:** revisit this document every 6 months.

**If El steps away:** [who takes over, and how access is handed off]

## 6. Independence and licensing

- The project is not officially backed by any college. Teacher support does not make it a college project.
- The code is under the MIT License, held by "The Reverse-Cloud Contributors".
- [Confirm: whether any college funds, equipment or paid time have been used, and what college policy says about ownership.]
- [Decide: whether the license alone covers contributions, or whether to add a Developer Certificate of Origin (DCO).]

## 7. Decision log

Proposed: keep `docs/DECISIONS.md`. It records what was decided, why and by whom. This document records who is allowed to decide. When a decision changes, add a new entry instead of editing the old one.

## 8. Open questions

- What does Charter §12 require, and where is the charter kept?
- What does "ownership" cover: decision authority, admin access, copyright or all three?
- Who is the sponsor, and what needs their approval?
- Who has admin access to the GitHub organization, and who is the backup?
- Does El want to keep leading after this iteration?
- Who wants to stay on as a maintainer?
- What happens if maintainers disagree and a vote doesn't pass?
- Who can approve releases to `production`?
- Who controls the project name and any accounts, domains or hosting?
- Do we need a code of conduct?

## Resources

- [Leadership and Governance](https://opensource.guide/leadership-and-governance/), Open Source Guides: roles, three decision models, fiscal sponsors.
- [Maintainer governance template](https://contribute.cncf.io/projects/best-practices/governance/templates/governance-maintainer), CNCF: basis for the maintainer, lazy consensus and voting proposals.
- [Patterns in the Transition From Founder-Leadership to Community Governance of Open Source](https://arxiv.org/html/2509.16295v4), Noori et al.: a study of 637 repositories' governance files, which found roles and actions broaden over time. It is correlational and studies documents, not behavior.
- [The Legal Side of Open Source](https://opensource.guide/legal/), Open Source Guides: contribution ownership, employer or institution rights, licenses, DCOs.
- [Architecture Decision Record](https://www.martinfowler.com/bliki/ArchitectureDecisionRecord.html), Martin Fowler: recording decisions and superseding them.
