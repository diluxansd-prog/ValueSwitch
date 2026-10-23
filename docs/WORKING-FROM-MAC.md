# Working on ValueSwitch from a Mac

Nothing on the Windows PC is needed to keep the site running. The site is
deployed on Vercel, the database is Neon, and the three cron jobs run on
Vercel's schedule — all of it keeps going with every machine switched off.

This is only what you need to *change* things while away.

## Install (about 10 minutes)

```bash
# Homebrew, if it isn't already there
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install git node@22
brew install --cask google-chrome   # skip if already installed
npm install -g @anthropic-ai/claude-code
```

Node 22 or newer is fine (the PC runs 24, CI builds on 22).

## Get the project

```bash
git clone https://github.com/diluxansd-prog/ValueSwitch.git
cd ValueSwitch
npm install
```

Prisma downloads the right database engine for Apple Silicon by itself —
the Debian engine pinned in `schema.prisma` is only for the Linux server
and doesn't interfere.

## The one file git does not carry

`.env` is deliberately untracked because it holds secrets. Create it with
three lines:

```
DATABASE_URL=...
NEXTAUTH_SECRET=...
NEXTAUTH_URL=http://localhost:3000
```

Copy the values from the `.env` on the PC (or regenerate: `NEXTAUTH_SECRET`
can be anything random for local use). Note the PC's `DATABASE_URL` points
at a local SQLite file while the schema expects Postgres, so **database-backed
sections stay empty in local dev and log Prisma errors** — that is
long-standing local noise, not a fault. Pages, styling, guides and offers
all render fine.

To see real data locally, create a **branch** of the Neon database (Neon
console → Branches → New branch) and use its connection string. The Launch
plan includes 10 branches. Never point local dev at the production branch.

```bash
npm run dev     # http://localhost:3000
npm run build   # production build, what CI runs
```

## Browser access while away

Claude can reach Awin, Vercel and Neon through **Claude in Chrome**. On the
Mac: install the extension, open the Claude side panel and sign in with the
same account. Without it, Claude can't check billing, approvals or feeds —
it can still read and change code.

All three sites have logged themselves out repeatedly, so expect to sign in
again before asking Claude to check anything there.

## What is waiting, and when it matters

| Item | Deadline | Who |
|---|---|---|
| Vercel Pro renews (~$24 inc VAT) | **2 November** | You — migrate before then or accept another month |
| VPS migration: create the Hetzner server | before 2 Nov to save the month | You, ~20 min (see DEPLOY-VPS.md) |
| Add 4 feed IDs to `AWIN_COMBINED_FEED_URL` | any time | You, ~5 min — unlocks Lebara, TTfone, VOXI, Lightning Fibre |
| Join 4 fibre programmes on Awin | any time | You — Awin's terms checkbox blocks automation |
| Awin payment details | overdue | You — payouts are blocked until added |
| Confirm Neon cost fell after the 10 Oct fix | check once | Claude, once you're signed into Neon |

## If something breaks while you're away

- Site down or empty pages: check `https://www.valueswitch.co.uk/api/health/db`.
  `{"ok":true}` means the database is fine and the problem is elsewhere.
- Vercel → Logs shows the real error; the admin panel's generic message never does.
- `/admin/cron` has a **Run data repair** button for stale or malformed deal data.
- Nothing needs a redeploy to recover — the site self-heals once the database answers.
