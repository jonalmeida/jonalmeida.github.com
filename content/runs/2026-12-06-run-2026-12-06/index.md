---
title: "Toronto - Easy Run"
date: 2026-12-06
draft: false
taxonomies:
  categories: ["runs"]
extra:
  hide_table_of_contents: true
  garmin_activity_id: 25314699616
  distance_km: 3.64
  duration: "20:10"
  pace_per_km: "5:32"
  elevation_gain_m: 22
  mermaid: true
  hr_zones:
    - { zone: 5, name: "Maximum", pct: 0.0 }
    - { zone: 4, name: "Threshold", pct: 0.0 }
    - { zone: 3, name: "Aerobic", pct: 0.0 }
    - { zone: 2, name: "Easy", pct: 0.0 }
    - { zone: 1, name: "Warm Up", pct: 100.0 }
  intervals:
    - { lap: 1, distance_km: "1.00", duration: "5:04", pace: "5:04" }
    - { lap: 2, distance_km: "0.86", duration: "4:56", pace: "5:43" }
    - { lap: 3, distance_km: "1.00", duration: "5:49", pace: "5:49" }
    - { lap: 4, distance_km: "0.77", duration: "4:21", pace: "5:37" }
---
Forgot to track the first 10 mins. 🤦

Easy run back in after a 30+ min Stretch because I was ready for a painful run after sitting on my rump for two weeks.

| Stat | Value |
|------|-------|
| Distance | 3.64 km |
| Duration | 20:10 |
| Pace | 5:32 /km |
| Elevation Gain | 22 m |

## Route

{{ <image path="/runs/maps/25314699616.svg" width={640} /> }}

## Intervals

{% <mermaid labels="mm:ss"> %}
---
config:
  xyChart:
    showDataLabel: true
    height: 330
---
xychart horizontal
    title "Pace per Interval (min/km)"
    x-axis ["1 · 1.00 km", "2 · 0.86 km", "3 · 1.00 km", "4 · 0.77 km"]
    y-axis "min/km" 0 --> 6
    bar [5.067, 5.720, 5.812, 5.614]
{% </mermaid> %}

## Heart Rate Zones

{% <mermaid> %}
xychart horizontal
    title "Time in Heart Rate Zones (%)"
    x-axis ["Zone 5 Maximum", "Zone 4 Threshold", "Zone 3 Aerobic", "Zone 2 Easy", "Zone 1 Warm Up"]
    y-axis "%" 0 --> 100
    bar [0.0, 0.0, 0.0, 0.0, 100.0]
{% </mermaid> %}
