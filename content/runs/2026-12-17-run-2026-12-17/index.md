---
title: "Calgary - Easy Run"
date: 2026-12-17
draft: false
taxonomies:
  categories: ["runs"]
extra:
  hide_table_of_contents: true
  garmin_activity_id: 25428454029
  distance_km: 5.51
  duration: "31:02"
  pace_per_km: "5:38"
  elevation_gain_m: 60
  mermaid: true
  hr_zones:
    - { zone: 5, name: "Maximum", pct: 0.0 }
    - { zone: 4, name: "Threshold", pct: 0.0 }
    - { zone: 3, name: "Aerobic", pct: 0.0 }
    - { zone: 2, name: "Easy", pct: 1.7 }
    - { zone: 1, name: "Warm Up", pct: 98.3 }
  intervals:
    - { lap: 1, distance_km: "1.00", duration: "5:33", pace: "5:33" }
    - { lap: 2, distance_km: "0.78", duration: "4:27", pace: "5:42" }
    - { lap: 3, distance_km: "1.00", duration: "5:49", pace: "5:49" }
    - { lap: 4, distance_km: "1.00", duration: "5:43", pace: "5:43" }
    - { lap: 5, distance_km: "1.00", duration: "5:35", pace: "5:35" }
    - { lap: 6, distance_km: "0.73", duration: "3:54", pace: "5:23" }
---
It's too warm for what I've brought to wear.

{{ <gallery page={page} /> }}

| Stat | Value |
|------|-------|
| Distance | 5.51 km |
| Duration | 31:02 |
| Pace | 5:38 /km |
| Elevation Gain | 60 m |

## Route

{{ <image path="/runs/maps/25428454029.svg" width={640} /> }}

## Intervals

{% <mermaid labels="mm:ss"> %}
---
config:
  xyChart:
    showDataLabel: true
    height: 400
---
xychart horizontal
    title "Pace per Interval (min/km)"
    x-axis ["1 · 1.00 km", "2 · 0.78 km", "3 · 1.00 km", "4 · 1.00 km", "5 · 1.00 km", "6 · 0.73 km"]
    y-axis "min/km" 0 --> 6
    bar [5.550, 5.699, 5.824, 5.722, 5.582, 5.377]
{% </mermaid> %}

## Heart Rate Zones

{% <mermaid> %}
xychart horizontal
    title "Time in Heart Rate Zones (%)"
    x-axis ["Zone 5 Maximum", "Zone 4 Threshold", "Zone 3 Aerobic", "Zone 2 Easy", "Zone 1 Warm Up"]
    y-axis "%" 0 --> 100
    bar [0.0, 0.0, 0.0, 1.7, 98.3]
{% </mermaid> %}
