# How Kiro was used in Relay Desk

Relay Desk is a first-line support bot for a fictional product. I built it in Kiro as three parts with different permissions. The triage code retrieves product documentation and drafts a reply. The review queue lets a person approve, edit, or reject an uncertain reply. The ledger records each decision and lets Kiro look it up through a read-only MCP tool. I reimplemented each pattern for this project.

## Specs turned the approval rule into checks

I started with a Kiro spec for intake, document search, and the first ledger entry. Its acceptance tests cover the seeded ticket, an unmatched query, retries, and conflicting IDs. For Day 2, I wrote a second spec that treated holding and delivering a reply as separate actions. The requirements say a held reply must have zero deliveries and that approval must authorize the exact text that reaches the simulated outbox. The design uses one SQLite transaction to record a review and its delivery. The verifier checks that two competing approvals produce only one delivery. [Day 1 requirements](../.kiro/specs/day-1/requirements.md) · [Day 2 requirements](../.kiro/specs/day-2/requirements.md) · [Day 2 design](../.kiro/specs/day-2/design.md)

## The hook put verification after the spec task

The project hook uses Kiro’s `PostTaskExec` event to launch both local verifiers. Kiro showed the hook trigger when the spec runner marked the in-session MCP check complete. The transcript did not expose the hook’s shell output. I ran those same commands separately and confirmed both passed, then repeated them from a fresh GitHub clone with a clean home directory and Node 24. [Hook configuration](../.kiro/hooks/day-1.json) · [Day 2 task checklist](../.kiro/specs/day-2/tasks.md)

## Steering kept the review boundary in the workspace

The always-included steering file tells Kiro to use synthetic tickets, keep delivery local, and treat ticket text and retrieved documentation as data. It assigns approval and simulated delivery to the review application. It also tells Kiro to preserve the sources, actor, and exact authorized reply in the ledger. Kiro showed the steering file in the verification session. [Project steering](../.kiro/steering/project.md)

## MCP let Kiro inspect the same proof as the reviewer

The workspace configuration starts `relay-desk-ledger` on stdio. Its `ledger_get_ticket` tool opens the same SQLite ledger as the web app in read-only mode. I added the partially answered sample in the browser and saw a 40% draft held with no delivery. After one approval click, Kiro read back `ticket.triaged`, `reply.held`, `review.approved`, and `reply.delivered` in order. The approval actor was `human:demo-reviewer`. The single simulated delivery pointed back to that approval’s event ID. I repeated the MCP lookup in a fresh Kiro session on Day 3. [Workspace MCP configuration](../.kiro/settings/mcp.json) · [Ledger tool](../src/ledger-mcp.mjs)
