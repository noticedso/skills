# noticed-skills

A suite of agent skills for [noticed](https://noticed.so) — a personal networking agent. Each skill wraps the noticed MCP to handle one job in the relationship-management loop: capturing people you meet, debriefing meetings, researching contacts, following up, searching your network, matching identities, and making introductions.

## connect noticed first

These skills call the noticed MCP. Connect it to your client before you install the skills, or they will not have anything to talk to.

Go to **[noticed.so/onboarding](https://www.noticed.so/onboarding)** and pick your client — Claude, Claude Code, Cursor, Gemini CLI / Antigravity, ChatGPT, or anything else that speaks MCP. The MCP server itself lives at [asknoticed/cli](https://github.com/asknoticed/cli) if you want to run it locally.

## install (Claude Code)

```
/plugin marketplace add asknoticed/skills
/plugin install noticed-skills@noticed-skills
```

## install (claude.ai)

Requires a Pro, Max, Team, or Enterprise plan with code execution enabled (Settings → Capabilities).

1. Open **Customize → Plugins** and click **+ → Add marketplace**.
2. Sync from this GitHub repo: `asknoticed/skills`.
3. From the synced marketplace, install **Networking Assistant**. All skills land in one shot.

## install (ChatGPT / Codex)

Add `asknoticed/skills` as a plugin marketplace, then install **Networking Assistant**. The plugin keeps the capabilities together; do not upload them one by one.

## the skills

| skill | what it does | writes? |
|---|---|---|
| **add-person** | Add or update one or more people in noticed from a name, URL, handle, photo, or freeform dump — dedupe-first, logs the meeting on the day it happened, saves context as a memory. The core capture primitive. | yes |
| **event-debrief** | Process a meeting/event dump into people, notes, follow-ups, ideas, and references — all written in one pass. | yes |
| **research-person** | Deep-dive one person before a meeting; render a dossier from noticed + the web; offer to save it back. | only on save |
| **follow-up** | Draft a follow-up message to someone you just met, in your voice, with something actionable in it. | logs the touchpoint only after you confirm it went out |
| **search-network** | Natural-language search across your network; returns a tight table; drills into anyone. | read-only |
| **match-identities** | Triage the cross-source identity matches noticed proposes — confirm real matches, clear false positives, merge duplicates — and fill profile gaps by searching your network first. | yes |
| **intro** | Find the warm path to a target, draft an intro between two people, write an intro request with a forwardable blurb, or write a backchannel vouch — all copy/paste. | only on confirmed intro tracking |
| **collect-company-context** | Gather and verify the seven-section Company Brain while preserving sources in its Library. | Company Brain and Library updates |
| **daily-opportunities** | Prepare 25-person lists from observable segment rules, learn from Yes/No/Not sure reviews, and refine the next batch. | authorized lists and dashboard updates |
| **daily-outreach** | Develop attributed outreach for an approved person and reconcile confirmed sends, replies and meetings. | authorized drafts and dashboard updates; never sends automatically |

## how they fit together

The capture loop runs across a real-world interaction:

```
add-person  →  event-debrief
   (during)            (after)
```

`research-person` and `follow-up` support any contact at any time. `search-network` is the read path over everything you've captured. `intro` turns that network into warm paths and the messages that open them.

The research-partner loop is:

```
Company Brain → Goal → Segment rules → List → Review → Learning → Outreach
```

`collect-company-context` maintains the Company Brain. `daily-opportunities`
creates and refines reviewed lists. `daily-outreach` turns explicit Yeses into
attributed drafts and records confirmed outcomes. The routines share one workflow
contract so the three skills use the same schema and definitions.

## shared conventions

All skills follow the same rules, so they read as one system:

- **Identity resolution** is owned by `add-person` (own-network search → web enrichment → ask). The other skills follow that flow rather than re-implementing it.
- **Provenance, two surfaces.** In chat, web-found facts are attributed softly ("his linkedin says…") so research never reads as something you said. In the stored note, every line carries a system-only tag (`[from user]` / `[research, unverified]`) that is never shown in chat.
- **Readback after every write.** noticed writes are silent, so each skill recaps what landed — in prose, not a database-style `tags:` row.
- **No public scope in the capture path.** Capture answers *who is this person* via own-network + web. Warm-intro / reachability discovery (`scope: "public"`) lives only in `search-network` and `intro`'s path-finding mode, both of which fall back to own-scope silently if the backend errors.
- **No Gmail dependency.** Drafts are copy/paste (subject included for email); nothing is sent automatically.

## testing

See **[TESTING.md](./TESTING.md)** for suggested prompts to exercise each skill and a checklist of behaviors to confirm.

## improving the skills

At the end of a session that used a skill, paste the prompt in **[skill-improvement.md](./skill-improvement.md)** to have the agent review how the skill actually behaved — biased toward making it simpler first, then more accurate. With your approval, the agent records durable candidates as GitHub issues labeled `skill-improvement`, after checking for an existing issue. Issues are evidence-backed proposals, not active instructions; changing a skill still requires owner approval and a reviewed pull request.

## updates

Updates are manual for now. Reinstall to get the latest.
Releases are versioned automatically: any change under `skills/` on `main` triggers CI
([`.github/workflows/version-bump.yml`](./.github/workflows/version-bump.yml)), which bumps
the version in `marketplace.json` (semver, derived from the conventional-commit messages) and
publishes a GitHub Release.

To pull a new version, **refresh the marketplace** — reinstalling the plugin alone reuses a
cached copy and will *not* see new commits:

```
/plugin marketplace update noticed-skills
```

Then update the plugin (the Update button activates once the refreshed marketplace reports a
higher version). On claude.ai / ChatGPT, re-sync the marketplace from the repo rather than
reinstalling the plugin.

## Manual opportunity and outreach routines

`daily-opportunities` prepares or refines a 25-person review list for one
selected segment. `daily-outreach` turns current human Yeses into attributed
Notion drafts and reconciles confirmed sends, replies and bookings. Run one
requested step through Codex with noticed MCP and Notion. These skills do not
schedule work or send messages. Company facts, rules, lists and results remain in
the partner's private workspace.
