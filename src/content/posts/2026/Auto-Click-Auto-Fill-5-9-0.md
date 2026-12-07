---
author: dharmesh-hemaram
date: '2026-11-23'
title: Auto Clicker Auto Fill v5.9.0
slug: 5.9.0
keywords:
  - recorder
  - recording
  - side panel
  - continue recording
  - getting started
---

## New in This Update

Recording is now the quickest way to build an automation, so this update puts it first. Clicking the extension icon opens the recorder in the Side Panel, new installs start with a Getting Started guide, and adding steps to an existing automation is now an explicit choice instead of a guess. Recording also works in embedded frames, and steps can be removed while you record.

## Highlights

### 1) The Extension Icon Opens the Recorder

Clicking the Auto Clicker AutoFill icon in the Chrome toolbar now opens the Side Panel on the **Recording** tab, ready for **Start Recording**. Before, it opened the full configuration page in a new tab.

- On pages that can't be recorded, such as Chrome's own pages or the Chrome Web Store, the icon opens the **Automations** tab instead.
- The configuration page is still one click away: right-click the page and choose **↗ Open Configuration Page**, or use **Edit Automation** next to any automation in the Side Panel.

The right-click menu has a new **☉ Recording** item that does the same thing as the icon. The **▤ Automations** item opens the Side Panel on your automations list.

### 2) Start Recording Always Creates a New Automation

Before this update, the recorder looked for an existing automation with exactly the same URL and silently added your steps to it. That was a surprise when the URL happened to match, and it could create duplicate automations when several shared a URL or the matching one was disabled.

Now the rule is simple:

- **Start Recording** on the Recording tab always creates a brand-new automation.
- To add steps to an automation you already have, open the **Automations** tab and click the **Continue Recording** button (the record icon) next to it. The Recording tab shows that automation's name, and the button reads **Continue Recording**. New steps are added to that automation and nothing else.

Continue Recording works on disabled automations too, so you can extend one before switching it on.

### 3) Remove a Step While Recording

Each recorded step in the Side Panel now has a **Remove step** (trash) button. If you click the wrong field or record an extra action, remove it on the spot instead of cleaning it up in the editor afterwards.

### 4) Recording Inside Embedded Frames

Fields and buttons inside embedded frames, such as payment forms, embedded sign-up forms and chat widgets, are now recorded into the same automation as the rest of the page. Previously each frame saved its own separate copy, so steps recorded inside a frame could end up in the wrong automation or be overwritten. Two identical-looking fields in different frames are also kept as separate steps.

### 5) A Clear Message on Pages That Can't Be Recorded

If you press **Start Recording** on a page where the recorder can't run, the Side Panel now says **Recording isn't available on this page.** and stays on Start Recording. Before, it switched to a Stop Recording screen with nothing being recorded.

### 6) Getting Started for New Installs

A fresh install now opens the Getting Started guide, with a short recorder video and a practice page, instead of the full configuration editor. You can open the guide again any time from the [Getting Started docs](https://getautoclicker.com/docs/5.x/getting-started/introduction/).

## Good to Know

- Steps are saved as you record them, so you don't lose anything if you close the Side Panel before pressing **Stop Recording**.
- If a page was already open before you installed the extension, reload it once before recording.
- Version 5.9.1 fixes a case where the Getting Started guide didn't open on some new installs.

## Why This Matters

Most people who install an auto clicker want to automate something on the page in front of them, not learn an editor first. Putting the recorder behind the icon, starting new users with a guided first recording, and making it predictable which automation your steps go into all shorten the path from installing to a working automation.

See [Recording](https://getautoclicker.com/docs/5.x/side-panel/recording/) and the [Side Panel overview](https://getautoclicker.com/docs/5.x/side-panel/overview/) for more.
