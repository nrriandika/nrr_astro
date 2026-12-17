---
title: "From geomatics to software, then back to spatial data"
description: "Why spending my first few years as a regular programmer changed how I work with GIS and spatial databases."
date: 2026-12-15
tags: ["geospatial", "databases", "career"]
---

I studied geomatics and geodesy in school—lots of coordinate systems, surveying math, and spatial analysis. Then, right after graduating, I took a detour and worked as a regular software developer instead.

For a few years my day-to-day had very little to do with desktop GIS. I was designing relational tables, writing backend endpoints in C# and PHP, pulling telemetry from field sensors, and fixing broken scripts in production.

When I eventually moved back into GIS as a geospatial database and data engineer, that detour turned out to be the most useful thing I could have done:

- **Most spatial bugs are just data bugs.** Bad SRIDs, sloppy table schemas, missing spatial indexes, or unvalidated geometries cause far more trouble than the map UI at the end.
- **Scripts beat manual clicks.** If you have to clean or reproject a dataset more than twice, putting it in SQL or Python means you can actually review it and run it again next month without guessing which buttons you clicked.
- **Speaking both sides helps.** GIS analysts and backend developers often talk past each other. Knowing what a datum shift is *and* knowing how an API queries Postgres saves everyone time.

This site is mostly a place to keep notes from working across both sides.
