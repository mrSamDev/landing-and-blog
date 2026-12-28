---
title: adb-devices
description: Leases real Android phones to AI agents, builds and installs apps, drives the UI and returns evidence tied to a commit.
publishDate: 'Dec 28 2026'
isPublished: true
tags:
  - DevTool
  - AI
seo:
  image:
    src: /sijo-preview.jpg
    alt: adb-devices project preview
---

![Python](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/fastapi-REST-009688?logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-tools-6E56CF)
![GitHub](https://img.shields.io/badge/github-adb--devices-181717?logo=github)

**Project Overview**

adb-devices leases real Android phones to AI agents. An agent reserves a device, queues a build of a commit, installs the APK, drives the UI by test ID, and gets back evidence (screenshots, logcat, crash markers, image diffs) tied to a build ID and commit SHA. It is infrastructure, not an agent. There is no model inside. It says yes or no, then shows its work. Tools ship over MCP so agents call them directly.

## Why

Automated UI testing usually means hand-managing emulators and adb. adb-devices drops that overhead. Agents request a device, run their steps, and grab artifacts. The farm handles the plumbing and returns proof tied to the exact commit that was tested.

## Key Features

- Reserve a phone by device ID, or state requirements and let the scheduler pick
- Queue a build of a commit, poll it, install the APK and launch
- Drive the app by test ID instead of guessing pixel coordinates
- Screenshot the whole screen or crop to one element, diff before and after
- Read logcat with secrets already scrubbed, catch crashes and ANRs
- Releasing a phone restores overridden font scale and density and clears app state
- Each server is scoped to the caller that started it, so sessions stay isolated

## MCP Tool Families

- `device.*` reserves, heartbeats and releases
- `app.*` builds, installs, launches, stops and resets
- `ui.*` opens deep links, taps, swipes, types, presses back, waits on conditions
- `diag.*` and `evidence.*` return redacted logs, crash markers and image diffs

## Built With

- Python 3.11+
- FastAPI for REST
- MCP for the tools agents call
- SQLite for state, in-process workers for builds and jobs
- adb for device control

No Redis, no Celery, no cluster to babysit.

## Links

- GitHub: https://github.com/mrSamDev/adb-devices
- Live: https://mrsamdev.github.io/adb-devices/
