---
title: "Beans Run - ☕"
date: 2026-12-12
draft: false
taxonomies:
  categories: ["runs"]
extra:
  hide_table_of_contents: true
  garmin_activity_id: 25375062082
  distance_km: 3.08
  duration: "15:45"
  pace_per_km: "5:07"
  elevation_gain_m: 35
  mermaid: true
  hr_zones:
    - { zone: 5, name: "Maximum", pct: 0.0 }
    - { zone: 4, name: "Threshold", pct: 0.0 }
    - { zone: 3, name: "Aerobic", pct: 0.0 }
    - { zone: 2, name: "Easy", pct: 10.9 }
    - { zone: 1, name: "Warm Up", pct: 89.1 }
  intervals:
    - { lap: 1, distance_km: "1.00", duration: "4:52", pace: "4:52" }
    - { lap: 2, distance_km: "1.00", duration: "5:04", pace: "5:04" }
    - { lap: 3, distance_km: "1.00", duration: "5:22", pace: "5:22" }
    - { lap: 4, distance_km: "0.08", duration: "0:26", pace: "5:30" }
---
Need food, need more runs. Stiffer than a twig.

{{ <gallery page={page} /> }}

| Stat | Value |
|------|-------|
| Distance | 3.08 km |
| Duration | 15:45 |
| Pace | 5:07 /km |
| Elevation Gain | 35 m |

## Route

{{ <image path="/runs/maps/25375062082.svg" width={640} /> }}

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
    x-axis ["1 · 1.00 km", "2 · 1.00 km", "3 · 1.00 km", "4 · 0.08 km"]
    y-axis "min/km" 0 --> 6
    bar [4.874, 5.074, 5.359, 5.505]
{% </mermaid> %}

## Heart Rate Zones

{% <mermaid> %}
xychart horizontal
    title "Time in Heart Rate Zones (%)"
    x-axis ["Zone 5 Maximum", "Zone 4 Threshold", "Zone 3 Aerobic", "Zone 2 Easy", "Zone 1 Warm Up"]
    y-axis "%" 0 --> 100
    bar [0.0, 0.0, 0.0, 10.9, 89.1]
{% </mermaid> %}
