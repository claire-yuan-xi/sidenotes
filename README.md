# Sidenotes

**Lightweight messaging in a small floating window, so you can stay in the conversation without leaving what you're doing.**

Live at **[sidenotes.tech](https://sidenotes.tech)** · Built for the [dev.to Sanity Challenge](https://dev.to/challenges/sanity-2026-09-16) (Path Two: Vibe-Code Something Strange)

<p align="center">
  <img src="docs/screenshots/03-floating-chat-size.png" alt="The Sidenotes chat at pop-out size, with a stopwatch running and an unread dot on the 1AC tab" width="360">
</p>

Sidenotes started as a chat for debate partners. During a round, one partner is flowing in one tab while the other reads evidence in another, and passing notes on paper is slow when speeches are written and given on laptops. Sidenotes puts a small chat window **on top of every other window**, so you can read what your partner just sent without switching tabs.

---

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Repository layout](#repository-layout)
- [Content model](#content-model)
- [The workflow](#the-workflow)
- [Join codes on a public dataset](#join-codes-on-a-public-dataset)
- [Running locally](#running-locally)
- [Agent CLI](#agent-cli)
- [Deploying](#deploying)
- [Known limitations](#known-limitations)
- [Tech stack](#tech-stack)

---

## Features

The interface is kept small on purpose. It has three features:

| Feature | What it does |
|---|---|
| **Chat with speech tabs** | Messages belong to a speech (Constructive, CX, 1NC…), so a note about the constructive stays with the constructive. Tabs with unread messages from your partner get a red dot. |
| **Stopwatch** | Sits in the header for timing speeches. It keeps running when you pop the chat in and out. |
| **Pop out** | One click opens the chat in an always-on-top window using Chrome's [Document Picture-in-Picture API](https://developer.chrome.com/docs/web-platform/document-picture-in-picture). |

Everything else lives in the content model, not the UI:

- **The round's life is a workflow stored as data**: Draft → Ready → In round → Finished. An AI agent can draft a round, but only a person can approve it. Chat only opens in states the workflow marks `chatOpen`.
- **Each round has a private join code**, so strangers can't post even though the dataset is public.
- **Round Control** is an App SDK app that shows every round, its workflow history and its messages in real time.

<p align="center">
  <img src="docs/screenshots/05-speech-tab.png" alt="The 1AC tab showing a partner's note about the plan text" width="600">
</p>

## How it works

```
┌──────────────────────┐     server actions      ┌──────────────────┐
│  web/  (Next.js 16)  │ ──(write token, server)─▶│                  │
│  chat + pop-out      │                          │  Sanity Content  │
│                      │ ◀── client.listen() ──── │  Lake            │
└──────────────────────┘     live updates         │  project jelfmjhs│
                                                  │  dataset         │
┌──────────────────────┐                          │  production      │
│  studio/  (Studio v6)│ ◀──────────────────────▶ │                  │
├──────────────────────┤                          │                  │
│  app/  (App SDK)     │ ◀──────────────────────▶ │                  │
├──────────────────────┤                          │                  │
│  scripts/agent.ts    │ ◀──────────────────────▶ │                  │
└──────────┬───────────┘                          └──────────────────┘
           │ all three use
           ▼
   shared/workflow.ts  +  shared/joinCode.ts
```

- **Reads and live updates.** The browser subscribes with `client.listen()`. Any change to the round, its messages or the workflow document triggers a refetch, so the chat opens and closes without a reload.
- **Writes** go through Next.js server actions using a server-only token. The token never reaches the browser.
- **Pop-out.** `documentPictureInPicture.requestWindow()` opens the window, the page's styles are copied into it, and the chat renders there through a React portal. State lives in the parent component, so the stopwatch and any half-typed message survive popping in and out.

## Repository layout

Each part has its own README with more detail:

| Folder | What's in it |
|---|---|
| [`web/`](web) | Next.js 16 chat: rounds list, join screen, chat panel, pop-out window, stopwatch, live updates, server actions and join code checks |
| [`studio/`](studio) | Sanity Studio: schemas, a sidebar built from the workflow, the **Move round** action, in-form workflow buttons, the join code panel, and the agent CLI (`scripts/agent.ts`) |
| [`app/`](app) | **Round Control**, an App SDK app that runs in the Sanity dashboard |
| [`shared/`](shared) | The workflow engine and join code helpers used by the Studio, the app and the agent |
| [`docs/screenshots/`](docs/screenshots) | Screenshots used in this README |

Key files:

- `shared/workflow.ts`: turns "take transition X as actor Y" into a patch, or a readable refusal
- `web/src/components/RoundRoom.tsx` and `ChatPanel.tsx`: the chat, tabs and pop-out
- `web/src/app/rounds/[id]/actions.ts`: server actions for joining and sending
- `web/src/lib/round-access.ts`: join code checks and the httpOnly cookie
- `studio/workflow/`: Move round action, state badge and in-form workflow input
- `studio/access/JoinCodePanel.tsx`: shows and regenerates a round's code

## Content model

| Type | Shape | Why |
|---|---|---|
| `round` | Live-edit. Title, speech tabs (`{_key, name}`), `workflowState`, `workflowHistory` | Chat, the workflow and the agent all change it live; drafts would only get in the way. |
| `message` | Live-edit. Reference to its round, `speechKey`, author, body, `sentAt` | Its own document instead of an array on the round, so two people typing never fight over one document and listeners only move small messages. |
| `workflow` | Singleton `workflow-round`: states (each with `chatOpen`), `initialState`, transitions with allowed actors | The process itself is content. Adding a state in the Studio adds a sidebar list. |
| `roundAccess` | Private `roundAccess.<roundId>` document holding the join code | Not readable by anonymous queries (see below). |

## The workflow

```
Draft ──Approve setup──▶ Ready ──Start round──▶ In round ──Finish round──▶ Finished
        (person only)          (agent or person)    ▲      (agent or person)    │
                                                    └───── Reopen (person only) ┘
```

- **Approve setup** is person-only. An agent that tries it gets *"Approve setup" can't be done by an agent.*
- Every transition is recorded in `workflowHistory` with who made it (agent or person) and when.
- The `In round` state keeps the ID `live`, so it was renamed without migrating data.

The same engine runs in three places: the Studio (custom input and document action), Round Control, and the agent CLI.

## Join codes on a public dataset

The dataset is public, so a code stored on the round would be readable by anyone with the project ID. Each code lives in its own document whose ID has a dot in it (`roundAccess.<roundId>`). Sanity treats such IDs as private paths that anonymous queries can't read.

- Codes are 6 characters from an alphabet with no `0/O` or `1/I`, so they're easy to read aloud.
- The site asks for the code, stores it in an httpOnly cookie (12 hours), and checks it on the server for every message and every new tab, using a constant-time comparison.
- Wrong guesses wait 800 ms.
- **New code** in the Studio signs everyone out of that round.

## Running locally

You'll need Node.js 20+ and access to a Sanity project.

### 1. Website (`web/`)

```bash
cd web
npm ci
```

Create `web/.env.local`:

```bash
NEXT_PUBLIC_SANITY_PROJECT_ID=jelfmjhs   # or your own project
NEXT_PUBLIC_SANITY_DATASET=production
SANITY_API_WRITE_TOKEN=<editor token>    # server-only; never commit this
```

```bash
npm run dev     # http://localhost:3000
```

The pop-out needs a Chromium browser that supports Document Picture-in-Picture (Chrome or Edge). Some embedded browsers block extra windows, in which case the app shows an error.

### 2. Studio (`studio/`)

```bash
cd studio
npm ci
npm run dev     # http://localhost:3333
```

Create the `workflow-round` singleton in the Studio before creating rounds. After changing schemas, run `npm run typegen` to regenerate `web/sanity.types.ts`.

### 3. Round Control (`app/`)

```bash
cd app
npm ci
npm run dev     # prints a Sanity Dashboard URL
```

`app/sanity.cli.ts` holds the organization ID. Change it if you're using your own Sanity organization.

## Agent CLI

From `studio/`, the agent drafts and moves rounds through the same workflow engine, acting as an `agent`:

```bash
npm run agent -- draft "Round 3 – Aff vs. Lincoln" "1AC,CX,1NC,CX,2AC"
npm run agent -- list
npm run agent -- move <roundId> <transitionId>
```

`draft` creates the round and its private join code in one transaction. Set `AGENT_NAME` to change the name in the workflow history (default `Automation`).

## Deploying

| Part | Command / host |
|---|---|
| Website | Vercel, root directory `web`, live at [sidenotes.tech](https://sidenotes.tech). Set the three environment variables above, with the token as a secret. `vercel.json` pins the framework to Next.js (without it, every page returned 404). |
| Studio | `npm run deploy` from `studio/` → [debate-round-chat.sanity.studio](https://debate-round-chat.sanity.studio) |
| Round Control | `npm run deploy` from `app/` → Sanity dashboard |

## Known limitations

- **Messages are still readable through the public API.** The join code stops strangers from posting and hides the chat on the site, but the dataset is public. Making it private would mean routing live updates through the Next.js server instead of straight from Sanity to the browser.
- **The pop-out is Chromium-only** for now, since Document Picture-in-Picture isn't in Firefox or Safari.
- Some code still uses the original "round" names (`/rounds/` routes, browser storage keys) because they're tied to the working data model.

## Tech stack

[Next.js 16](https://nextjs.org) · React 19 · [Sanity](https://www.sanity.io) Studio v6 · [Sanity App SDK](https://www.sanity.io/docs/app-sdk) · [next-sanity](https://github.com/sanity-io/next-sanity) · Document Picture-in-Picture API · Vercel

Built with Claude Code (Claude Opus 5.5) and the `sanity-best-practices` agent skill. The full build story is in the [dev.to post](https://dev.to/challenges/sanity-2026-09-16).

---

Made by [Claire Yuan](https://github.com/claire-yuan-xi).
