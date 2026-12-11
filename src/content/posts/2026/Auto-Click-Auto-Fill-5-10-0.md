---
author: dharmesh-hemaram
date: '2026-12-11'
title: Auto Clicker Auto Fill v5.10.0
slug: 5.10.0
keywords:
  - file upload
  - step value
  - fix
---

## New in This Update

This release adds a way to fill upload fields automatically with the new `File::` step value. It also fixes a few errors that were reported when nothing was wrong. Your existing automations run as before.

## Highlights

### 1) Upload a File with File::

Put `File::` and a link to the file in a step's value, and point the step at the upload field. The extension downloads the file and attaches it as if you had picked it yourself.

```text
Element Finder: //input[@type="file"]
Value:          File::https://example.com/photo.png
```

It works with "Choose file" inputs and with drag-and-drop boxes, and you can attach several files at once on fields that accept more than one. Files can be up to 25 MB. See the [File docs](https://getautoclicker.com/docs/5.x/step-value/file/) for details.

### 2) Fewer False Errors

- A step waiting for an element now reports "element not found" once per page, not on every try.
- Cancelled requests and a full disk are no longer reported as crashes.
- For Free users, the ad on the options page no longer changes every 30 seconds.

## Good to Know

- The file link must download the file directly when opened. Links that need you to be signed in won't work.
- Browsers don't let extensions read a file from your computer by its path, so a link is how you supply the file.
