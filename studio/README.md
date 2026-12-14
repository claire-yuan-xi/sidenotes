# Sidenotes · Sanity Studio

The Studio for project `jelfmjhs`, deployed at [debate-round-chat.sanity.studio](https://debate-round-chat.sanity.studio). See the [main README](../README.md) for the content model and workflow.

## Run it

```bash
npm ci
npm run dev       # http://localhost:3333
npm run typegen   # regenerate ../web/sanity.types.ts after schema changes
npm run deploy
```

## Customizations

| Path | What it does |
|---|---|
| `schemaTypes/` | `round`, `message`, `workflow` and `roundAccess` |
| `structure.ts` | Sidebar with one list per workflow state, built from the workflow document |
| `workflow/MoveRoundAction.tsx` | The **Move round** document action |
| `workflow/WorkflowStateInput.tsx` | Current state and allowed moves at the top of the form (live-edit documents hide custom actions in the ⋯ menu) |
| `workflow/WorkflowStateBadge.ts` | State badge on every round |
| `access/JoinCodePanel.tsx` | Shows a round's join code and makes a new one |
| `scripts/agent.ts` | The agent CLI (see below) |

## Agent CLI

```bash
npm run agent -- draft "Round 3 – Aff vs. Lincoln" "1AC,CX,1NC,CX,2AC"
npm run agent -- list
npm run agent -- move <roundId> <transitionId>
```

The agent acts as an `agent` actor, so it can't take person-only transitions like **Approve setup**.
