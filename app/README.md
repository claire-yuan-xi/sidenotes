# Sidenotes · Round Control

A React app built on the [Sanity App SDK](https://www.sanity.io/docs/app-sdk) that runs inside the Sanity dashboard. See the [main README](../README.md) for the whole project.

It shows:

- a live list of rounds and their workflow states
- the same workflow buttons as the Studio, acting as the signed-in person
- a timeline of every transition and who made it (agent or person)
- every message in a round, labeled by speech tab, updating live

## Run it

```bash
npm ci
npm run dev      # prints a Sanity Dashboard URL to open
npm run deploy
```

`sanity.cli.ts` holds the organization ID; `src/App.tsx` sets the project and dataset.

| Path | What it does |
|---|---|
| `src/RoundList.tsx` | Live list of rounds (`useDocuments`, `useDocumentProjection`) |
| `src/RoundDetail.tsx` | One round and its workflow history (`useDocument`) |
| `src/WorkflowControls.tsx` | Transition buttons (`useApplyDocumentActions` + `editDocument`) |
| `src/MessageFeed.tsx` | The round's messages by speech tab |
