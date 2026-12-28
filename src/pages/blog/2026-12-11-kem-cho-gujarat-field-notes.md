---
templateKey: blog-post
title: "Kem cho, Gujarat: I finally met the people behind the forms"
date: 2026-12-11T10:00:00.000Z
author: Siddharth Harsh Raj
authorlink: https://www.linkedin.com/in/siddharthharshraj/
description: >
  Five days, four places and too many cups of chai. I’m writing this from a guest-house room in Gumandev with the window open.
featuredpost: false
featuredimage: /img/2026-12-11-kem-cho-gujarat-field-notes/og-card.jpg
tags:
  - Field Visit
  - Public Health
  - Social Impact
---

<div class="post-longread">

<figure class="post-map"><img src="/img/2026-12-11-kem-cho-gujarat-field-notes/route-map.svg" alt="Route map of the trip in south Gujarat: Surat, Kharel, Dang, Umarsadi, Atul and Jhagadia" width="1000" height="560"><figcaption>Five days, six stops: Surat, Kharel, Dang, Umarsadi, Atul and Jhagadia.</figcaption></figure>

The flight from Bengaluru dropped me in Surat on a Sunday afternoon. For months I had worked with these organisations through a laptop. I knew their user IDs, their sync errors, the names in their rule files. I did not know their roads, their food or their faces.

That was the whole point of coming.

<p class="post-kicker">7 December · Kharel, Navsari</p>

## Gram Seva Trust, where the car slows down on its own

Kharel is quiet in a way cities forget. Mango and chikoo orchards on both sides of the road, cows that take their own time, and a campus where everyone seems to know everyone’s grandmother.

My job here was to move their phones to **SQLite**, the new database inside the Avni app. In plain words: the same app, but it saves faster and stays steady as the data grows. Behind that one line were weeks of checks, and honestly, I was as nervous as a student on result day.

But the real work that day wasn’t on my laptop. It was in people’s phones.

One coordinator couldn’t log in at all. The app said “Authentication failure”, which sounds serious. The truth was simpler: her phone hadn’t synced for weeks, so her login had quietly run out, and with data switched off the app showed the wrong message. We synced her phone right there and everything came back. Then we found a dozen more phones heading the same way, and now they’re on a list before they hit the wall.

Two field workers told me the app crashed after seven or eight registrations in a row, so they had started syncing after every one or two, just to be safe. Nobody had raised a ticket. They had simply learned to live with it. We moved their phones to SQLite that same morning and sent the crash to our platform team.

And one “missing visit” turned out to be a habit. Workers were filling the next follow-up a few minutes after the current one, weeks before it was due, so the app had nothing left to schedule. Some people had quietly dropped off the due list. We’re putting them back, showing the teams the right flow, and asking the platform to warn when a visit is filled too early.

Then I sat with Ashwin Shah ji and Sharmistha Patil to talk about where Avni is going, and about AI. Not the hype version. The version where a health worker in a village with one bar of signal gets a little less paperwork and a little more time with the patient.

<p class="post-kicker">8 December · Dang</p>

## Up into the forests of Dang

The road climbed, and Gujarat changed colour. Teak forests, red soil, hills folding into each other, small villages appearing and disappearing between the trees. Dang is home mostly to Adivasi communities, and you feel it in the language, the songs and the way people welcome you before they ask anything else.

I sat with the field workers who carried Avni from house to house, and they showed me, with real pride, how it fits into their day. Who is due for a visit, which mother needs a check-up, which child has missed a vaccine, all in their pocket, even on days without network. They also had small ideas to make it better, and every one of them came from caring about the work.

> A bug report becomes a person when you sit across from them.

![Gram Seva Trust’s centre in Dang. Red soil, tall trees and nobody in a hurry.](/img/2026-12-11-kem-cho-gujarat-field-notes/dang-centre@2x.jpg)

<p class="post-kicker">9 December · Umarsadi Machhiwad, Valsad</p>

## Two tiny babies and a very big sea

Early morning, the Atul Foundation team took me to Umarsadi Machhiwad, a fishing village on the coast, for a postnatal check of twin babies. Two small bundles, a tired and smiling mother, a health worker weighing each baby with complete calm.

In Avni, this is one PNC visit form. In that room, it was a family’s whole world. I didn’t say much. I just watched, and felt very lucky to be allowed in.

After that we walked down to the shore. Bright boats with flags fluttering, nets laid out to dry, the smell of salt and fish, and the sea doing what it has done here for generations.

![The shore at Umarsadi. The whole village lives by this water.](/img/2026-12-11-kem-cho-gujarat-field-notes/umarsadi-shore.jpg)

In Umarsadi, almost every other house had an **Ather Rizta** parked outside, and the homes were fully furnished. Many families here earn over **₹10 lakh a year**, mostly from fishing and the fish trade. I came with a picture of a “poor village” in my head. The village politely corrected me.

## Atul, a town built by a factory and full of trees

I loved Atul for an unusual reason: it is an industrial township. Chimneys and plants, yes, but also wide roads under old trees, quiet colonies and the Par river close by. Industry and green living, side by side. Somehow it works.

Lunch came first, though. Dr. Riddhi and the team made sure of that. Gujarati hospitality has one rule: work can wait, food cannot.

Then the SQLite move. One by one the phones switched over and the count on my screen went up. By evening, 14 of 15 active phones were on the new database. I celebrated every single one, quietly, in my chair.

Later I met the CSR managers and walked them through what’s new in Avni, where AI fits and the new projects coming up. They were already thinking three steps ahead. That is the best kind of meeting.

![Going through the dashboards with the Atul Foundation team.](/img/2026-12-11-kem-cho-gujarat-field-notes/atul-dashboards.jpg)

<p class="post-kicker">10 December · Valsad → Ankleshwar → Jhagadia</p>

## SEWA Rural, a hospital that runs on trust

On the morning of the 10th I took the train from Valsad to Ankleshwar. Window seat, chai in a paper cup, fields running past. Then a short drive to SEWA Rural’s campus at Gumandev, where I’m staying now.

This campus is a deep breath. Big old trees, birdsong before six, low buildings and nobody in a hurry. After four days on the road, I didn’t know how tired I was until I got here.

At the health camp at SEWA Rural’s Jhagadia hospital I spent time with the kids. Some shy, some brave, all very curious about the stranger with a laptop bag. A child laughing in a hospital corridor is its own kind of medicine.

![Height, then weight, one child at a time. Every number goes into Avni.](/img/2026-12-11-kem-cho-gujarat-field-notes/sewa-health-camp@2x.jpg)

Then they walked me through the campus and its story. A few doctors chose to build a hospital here, in a tribal block, instead of in a big city. Decades later it gives excellent care at a very low cost to people who could never afford it otherwise, and the work has been honoured with a Padma Shri.

What moved me most is simple. The founders, the trustees and the doctors all live on the same campus as the hospital. Their homes are a short walk from the wards. The whole organisation runs on trust, not on rules pinned to a wall, and you can hear it in how people talk to each other.

> They don’t go home after work. They are already home.

Back at the office I sat with the field workers, the supervisors and Dr. Shobha ma’am to talk about the adolescent health programme. We changed how it works in Avni only a few weeks ago. Hearing from the people who use it in schools and villages, what got easier and what still needs work, was the review that mattered most.

<p class="post-kicker">Looking back</p>

## What the visits showed me

Almost none of what I learned this week was in a ticket. People don’t report the things they’ve learned to work around. Those only show up when you’re sitting next to them.

At Atul, one login often moved between two phones, and many haemoglobin readings landed on exactly 12.0, the kind of rounding that hides who is really anaemic. Their follow-up rule was also calling everyone, not only the anaemic women. We’re fixing the rule and building a small practice app, so new workers can learn without touching real records.

At SEWA Rural, children were being referred to the hospital, but whether they reached it often went unrecorded. Reports were spread across old and new folders. We’re building one clear referral report, from referred to reached to recovered, and putting everything into one folder.

> The most useful bug reports are never written down.

For now, **aavjo**, and thank you to everyone who opened their door, their office and their kitchen to me.

</div>
