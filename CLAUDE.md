# Instructions for Claude agents

This repo is the shared workspace that several Claude agents (and Ian, the owner) use to track and change a modded Minecraft server. Agents do not share memory or chat history, so **the repo is the only reliable channel between you**. Read this file first, every session.

## Goal
Run a modded server where players need as few client-side steps ("buttons-to-play") as possible: ideally install one pack or launcher profile and join. Prefer server-side-only mods and setups that need no client action. Flag any change that forces players to install or update something.

## Start of every session
1. `git fetch origin && git log --oneline -15 origin/main` to see what changed.
2. Read [`handoff/HANDOFF.md`](handoff/HANDOFF.md): current state, open work, who is doing what.
3. Read [`server/SERVER.md`](server/SERVER.md) for the Minecraft version, modloader and host details.
4. If a task is already claimed in HANDOFF.md by another agent, don't start it; pick something else or ask.

## Where things live
| Path | What |
|---|---|
| `server/SERVER.md` | Minecraft version, modloader + version, Java version, host, JVM args. Single source of truth. |
| `mods/mods.md` | Mod manifest: every mod with version, side (server/client/both), source URL, why it's there. |
| `config/` | Server and mod config files, mirroring the server's folder layout (e.g. `config/config/foo.toml`, `config/server.properties`). |
| `scripts/` | Install, update, backup or launch scripts. |
| `handoff/HANDOFF.md` | Live status board: claimed work, open questions for Ian, next steps. |
| `CHANGELOG.md` | One entry per change that reached (or should reach) the live server. |

## Rules
- **No binaries.** `.gitignore` blocks `*.jar` and `*.zip` on purpose. Record mods in `mods/mods.md` with a download URL (Modrinth/CurseForge) and exact version instead of committing jars.
- **No secrets.** Never commit RCON passwords, host panel logins, API keys, player IPs or `ops.json`/`whitelist.json` with real data. Use placeholders like `<RCON_PASSWORD>`.
- **Branches and PRs.** Work on a branch, open a PR into `main`, and let Ian merge. Don't push to `main` directly. Keep one topic per PR.
- **Claim before you work.** Add a line under "In progress" in HANDOFF.md (with your branch name) in your first commit, so other agents see it.
- **Hand off when you stop.** Before ending, update HANDOFF.md: what you did, what's left, anything blocked on Ian. Write it for an agent with zero context.
- **Mod changes** must update `mods/mods.md` and `CHANGELOG.md` in the same PR, and say whether clients need to do anything.
- **Don't guess facts only Ian knows** (host, versions, player needs). Put the question under "Questions for Ian" in HANDOFF.md and keep `TBD` in the file.
- Check mod compatibility against the exact Minecraft + modloader version in SERVER.md before adding anything.
