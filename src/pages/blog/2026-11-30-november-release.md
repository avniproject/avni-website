---
templateKey: blog-post
title: Avni November Release
date: 2026-11-30T12:00:00.000Z
author: Avni Team
featuredpost: false
description: Programme filters in Data Entry App search, dashboard cards you can act on, a more careful Avni Autopilot, quicker sync and uploads, and a set of fixes. Here's what changed.
featuredimage:
tags:
  - release
---

## Find the right people faster in the Data Entry App

<a href="https://github.com/avniproject/avni-webapp/issues/1797" target="_blank" style="text-decoration: none; color: inherit; display: block; transition: all 0.3s ease;" onmouseover="this.style.opacity='0.95'; this.style.transform='translateY(-2px)'; this.style.boxShadow='0 8px 24px rgba(0,102,204,0.15)';" onmouseout="this.style.opacity='1'; this.style.transform='translateY(0)'; this.style.boxShadow='none';">
<div style="display: flex; gap: 40px; align-items: center; padding: 40px; margin-bottom: 20px; cursor: pointer; background: #ffffff; transition: all 0.3s ease;">
    <div style="flex: 1; min-width: 250px;">
        <img src="/img/2026-11-30-november-release/dea-programme-filter@2x.jpg"
             alt="The Data Entry App search page with a Program filter, and switches for Not enrolled in any program and Include exited">
    </div>
    <div style="flex: 1; min-width: 250px;">
        <p style="font-size: 14px; color: #0066cc; font-weight: 600; margin: 0 0 8px 0;">Search just the programme you're working on</p>
        <p style="margin: 12px 0; line-height: 1.8;">If you work across several programmes, searching in the Data Entry App used to show everyone at once. Now you can filter your search to the people enrolled in one programme, or to the people who aren't enrolled in any programme yet.</p>
        <p style="margin: 12px 0; line-height: 1.8;"><strong>Search All</strong> has also got better. It now finds names it used to miss, and it includes people who aren't enrolled anywhere. Your search filters also stay in place if you refresh the page.</p>
        <p style="margin-top: 16px; font-size: 13px; color: #0066cc; font-weight: 600; display: flex; align-items: center; gap: 6px;">→ View technical details</p>
    </div>
</div>
</a>

How each filter behaves is explained in [Program and Enrolment Filters in Search](https://avni.readme.io/docs/program-and-enrolment-filters-in-search) in the Avni docs.

---

## Dashboards you can act on, not just look at

<div style="display: flex; flex-wrap: wrap; gap: 40px; align-items: center; padding: 40px; margin-bottom: 20px; background: #ffffff;">
    <div style="flex: 1; min-width: 250px;">
        <img src="/img/2026-11-30-november-release/tap-name-opens-record.gif"
             alt="A class register on a dashboard card: searching for a student below 75% attendance, tapping her name, and her profile opening"
             style="max-height: 420px; width: auto; margin: 0 auto; display: block; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1);">
    </div>
    <div style="flex: 1; min-width: 250px;">
    <p style="font-size: 14px; color: #0066cc; font-weight: 600; margin: 0 0 8px 0;">Approve, open and move between dashboards from the cards themselves</p>
    <ul style="line-height: 1.8;">
        <li><strong>Approve or reject from a card.</strong> A card built on a custom query can now show <strong>Approve</strong> and <strong>Reject</strong> buttons, next to <em>View subject profile</em> and <em>Do visit</em>.</li>
        <li><strong>Rows that take you somewhere.</strong> On a Custom Design Card page, tapping a row can open, edit or start the record it points to.</li>
        <li><strong>Go from one dashboard to the next.</strong> A card can open another dashboard, and the filters you've already chosen come with you. <strong>Back</strong> takes you to the dashboard you came from. (<a href="https://github.com/avniproject/avni-product/issues/1915" target="_blank" style="color: #0066cc; font-weight: 500;">View technical details</a>)</li>
        <li><strong>One less step for field workers.</strong> An administrator can preset the Subject Type filter on a dashboard, so field workers don't have to choose it every time. (<a href="https://github.com/avniproject/avni-product/issues/1916" target="_blank" style="color: #0066cc; font-weight: 500;">View technical details</a>)</li>
    </ul>
    <p style="margin: 12px 0; line-height: 1.8;">An administrator sets these up in the card editor. See <a href="https://avni.readme.io/docs/offline-reports" target="_blank" style="color: #0066cc; font-weight: 500;">Offline Report Cards and Custom Dashboards</a> in the Avni docs.</p>
    </div>
</div>

---

## Minor enhancements

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 20px;">

<div style="padding: 20px; border: 1px solid #e5e7eb; border-radius: 8px;">
<p style="font-weight: 700; margin: 0 0 8px 0;">Avni Autopilot is more careful</p>
<p style="margin: 0; line-height: 1.7; color: #374151; font-size: 14px;">It checks every rule it writes before handing it over, and when it isn't sure which field you mean, it asks instead of guessing. If it can't build what you asked for, it says so clearly, and that work can't be uploaded to your organisation by mistake.</p>
</div>

<div style="padding: 20px; border: 1px solid #e5e7eb; border-radius: 8px;">
<p style="font-weight: 700; margin: 0 0 8px 0;">Search in App Designer</p>
<p style="margin: 0; line-height: 1.7; color: #374151; font-size: 14px;">Every list in App Designer now has a search box, so you can find what you need without scrolling. (<a href="https://github.com/avniproject/avni-webapp/issues/1461" target="_blank" style="color: #0066cc; font-weight: 500;">avni-webapp#1461</a>)</p>
</div>

<div style="padding: 20px; border: 1px solid #e5e7eb; border-radius: 8px;">
<p style="font-weight: 700; margin: 0 0 8px 0;">Accurate storage size</p>
<p style="margin: 0; line-height: 1.7; color: #374151; font-size: 14px;">App info now shows how much space your Avni data really takes up on the phone. (<a href="https://github.com/avniproject/avni-client/issues/2246" target="_blank" style="color: #0066cc; font-weight: 500;">avni-client#2246</a>)</p>
</div>

</div>

---

## Performance improvements

<div style="padding: 0 0 20px 0; background: #ffffff;">
    <p style="font-weight: 700; margin: 12px 0 8px 0;">Quicker sync for large areas</p>
    <p style="margin: 12px 0; line-height: 1.8;">If your catchment has a lot of records, sync is now faster. (<a href="https://github.com/avniproject/avni-client/issues/2096" target="_blank" style="color: #0066cc; font-weight: 500;">avni-client#2096</a>)</p>
    <p style="font-weight: 700; margin: 24px 0 8px 0;">Faster photo and file uploads</p>
    <p style="margin: 12px 0; line-height: 1.8;">The app now gets ready to upload 50 files at a time instead of one by one. (<a href="https://github.com/avniproject/avni-client/issues/2218" target="_blank" style="color: #0066cc; font-weight: 500;">avni-client#2218</a>)</p>
</div>

---

## Bug fixes

- Visits scheduled when you add a member to a group are now saved, and they no longer show up twice later.
- Finding a person by mobile number works again. So do custom search filters on questions with fixed answer options.
- First sync no longer fails for organisations that have a User subject type.
- In the Data Entry App, enrolling someone in a programme and opening their profile no longer fail with a server error. Also, if one programme's eligibility rule fails, the other programmes still show.
- In Camp mode, opening a shared patient whose village isn't on your phone no longer crashes the app.

---

### Share Feedback and Stay Updated!

Join our [Avni community on Discord](https://discord.gg/VRZQYdcyuG) to share your thoughts, ask questions, and get the latest updates.

Need a walkthrough or have questions? Feel free to [schedule a demo call here](https://avniproject.org/).
