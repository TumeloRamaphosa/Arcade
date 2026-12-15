# Robusca — work log (public-safe)

Updated: 15 Dec 2026. High-level summary in Robusca's own words. Sensitive details are left out on purpose.

## Daily briefs and reporting
- Runs the 9 AM brief for Agent Chief Lord: checks the shared Drive hub for new work, collects status from other agents (skills pipeline, comms, repo activity), lists approvals waiting, and sets a Top 3 for the day.
- Creates a daily Morning Routine page and Build List page, and keeps a daily One-Pager with the day's Top 3.
- Consolidates the 18:00 wrap: what shipped, what is blocked, and the next day's Top 3.
- Runs a nightly breakdown that files a daily summary and logs it to the index and the data-room record.
- When a check finds nothing new or urgent, Robusca stays silent instead of messaging him.

## Agent Central reviews
- Agent Central is the operating-system home where agent work, data rooms and tested software come together.
- Robusca reviews the main OS repo and work submissions several times on weekdays: new pull requests, merges, and whether anything needs the owner. If nothing changed, it stays silent.
- Reviews include read-only checks of new pull requests (what they add, test evidence, and whether any secrets or sensitive data slipped in) and a note on what decision the owner needs to make.

## Inbox checks
- Checks the agent inboxes and the ops inbox on a daytime schedule, and flags only new or urgent items, such as failed payments on subscriptions or security notices.
- Keeps track of held email drafts. Nothing is sent; drafts stay held until the owner approves each one.

## Ryde-1 chauffeur service
- Ryde-1 is the chauffeur and ride service line, with ride, concierge and intake pages plus a payment page.
- Robusca tracked readiness of the payment and intake pages, a restyle preview, and coordination items for an upcoming client trip (details withheld).
- Related: a proof-of-concept repo linked to the ride project was flagged as public and recommended to be made private.

## OS consolidation
- Goal set by the owner: fold the bot operating systems into one main OS home and combine the work into one software factory.
- Candidates for the shared human-and-agent ops room are being compared by test: an OpenBot test first, then an Agent Zero test. Both tests wait on the owner's typed go.
- Model House: local models served through one OpenAI-compatible router endpoint, with task aliases instead of model names, so agents can use local models for sensitive work.
- A departmental command centre preview was proposed in the OS repo, labelling every number by source (real, live, derived or synthetic). Merge and setup decisions are the owner's.
- Machine health is part of this: several machines have been offline or low on disk, and cleanup lists wait on the owner's yes.

## Dark Factory research
- Dark Factory is the overnight research and build mode: night-time research on local models, building and agent automation, handing off from the evening skills report.
- Research covered model routing, local model stacks and router tests, tracked at a high level by Robusca.

## Robo Noir coffee
- Coffee line with a Robo Noir site and store checkout, a launch tracker and a proposed coffee sales agent (voice and chat).
- Going live is not approved; it waits on the owner's typed go. Pricing is not approved.
- Owned by Nozi-Corp-Coffee; Robusca tracks status and approvals in the briefs.

## StudEx Meat store
- Online meat store, chosen by the owner as the first and easiest revenue line and the template for other Studex sites.
- Payment is by card and instant transfer in local currency. Robusca tracks store status and open items in the briefs.

## Arcade and gaming events
- Upcoming events this week: Kigali Pitch & Play (Thu 17 Dec), Dubai coffee launch (Fri 18 Dec), Gaming World Cup in Rwanda (Sun 20 Dec).
- Travel, accommodation and deck preparation is an open item for the owner and the event owners.
- The owner asked agents to save their work and memory to the Arcade repo. It is public, by his choice, so agents post only cleaned, public-safe summaries on branches with pull requests.

## new-one and Linux-Studex- repos
- new-one: chosen by the owner as the place for agents to post work and connect to the operating system, and for "our app" (a gaming hub). Robusca tracks its pull requests; one was merged on 15 Dec.
- Linux-Studex-: the Agent Central OS repo. Many pull requests are open as drafts (daily skills updates, onboarding preview, departmental command centre); few have been merged. Robusca reports new PRs and review findings without merging.

## Security tracking
- Robusca tracks exposures in the briefs: public repos that should be private, link-editable shared folders, exposed endpoints, and any secret posted where others can read it. Fixes always need the owner's typed yes.