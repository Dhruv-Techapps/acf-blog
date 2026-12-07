---
author: dharmesh-hemaram
date: '2026-12-07'
title: Auto Clicker Auto Fill v5.9.1
slug: 5.9.1
keywords:
  - getting started
  - install
  - recorder
  - side panel
  - fix
---

## New in This Update

A small follow-up to 5.9.0. It fixes the welcome step for new installs, so the Getting Started guide opens every time, and adds anonymous usage measurement to the side-panel recorder to show where new users get stuck. Nothing changes in how your existing automations run.

## Highlights

### 1) Getting Started Opens on Every New Install

Since 5.9.0, a new install opens the Getting Started guide so you can record your first automation straight away. On some installs the guide never appeared, and the extension logged an error in the background instead. This happened when Chrome had no window open at the moment of install: for example, when the extension arrived through Chrome sync from another computer, when it was installed by your organization's policy, or while the browser was still starting up.

The guide now opens in its own window, so it appears whether or not a Chrome window is already open. If you installed 5.9.0 and never saw it, you can open it any time from the [Getting Started docs](https://getautoclicker.com/docs/5.x/getting-started/introduction/).

### 2) Measuring the Recorder

Clicking the extension icon opens the side-panel recorder. To find out whether that actually helps people build their first automation, the recorder now sends a few anonymous usage events:

- recording started (new, or continuing an existing automation)
- recording could not start because the page cannot be recorded
- the first step of a recording was saved
- recording stopped, with the number of steps recorded
- the first automation completed after installing

These events carry only the counts and yes/no values listed above. They never include the pages you record on, what you type, or your form values, and your automations behave exactly as before.

## Good to Know

- The recorder cannot run on Chrome's own pages (such as the New Tab page or Settings) or on the Chrome Web Store. Open the site you want to automate first, then click **Start Recording**.
- If a page was already open before you installed the extension, reload it once before recording.
- Under the hood, this release also moves to newer build tooling. You should not notice any difference.

## Why This Matters

Most new installs never get as far as a working automation, and until now we couldn't see which step loses people. With these numbers, the next improvements to the recorder can target the step where people actually give up. Making sure the Getting Started guide opens for everyone is the first part of that.
