---
author: dharmesh-hemaram
date: '2026-12-20'
title: Auto Clicker Auto Fill v5.11.0
slug: 5.11.0
keywords:
  - side panel
  - fix
  - review
  - guides
---

## New in This Update

This release fixes two things people ran into: save messages that showed odd codes instead of words, and the side panel shortcut on browsers that don't have a side panel. It also adds new step-by-step guides to the docs. Your existing automations run as before.

## Highlights

### 1) Clear Save Messages After "Configure for this Field"

When you right-clicked a field and chose **Configure for this Field**, the confirmation that appeared after saving could show text like `automation.toast.header` instead of a real message. Nothing was wrong with your automation; the message simply appeared before its words had loaded. The options page now waits for them, so you see a normal "saved" message.

### 2) Side Panel Shortcut Works Everywhere

Some Chromium-based browsers don't support Chrome's side panel. On those, the side panel shortcut and side panel links used to do nothing. They now open the extension's options page instead, so you can still reach your automations. In Chrome, the side panel opens as before.

### 3) A Review Ask, Only for Regular Users

If Auto Clicker has been saving you time for a while, you may see one short request to leave a review on the Chrome Web Store, as a notification and as a card in the side panel. You will be asked at most twice. Choose **Write a review**, **Remind me later** or **No thanks**, and once you've reviewed or said no, it won't ask again.

### 4) New Guides in the Docs

The docs have a new **Guides** section with complete walkthroughs:

- [File Upload guide](https://getautoclicker.com/docs/5.x/guides/file-upload/) for filling upload fields with `File::`.
- [Form Autofill guide](https://getautoclicker.com/docs/5.x/guides/form-autofill/) for filling a whole form in one run.

The FAQ also has a new "New here" group with quick answers for first-time users, starting with the [Quick Q&A](https://getautoclicker.com/docs/5.x/faq/quick-qa/).

## Why This Matters

Messages that look like errors make people think their automation is broken when it isn't. Fixing them, and making the shortcut work on more browsers, means fewer moments where the extension seems to fail. The new guides are there so newcomers can get a real task working from the first try.
