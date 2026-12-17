---
title: "A Force-Sensing Shift-Cut Handle"
layout: "single"
summary: "Triggering the shift cut from how hard I pull on the shifter in an H-pattern car."
showDate: false
showReadingTime: false
showAuthor: false
hideMeta: true
date: 2026-10-01
draft: true
topic: "Development"
thumb: ""
images: []
---

**Status:** Design / bench testing · **Last updated:** <!-- Month YYYY -->

## The problem

My cars run H-pattern dog boxes. A clutchless faceplated dog box shifts hard and takes real force on the handle. To shift flat, the ECU needs a clean signal at the moment I commit to the shift. A button or a switch on the shifter is either too early or too late.

The handle also has to work in both cars next season: a G-Force GF5R in one and a Liberty Equalizer in the other, both on a Long billet H-pattern shifter with a standard Hurst 3/8-16 stick.

## Approach

Constraints I set:

- Cost-effective sensing, with no expensive calibrated load cells
- Simple machining, plus a 3D-printed version that works as a prototype
- Mechanical adjustment with a hex key is fine
- The Haltech Nexus reads the trigger directly, with minimal bench work

I first considered a spring-preloaded discrete switch. I moved to strain gauges because an H-pattern needs force sensing in both directions, push and pull. The plan is budget strain gauges in an aluminum body that can be turned and milled. They feed a Nexus analog input, and I set the thresholds in Haltech NSP. I also designed a 3D-printable, sequential-style handle around it.

<!-- Add: CAD screenshots, the gauge layout, wiring to the Nexus. -->

## Testing

<!-- Bench results: force vs. signal, repeatability, noise, threshold settings. -->

## What I learned

<!-- -->

## Next

<!-- Functional prototype, then in-car testing. -->
