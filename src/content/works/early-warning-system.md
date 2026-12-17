---
title: "Early Warning System"
summary: "API service that watches fire hotspot feeds and sends automated alerts over email and mobile."
year: 2025
kind: "project"
category: "Spatial Alert API"
role: "Developer"
stack: ["ASP.NET", "Python", "Automation"]
featured: true
status: "internal"
---

An internal API service built to monitor fire hotspots and notify field teams early before a fire spreads.

## How it works

- **Hotspot checks** — Python jobs pull and filter incoming hotspot coordinates on a schedule, paired with an `ASP.NET` backend.
- **Automated alerts** — when a hotspot lands inside a watched area, notifications go out automatically over email and mobile.
- **Access** — internal system, not open to the public.
