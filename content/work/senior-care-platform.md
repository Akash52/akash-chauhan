---
title: 'Keeping a legacy senior-care platform reliable in production'
description: 'A year on a live platform used by older adults in care homes: offline media, expired S3 links that broke video playback, tablets that hung on start-up, and an admin portal for tracking every email and SMS.'
tags: ['JavaScript', 'jQuery', 'IndexedDB', 'AWS S3', 'Nuxt 3', 'Legacy']
role: 'Frontend engineer'
duration: '12 months'
client: 'A US senior-care communication platform'
# Client not named: no written permission on file. Descriptive label instead.
client_named: false
permission: false
featured: true
order: 3
---

## Context

A communication platform used in senior-care settings. Each resident has a dedicated Android tablet,
and families and care staff share photos, videos, reminders and video calls with them. The tablet
app is a web layer inside a native Android wrapper, written in older JavaScript with jQuery still
doing real work, and some tablets run WebViews older than Chrome 80. There is also a Nuxt 3 portal
for the care agencies.

I own the web side of the tablet app and its production releases, and I build features on the
agency portal.

Client details are withheld here; I do not have written permission to name them.

## The hard problems

Almost all of them came down to state that outlives the code that created it.

**Expired video links.** Media is served from S3 through pre-signed links that expire. Scheduled
videos almost always failed, because the link was saved when the schedule was created and replayed
hours or days later. Gallery taps and remote play failed some of the time, depending only on how
long ago the list had loaded. The screen just went black, so nobody could see a pattern.

**A tablet that waited 19 hours on its loading screen.** The native app waits for the web page to
say it is ready. Our readiness check and our logging were both created only after every file on the
page finished loading. One file never finished after the Wi-Fi came back, so the tablet waited
forever and sent us no logs.

**Users logged out without reason**, and **timers firing after their screen had gone**. That covered
a slideshow that restarted during video playback, an alarm that rang again after it was dismissed,
and a popup that showed up for the wrong record.

## What I did

**Checked every link before playing it.** Before a video is handed to the native player, its link is
checked and refreshed if it has expired. Links that are clearly expired skip the network check
altogether. The test suite (112 checks) pulls the functions out of the real shipped files by name.
If someone renames one, the test fails instead of passing against an old copy.

**Removed credentials from the logs.** While tracing the links, I found that full signed URLs,
including AWS session tokens, were being written to the device logs. On a sample day that was about
11% of all log data. I stripped them.

**Made start-up observable.** The readiness check now answers from the first line of the script.
The page records which start-up step it reached and when. If it gets stuck before logging is
available, it saves that status and reports it on the next successful load. API retries are capped
so the request queue can't lock up.

**Logged first, then fixed.** For the logouts, I added logging before changing anything. It showed
two separate causes: one 401 response cleared the whole session, and an old rollback flag was still
active.

**Gated features on what the device can actually run.** A new Vimeo-based travel video feature
stays hidden on tablets whose WebView can't parse the player. If the player fails to start anyway,
the tablet shows a clear message instead of a black screen.

**Cached media in IndexedDB** so that repeat views work on poor connections. I also cleared
timers at the point their element is reused or their screen closes, which fixed the slideshow, the
alarm and the popup at the cause.

**On the agency portal**, I built a page that lists every email and SMS the system has sent, why a
message failed, and lets an admin correct the address and resend it. I also added remote logging
for every portal feature, with rate limiting and a runbook.

**Wrote it down.** I wrote a post-incident report for the video link issue, a QA guide, notes for
the backend and mobile teams, and feature documentation for both codebases.

## Outcome

Videos no longer go black because a link expired. They are refreshed before playback, and the test
suite guards that path. A tablet that gets stuck on start-up now reports where and why. The logout
and timer bugs were fixed at their cause, and credentials no longer reach the logs.

## Stack

JavaScript (ES5), jQuery, IndexedDB, AWS S3 pre-signed URLs, Android WebView, Nuxt 3, Vitest.
