---
title: "Replacing the IT Inventory Spreadsheet with a Local App"
date: 2026-11-19T09:56:29-08:00
tags: ["python", "docker", "privacy", "security", "cryptography", "testing", "claude-code"]
categories: ["blog"]
summary: "The IT equipment inventory lived in spreadsheets: no status rules, no history, people's names in plain cells, and serials typed by hand. So it became a small local web app for one admin, with encrypted people data, a barcode scan page, and a merge queue of AI agents, built without any of them ever seeing the real data."
description: "Building a local IT inventory web app with FastAPI, PostgreSQL in Docker, and AI coding agents: encrypted people data, barcode scanning, status lifecycles, safe updates with automatic rollback, and a rule that agents never see live data."
keywords: "it inventory app, asset tracking, fastapi, postgresql docker, encryption at rest, aes-256-gcm, barcode scanning, alembic, claude code"
url: "/blog/2026/it-inventory"
showHero: false
thumbnailCard:
  kicker: "Blog"
  title: ["Replacing the", "Inventory Spreadsheet"]
  subtitle: "A local app for one admin, built by agents that never see the data"
  image: inventory-devices.webp
  focus: top
---

## The spreadsheet problem

The IT equipment inventory at work was a set of spreadsheets, which is how most inventories start and how too many of them stay. Desktops, laptops, tablets, and loose supplies, all in cells. Nothing enforced which status could follow which, there was no history of who changed what, people's names and employee IDs sat in plain text, copies drifted apart, and every serial number was typed by hand.

The goal was small on purpose: one local app for one IT admin. No cloud, no user roles, no public access. Two constraints shaped the rest. People data had to be encrypted at rest, and the developers, which in practice meant AI agents, could never see the live data at all.

Claude Code wrote the app, with several agents working as a team, and I set the rules, tested it, and approved what merged. The code is public at [github.com/zle3/it-inventory](https://github.com/zle3/it-inventory), under the MIT license. The screenshots in this post come from a local copy running with made-up demo data, not the real inventory.

## Built by a team that never sees the data

The stack is deliberately boring: FastAPI, SQLAlchemy, Jinja templates, and plain HTML forms, with no JavaScript or CSS frameworks. It runs as PostgreSQL in Docker on one PC, reachable only from that machine, and tests run on SQLite with fake people.

Each feature gets its own git worktree and branch, each agent owns an area of files listed in `AGENTS.md`, and nothing reaches `main` except through a local merge queue: rebase on `main`, run the full test suite, check the app imports, and fast-forward. No hosted CI, no remote, just pytest as the gate.

The data rule was the interesting part to design around. Agents never read the database, backups, exports, or `.env`. A data fix ships as an Alembic migration that runs on my machine and never reads rows out. A bug report arrives as `diagnose` output (versions, row counts, and errors, but no records), and the agent reproduces it with fake data. Every model change needs a migration in the same commit, and a test fails if the models and migrations ever disagree.

Updates have the same mindset. `sudo scripts/update` refuses to run with uncommitted changes, tags the running image as the previous version, backs up the database, builds, migrates, and waits up to 60 seconds for `/health` to report the new version. If it doesn't, it rolls back by itself.

## Day one

The foundation and five areas merged on the same day, November 2: devices, people, sign-in, reports, and the Docker setup with daily backups. Personal fields are encrypted with AES-256-GCM, and the data key is wrapped by the admin password and only ever held in memory, so after logout the people data is locked. Lose the admin password, and nobody can read the names again, which is exactly the point and also the scariest line in the README.

The first day also produced the first quiet bug. A people CSV with an "Employee ID" column imported fine, except the column simply vanished, because header names with spaces or dashes weren't normalized the way the device import already did it. It was the kind of bug a spreadsheet would never have, so it got a regression test.

![A dark-themed device page for a demo laptop, showing service links, the assigned person with Assign and Unassign buttons, and comment and notes fields](inventory-device.webp "A device page, with demo data and made-up names. Names come out of encryption only while the app is unlocked.")

## Scanners lie, a little

A barcode scan page came next, so adding a device is just pointing a scanner at its label.

![The Add devices page with a scan box and a large "#16" confirming that a demo serial was added with the status Needs review](inventory-scan.webp "The scan page, with demo serials. The big number is final, so it can go straight on the label.")

Then warranty and spec lookups started failing for scanned devices.

The scanners were reading the vendor's label barcode, which puts a prefix ("S" or "1S" plus the model) in front of the serial. So the stored serials were wrong. The catch: some real serials start with S too, so "strip every S" was not an option. One function now owns the prefix rule, and scan, serial import, CSV import, and the device form all use it. A data migration stripped the prefix from devices already stored, logged it in history, reset their lookups, and left any conflicts alone with a note, all without anyone reading the rows.

## Three bugs in a trench coat

Autosaving a supply's barcode label from its page didn't work, and it took three fixes, found one after another. First, the script check didn't allow the new script. Then the app had no static file mount, so every script needs its own route, and the new one had none. Then the Content-Security-Policy had no `connect-src`, so the browser blocked the save request anyway. Each fix revealed the next one, and the last one got a test that pins the policy.

## The fix that wasn't deployed

The security layer got the same treatment as the spreadsheet: rules instead of trust. Requests whose Host header isn't localhost are refused (DNS rebinding), and on November 24 cross-site request protection landed. Unsafe requests get a 403 when the browser says they came from another site.

Legitimate form posts started getting 403 too. The app sends `Referrer-Policy: no-referrer`, and with that policy browsers send the `Origin` header as the literal string `null` on same-origin form posts, which the first check rejected. The fix accepts `null` only when the browser's `Sec-Fetch-Site` header also says same-origin.

The posts were *still* refused after the fix merged. The suspected reason was plain HTTP from another machine, where browsers don't send `Sec-Fetch-Site`. The actual cause: the fix wasn't deployed yet. One `sudo scripts/update` later, it worked. Merged is not the same as running.

## What it does now

Between November 2 and November 24, 73 commits landed on `main`. The repo has 387 test functions and 19 migrations, and the app covers:

- Devices with filters, saved views, shift-click selection, bulk edit, and per-field history.
- Explicit status lifecycles in one module, so only allowed status changes go through, and bulk edits name the devices they skipped.
- People and assignment, encrypted at rest.
- Supplies with barcode rows, a purchasing list, and a purchasing guideline with versioned releases, each stored as HTML and a Word file that never changes after release.
- Copy buttons for Active Directory PowerShell commands, which the app never runs itself. The delete command prints green "Deleted" only after a verify lookup finds nothing, because the first version's blanket error handling could have reported success on a failed lookup.
- Full and executive reports, a full export, and a Settings page, so nothing company-specific lives in the code.

![The device list in dark mode with saved views, filters, a hide-status row, a bulk update form, and a table of demo laptops and desktops with colored status and warranty badges](inventory-devices.webp "The device list, with demo data: saved views, filters, bulk update, and warranty end colored by time left.")

After every merge, a script builds a portable package from the tracked files only, and a leak checker scans it for site data and company terms before it's written.

## Where it's going

The likely next step is moving off my own app, to SharePoint lists and Power Apps. That trades some things I like for things I don't have to maintain: no server or Docker, plus built-in sign-in, backups, and sharing, against delegation limits on large lists, the 5,000-item list view threshold, possible premium licensing, and losing the app's own encryption key in favor of SharePoint's service-level encryption.

Either way, the spreadsheet is gone, and with it the hand-typed serials.
