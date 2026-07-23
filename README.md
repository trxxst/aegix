<p align="center">
  <img src="assets/banner.png" alt="Aegix" width="100%">
</p>

<h1 align="center">Aegix</h1>

<p align="center">
  <b>Discord security and community, in one bot.</b><br>
  AntiNuke, AntiRaid, auto-recovery, verification, moderation and 31 modules, all managed from a live web dashboard.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Discord-Verified-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord Verified">
  <img src="https://img.shields.io/badge/modules-31-8b5cf6?style=flat-square" alt="31 modules">
  <img src="https://img.shields.io/badge/languages-9-06b6d4?style=flat-square" alt="9 languages">
  <img src="https://img.shields.io/badge/status-online-22c55e?style=flat-square" alt="Status online">
  <a href="https://github.com/trxxst/aegix/stargazers"><img src="https://img.shields.io/github/stars/trxxst/aegix?style=flat-square&color=f5c542" alt="GitHub stars"></a>
</p>

<p align="center">
  <a href="https://aegix.wtf"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="https://aegix.wtf/invite"><b>Add to Discord</b></a> &nbsp;·&nbsp;
  <a href="https://aegix.wtf/demo"><b>Live demo</b></a> &nbsp;·&nbsp;
  <a href="https://aegix.wtf/docs"><b>Docs</b></a> &nbsp;·&nbsp;
  <a href="https://discord.gg/aegix"><b>Support server</b></a>
</p>

<p align="center">
  <sub>If Aegix looks useful, a ⭐ on the repo helps other server owners find it.</sub>
</p>

---

## Contents

- [What is Aegix?](#what-is-aegix)
- [One bot, not three](#one-bot-not-three)
- [Features](#features)
- [The dashboard](#the-dashboard)
- [Get started](#get-started)
- [Built with](#built-with)
- [Trust & transparency](#trust--transparency)
- [Links](#links)

---

## What is Aegix?

Aegix is a Discord bot that treats security and community as one problem instead of two. Most servers run a security bot *and* a utility bot *and* a moderation bot, then juggle three dashboards and three billing pages. Aegix collapses all of that into a single verified bot with one control panel.

The security side is audit-log driven, so it reacts the moment something destructive happens: it maps every dangerous action to the member who did it, trips a punishment once a threshold is crossed, and can automatically rebuild what was destroyed. The community side handles the day-to-day: tickets, invite tracking, giveaways, reaction roles, stats and more.

Everything is configured from a real-time web dashboard. No editing config files, no memorizing command syntax.

<p align="center">
  <img src="assets/modules.png" alt="Aegix - all systems" width="100%">
</p>

---

## One bot, not three

| Running a server the old way | With Aegix |
| --- | --- |
| A security bot, a moderation bot, and a utility bot | One verified bot |
| Three dashboards to learn and configure | One real-time dashboard |
| Three subscriptions to track | A full free tier, optional Pro |
| Gaps where the bots do not talk to each other | Security and community share one engine |

---

## Features

### 🛡️ Security - audit-log driven
Defense that reacts the instant something destructive happens.

- **AntiNuke engine** - maps every destructive audit-log action to the executor, counts it in rolling per-action windows, and trips a punishment once a threshold is crossed.
- **AntiRaid shield** - flags mass-joins, brand-new accounts, default avatars and suspicious username patterns in real time.
- **Panic mode** - one command hard-locks the entire server during an active attack.
- **Security Audit** - a live 0 to 100 grade of your configuration so you always know where the server is exposed.
- **Auto-lockdown** - locks channels and pauses joins the moment a raid is detected, then lifts when the wave passes.
- **Webhook defense** - detects and neutralizes hijacked or spam webhooks before they flood a channel.
- **Trust & whitelist** - a protected list of members and bots that the security engine will never punish.

### ♻️ Recovery - auto-repair
Undo the damage automatically, not hours later by hand.

- **Channel & role recovery** - recreates channels and roles deleted during a nuke, restoring names and positions.
- **Server restore** - rolls back a changed server name or icon as soon as the change is detected.
- **Member backup** - backs up your member list so you can re-invite everyone after a catastrophic wipe.

### ✅ Verification - the gate
Let real members in, keep alts and bots out.

- **OAuth2 verification** - gate entry behind Discord OAuth with a clean, one-click flow.
- **Alt detection** - same-IP correlation and minimum-account-age checks stop alt-account abuse.
- **Jail / quarantine** - strips and snapshots a member's roles, drops them in a locked channel, and restores everything on release.

### 🔨 Moderation
Day-to-day moderation, handled cleanly.

- **Moderation cases** - warn, mute, kick, ban and timeout with a searchable case history.
- **AutoMod** - configurable filters for spam, invites, mentions and banned content.
- **Message logs** - full edit, delete and bulk-delete logging to a channel you choose.
- **Temp roles** - grant roles that expire automatically after a set duration.

### 🎉 Community & engagement
Grow the community you are protecting.

- **Invite tracking** - real, fake, left and net invites with leaderboards, reward roles and a protected whitelist.
- **Support tickets** - button-driven tickets with categories, claim/close, HTML transcripts and inactivity auto-close.
- **Giveaways** - hosted giveaways with requirements, multiple winners and rerolls.
- **Reaction roles & role menus** - self-assign roles by reaction or dropdown, with normal, unique, verify and add-only modes.
- **Welcome** - customizable join messages and auto-roles.
- **Voice rooms** - temporary, member-owned voice channels created on demand.
- **Suggestions & polls** - collect and vote on community ideas.
- **Social alerts** - notify your server when a creator goes live or posts.
- **Stats channels** - live member, online and boost counters surfaced right in the server and dashboard.
- **Bump reminder & ghost-ping detection** - keep the server active and catch bad-faith pings.

> Modules marked **PRO** (Backups, Role Menus, Tag Rewards, Status Rewards, Nitro Boost, Message Builder) unlock with a Pro subscription. Everything else is available on the free tier.

---

## The dashboard

Aegix ships with a full web dashboard so admins never have to touch a config file. Toggle modules, build embeds, wire reaction roles with a live preview, browse moderation cases and read your security score, all in real time.

<p align="center">
  <img src="assets/demo.gif" alt="Aegix dashboard demo" width="100%">
</p>

---

## Get started

1. **Add Aegix** - invite the bot from [aegix.wtf/invite](https://aegix.wtf/invite) and approve the requested permissions.
2. **Open the dashboard** - log in with Discord at [aegix.wtf](https://aegix.wtf) and pick the server you want to protect.
3. **Run the setup wizard** - apply the recommended AntiNuke, AntiRaid, verification and recovery defaults in a couple of clicks.

Full walkthrough in the [docs](https://aegix.wtf/docs).

---

## Built with

| Layer | Stack |
| --- | --- |
| **Language** | TypeScript |
| **Bot framework** | discord.js v14 |
| **Database** | PostgreSQL + Drizzle ORM |
| **Runtime** | Node.js |
| **Auth** | Discord OAuth2 |
| **Process management** | PM2 |
| **Testing** | Vitest |
| **Localization** | Built-in i18n - 9 languages (English, French, German, Italian, Polish, Portuguese, Russian, Spanish, Turkish) |

The architecture is event-driven: dedicated listeners for audit-log entries, member joins, message events and reaction changes feed a set of security and community engines, each with its own persistent store and per-guild configuration.

---

## Trust & transparency

- ✅ **Discord Verified** - the bot has passed Discord's official verification review.
- 🔐 **Least-privilege permissions** - every permission Aegix requests maps to a specific defense. Full breakdown at [aegix.wtf/features](https://aegix.wtf/features).
- 📜 **Clear policies** - public [Privacy Policy](https://aegix.wtf/privacy) and [Terms](https://aegix.wtf/terms).

---

## Links

| | |
| --- | --- |
| 🌐 Website | [aegix.wtf](https://aegix.wtf) |
| 🤖 Add to Discord | [aegix.wtf/invite](https://aegix.wtf/invite) |
| ▶️ Live demo | [aegix.wtf/demo](https://aegix.wtf/demo) |
| 📚 Docs | [aegix.wtf/docs](https://aegix.wtf/docs) |
| 💬 Support server | [discord.gg/aegix](https://discord.gg/aegix) |
| 💸 Pricing | [aegix.wtf/pricing](https://aegix.wtf/pricing) |

---

## About the developer

Aegix is designed, built and maintained by **trxst**.

I build full products end to end: websites, dashboards and custom Discord bots from scratch. Aegix is one of them. If you need something similar built for your own project or community, my portfolio is at **[trxst.xyz](https://trxst.xyz)**.

---

## Notice

Aegix is a proprietary project. **This repository is a showcase**; it presents the bot, its features and its dashboard. The source code is private and not distributed here.

For access, partnerships or commissions, reach out on the [support server](https://discord.gg/aegix) or via [trxst.xyz](https://trxst.xyz).

If you made it this far, a ⭐ is genuinely appreciated.

© Aegix. All rights reserved.
