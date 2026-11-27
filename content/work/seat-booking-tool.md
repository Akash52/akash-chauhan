---
title: 'Making an office seat-booking tool easy to use'
description: 'Reworked the floor map, seat panel and wording of an internal seat-booking tool so people can find a free seat quickly, on a laptop or a phone.'
tags: ['React', 'Next.js', 'TypeScript', 'Apollo GraphQL', 'Ant Design', 'Accessibility']
role: 'Frontend engineer'
duration: '2 months'
client: 'An internal workplace tool'
# Internal tool, described rather than named.
client_named: false
permission: false
featured: false
order: 5
---

## Context

An internal tool where employees book a desk on an office floor map, and admins handle seat
requests. It is built with Next.js 15, Apollo GraphQL and Ant Design.

The tool worked, but people found it hard to use. That was the problem I was asked to solve.

## The hard problem

There was no single bug. It was a lot of small things that added up:

- The floor map was a fixed 1600 by 800 pixels. Laptops scrolled sideways inside a box that hid
  its scrollbars, and phones showed only a sliver of the map.
- Seat status was shown by colour alone, with no key. People had to hover over seats to learn what
  each colour meant, and red against green is unreadable for colour-blind users.
- The seat panel opened with five to eight stacked cards before any action. The same action had
  different names in different places, and internal terms like "Claim" and "Hybrid Occupied" were
  shown to users.
- A 30-second refresh kept running in background tabs and while offline, showing a "Network error"
  message every 30 seconds.

## What I did

**Fit the map to the screen.** The map now scales between 960 pixels (so seats stay easy to tap)
and its original 1600. Seat positions scale with it. On phones, the seat panel opens from the bottom.

**Added a status key with counts**, plus a dark outline on taken seats, so colour is no longer the
only signal. Status names are kept in one place, so the map, tooltip and panel always use the same
words.

**Helped people find a seat faster.** A "show only available" switch, remembered by the browser.
A seat search that scrolls the map to the seat and opens its details. Booking opens on the user's
own floor instead of an empty placeholder.

**Led the seat panel with what matters.** The panel now shows the seat, its status and the main
action first, with one primary button. When nothing can be done, it says why in a short note.

**Used plain wording everywhere**, such as "Book a Seat", "Seat Requests" and "Release my seat".
Routes stayed the same, so existing links and bookmarks still work.

**Stopped background noise and crashes.** The refresh now runs only while the tab is visible and
online, and catches up when the user comes back. Failed requests and bad seat data no longer crash
pages.

## Outcome

The tool works on laptops and phones without sideways scrolling. Seat status is readable without
relying on colour, and people can get from opening the app to a booked seat in fewer steps.

## Stack

React, Next.js 15, TypeScript, Apollo GraphQL, Ant Design.
