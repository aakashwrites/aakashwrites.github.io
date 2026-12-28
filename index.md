---
title: "Release hygiene notes: the boring checklist that saves Fridays"
---

# Release hygiene notes: the boring checklist that saves Fridays

By Aakash

I keep a short list of release habits that have repeatedly saved me from the classic Friday-afternoon incident. None of them are clever. All of them are cheap. Together they are most of what "release hygiene" means in practice for a small team shipping to US customers, where a bad deploy at 4 p.m. Eastern lands exactly when support coverage is thinnest and the weekend is closest.

## Flags before features

Every user-visible change ships behind a feature flag, defaulted off, with an owner and an expiry date written next to it in the code. The flag is not bureaucracy; it is the undo button. Rolling back a deploy takes minutes and courage. Turning a flag off takes seconds and no courage at all, which is exactly the right amount of friction at 2 a.m. The expiry date matters as much as the flag: a flag without a removal date becomes permanent configuration that nobody dares to touch, and two years later the codebase has forty of them and every change has to reason about all forty. I audit flags the way I audit dependencies — a small script that lists flag references, owners and expiry markers, run in CI, so stale flags show up as a report instead of as archaeology during an incident.

## Migrations that can go backwards

Database migrations are where releases go to become irreversible, so the rule is expand, migrate, contract — never all three at once. Add the new column first and deploy code that writes to both places. Then backfill. Then, in a later release, switch reads and finally drop the old column. Each step is independently reversible, which means a bad release is an inconvenience instead of a restore-from-backup story. The same thinking applies to API changes: add fields freely, remove them only after every shipped client has moved on, and treat a type change as a removal plus an addition, because that is how every existing client will experience it.

## The pre-release fifteen minutes

Before anything reaches production, fifteen minutes of unglamorous checks: the changelog says what changed in words a support person can repeat to a customer; the rollback path is named, not assumed; the dashboards that would show breakage are open in a tab, with the pre-release baseline visible so "is this spike new?" has an answer; and someone other than the author has read the diff. That last one is the highest-value item on the list. Authors read what they meant to write. Reviewers read what is actually there. In teams I have worked with, this discipline is the practical core of [agile product development](https://triazinesoft.com/us/services/agile-product-development): small batches, fast feedback, and a release process boring enough that shipping on a Friday is a non-event instead of a dare.

## After the release

Watch the error budget, not just the error count. A handful of errors after a release is normal; a burn rate that would exhaust the monthly budget in a week is a decision point, and it should trigger the flag or the rollback while the change is still small and understood. Then write the two-line note: what shipped, and what surprised us. The surprises are the valuable part. A team that records them builds a checklist that reflects its actual failure modes instead of a generic template, and within a few months the checklist is short, specific, and trusted — which is why people actually follow it.

## What I deliberately do not do

No release trains with forty changes in them; small and frequent beats big and ceremonial every time, because when something breaks the suspect list is short. No manual production edits that bypass the pipeline; if it is not in version control it does not exist, and the next deploy will silently revert it anyway. And no "temporary" hotfixes without a follow-up ticket created in the same hour, because temporary is the most permanent word in software. Release hygiene is not a tool purchase. It is a handful of habits, written down, checked in the open, and repeated until they are boring. Boring releases are the goal. Excitement belongs in the product, not in the deploy.

## A note on keeping the list short

The checklist only works because it fits on one screen. Every item on it earned its place by preventing a specific incident, and items that stop earning their place get deleted. That editing discipline is the difference between a living checklist and a compliance document: pilots use checklists because they are short, ordered, and written from real accidents. Software teams deserve the same respect for their attention. If your release checklist has thirty items, nobody reads item twenty-nine at the moment it matters. Cut it to the seven that map to failures you have actually had, automate the rest, and revisit the list after every incident with one question: what single line, added here, would have caught that? Over a year, that habit compounds into a release process that is genuinely safer, not merely longer — and new joiners can learn it in an afternoon instead of absorbing it by osmosis over two quarters of near misses.

Disclosure: I work with Triazine Software.
