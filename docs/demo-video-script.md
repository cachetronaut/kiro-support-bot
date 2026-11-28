# Relay Desk demo video script

Aim for a 2:20 edit. Keep the full cut under 3:00. Read the block quotes as narration.

## Before recording

- In the project root, run `node src/server.mjs` and open `http://127.0.0.1:4173`. Start with the **Partially answered question** sample selected. Create a fresh ticket on camera.
- Open a fresh Kiro session for that same workspace. Confirm `relay-desk-ledger` shows **Connected (1 tool)**. The app and Kiro use the default ledger for this checkout.
- Capture the browser and Kiro panels so the account menu, home path, other projects, and notifications stay outside the frame. Use **Cachetronaut** on the title or credits.

## 0:00–0:17 | Show the review queue

Start on the app with the **Local simulation** label visible.

> I’m Cachetronaut. Relay Desk is a first-line support bot. It drafts replies from product documentation and holds a reply when the docs can’t answer the whole question. The demo uses synthetic tickets and a simulated outbox.

## 0:17–0:53 | Show the hold

Click **Add sample ticket**. Point to the archived-comments question, the **Workspace export** source, the 40% score, and **Held for review**. Pause on **Delivery blocked until a reviewer approves**. Show the ledger with only `ticket.triaged` and `reply.held`.

> This person asks how to export a workspace and whether the export keeps comments from archived boards. The manual explains the download. It doesn’t answer the comments question. The bot scores the match at forty percent and holds the draft. Here’s the ledger. It records the triage and the hold. Nothing has gone to the outbox.

## 0:53–1:23 | Approve and check the answer

Click **Approve reply** once. Show **Delivered (simulated)**, the delivered text, and the two new ledger rows. Keep the selected ticket visible.

> I can edit or reject this reply. For this run I’ll approve it as written. The ledger adds the approval under the demo reviewer and records one simulated delivery of that exact reply.

## 1:23–2:04 | Read the same ticket in Kiro

Copy the ticket ID and paste the prompt below into Kiro. Replace `TICKET_ID` with the visible ID from this run. Allow that read once if Kiro asks. Trim the wait in editing. Keep the ID and the returned events visible so the two screens can be matched.

```text
Use only the ledger_get_ticket tool on relay-desk-ledger for TICKET_ID. Return the event names in order, the approval actor, and the number of simulated deliveries. Do not run commands or edit files.
```

Read this narration over the result.

> Kiro can read the ledger through MCP. Here’s the same ticket, with the four events in order. The reviewer approved it, and the outbox recorded one delivery. The MCP tool can only read that record.

## 2:04–2:20 | Close on the proof

Hold on the Kiro result or return to the browser ledger with the approval and delivery rows visible.

> That’s the Frankenstein build. The bot drafts from the docs, the review queue controls uncertain replies, and the ledger shows who made the call.
