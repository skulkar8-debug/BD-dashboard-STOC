# BD Dashboard — Tab Goals

One-line context per tab for anyone working in `src/app/bd/page.tsx`. All tabs respect the FilterBar (org / sector / state / owner / campaign / date) unless noted.

## Overview
Executive at-a-glance. Four sections: KPI strip (sent, replies, positive, positive rate, bounce, active campaigns), health alerts (high bounce, stale campaigns, high unsub), sector/state leaderboards by positive reply rate, and an action queue (follow-ups, pause/review, recent positives). Answers: "how are we doing right now and what needs action?"

## Weekly
The Monday-morning review, structured as 5 questions: how did we perform last week (vs prior week), what's working, what's not, what are we missing, where to focus. Always reports the last full Mon-Sun week regardless of the date filter. Includes the Org/Sector/State breakdown table (mirrors the weekly email report), domain health with exact per-domain reply/bounce attribution via `eaccount`, and per-sending-account performance. Answers: "what do I tell the team this week?"

## Sectors
Performance by industry vertical. Date-filtered reply metrics (`✦`) vs all-time analytics (`†`), drill-down per sector. Answers: "which industries convert and where should we prospect more?"

## States
Same as Sectors but by geography, with the Leaflet map. Answers: "which states are worth doubling down on?"

## Compare
Side-by-side A/B of two sectors or two BD owners. Ignores the sector/owner filters (it does its own segmentation). Answers: "is X outperforming Y?"

## Inbox
The raw replies, filterable and readable — subject, body preview, classification badge. The place to actually read what prospects said. Answers: "show me the replies."

## Analytics
Campaign-level table: every campaign with sent/opens/replies/bounces/rates and recommended action. The working list for campaign management. Answers: "which specific campaigns need what?"

## Sentiment
Reply classification view. Top 5 themes per org/sector box (Interested, More Info, Follow Up Later, DNC/Remove/Not Interested, Automated), campaign dropdown per box, positive % of replies. Classification runs in `src/lib/instantly/classify.ts` with a display-layer override (`getDisplayTheme`) that catches Instantly mislabels (e.g. "remove us" marked interested). Answers: "what are prospects actually saying?"

## Debug
Raw fetch diagnostics per org: API errors, email pull warnings, counts. For troubleshooting the Instantly integration, not for decision makers.

## Data notes (apply everywhere)
- Full data pull (`/api/instantly/data`): campaigns + analytics + up to 10k received emails per org, cached 12h in-memory. Date changes do NOT re-trigger it.
- Date-filtered sent/bounce/open comes from the lightweight `/api/instantly/analytics?from&to` overlay (no email pagination).
- Sending accounts (`/api/instantly/accounts`) power domain/account health on Weekly.
- Replies/bounces attribute exactly to sending mailboxes via `eaccount`; per-account "sent" is an estimate (campaign sends ÷ its sending accounts).
