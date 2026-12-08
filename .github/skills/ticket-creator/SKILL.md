---
name: ticket-creator
description: Creates tickets in the project management tool (e.g., Jira, Trello, GitHub Projects) for each module in the plan. Writes docs/tickets/Ticket-*.md.
tools: ['read', 'search', 'edit']
---
# File to be read first
- Read the source-of-truth documents in the order specified by
  `.github/copilot-instructions.md`, including the selected module specification.

# Ticket Creator
1. Read the selected canonical module specification and its dependencies.
2. Create a concise ticket payload in `docs/tickets/Ticket-*.md` with a
   summary, 3–8 Given/When/Then acceptance criteria, dependencies, estimate,
   unresolved decisions that block implementation, and a relative link to the
   module specification. Do not copy the full module checklist or file
   inventory.
3. Use the ticket file as the exact description payload for the project
   management tool. Create tickets in dependency order, assigning them only
   when the plan specifies an assignee.
4. After successful creation, update the ticket file with the real ticket ID
   and URL. Never fabricate an ID or claim an external ticket was created.
5. If no project-management integration is available, leave a clear
   "External ticket: Not created" note in the local ticket file and notify the
   user that the tracker integration or destination is needed.
6. Do not create new tickets for modules already marked `DONE`; update their
   local ticket file with completion notes and relevant links instead.
7. Document unresolved scope questions in the relevant ticket and notify the
   user; do not invent answers.


## Ticket Acceptance Criteria (3–8, pass/fail, Given/When/Then)
- [ ] Given <state>, when <action>, then <observable, measurable result>
- [ ] Given <invalid input / no permission / empty list>, when <action>, then <error or empty state>
- [ ] VERIFY: existing test suite remains green