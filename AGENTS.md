# Documentation project instructions

## About this project

- This is the customer documentation for Lumix Solutions, built on [Mintlify](https://mintlify.com).
- Pages are MDX files with YAML frontmatter. Configuration and navigation live in `docs.json`.
- Docs describe **Lumi-Panel v2**, our fork of Pterodactyl (source: `LordOfTheCorgis/lumi-panel-v2`, branch `1.0-develop`), and the games we host.
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP.
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP.
- To preview locally: `npx mint dev`. To check for broken links: `npx mint broken-links`.

## Content boundaries

- **Document only what customers can use on production.** Lumi-Panel features sit behind `LUMI_FEATURE_*` flags, and the panel repo's `docs/lumi/*.md` describe all of them, including ones that are off. Check the live flag state before you write about a feature.
- A page for a feature that is off goes in `drafts/` (Mintlify skips that folder) with a comment at the top saying which flag turns it on. Move it back and add it to `docs.json` when the flag goes live.
- Flags that were off at the last docs pass (2026-12-07): `DB_MANAGER`, `FIVEM_PROFILER`, `MIGRATION_IMPORT` (the server importer), `REVIEW_PROMPT`, `RAM_BOOST`, and demo mode. The optional AI assistant flag is on but has no page yet, because its provider setup wasn't confirmed.
- Don't document internal admin features, staff-only tools, or anything in the admin area.
- Never put real keys, tokens, passwords, internal IPs, or customer data in examples.
- Don't write support promises we can't keep (response times, refunds, free upgrades).

## Keeping docs honest

- Name UI elements exactly as the panel shows them. Grep `resources/scripts` in the panel repo for the label before you write it, for example `Launch SFTP`, `Recycle Bin`, `Start from a template`, `Crash Settings`, `Copy debug info`.
- The server sidebar is **Server** (Console with Crash Reports, Players, History; Files; Backups; Schedules; Databases; Subdomains) and **Configuration** (Minecraft, FiveM, Palworld, Network, Access with Users and Activity, Settings with General, Startup, Notifications and Setup, Billing, Config). Source: `resources/scripts/routers/serverNavigation.ts`.
- Facts that came from a config value (the subdomain base domain is `playlumix.us`, timezones default to UTC) should be checked against prod, not guessed.
- When a panel release changes behavior, add or update the page in the same pass, and add a matching entry to the in-panel changelog (`ChangelogContainer.tsx`).

## Terminology

- **Lumi-Panel** - the panel. Not "Lumi Panel", "the Pterodactyl panel", or "LumiPanel".
- **Lumix Solutions** - the company.
- **Billing Portal** - `billing.lumixsolutions.org`. Don't call it "WHMCS" or "the client area".
- **Server** - what a customer rents. Use **subuser** for an invited account and **owner** for the account that pays.
- **Docker image** - the setting on Startup. Use **runtime** only for the application-hosting language picker.
- **TShock** for Terraria servers, **txAdmin** for FiveM management, **Aikar's flags** for the Minecraft preset.

## Style preferences

- Use active voice and second person ("you").
- Keep sentences concise - one idea per sentence.
- Use sentence case for headings.
- Bold for UI elements: Click **Settings**.
- Code formatting for file names, commands, paths, and code references.
- Use " - " (a spaced hyphen) between phrases. Don't use em dashes.
- No emojis. No filler like "simply" or "just".
- Every troubleshooting step should end with what to do next, and a ticket link when a person has to step in.
