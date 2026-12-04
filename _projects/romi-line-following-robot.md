---
title: "Romi Line-Following Robot"
subtitle: "Autonomous course navigation with cascaded control"
order: 3
date: 2025-03-15
collection: projects
tech: "Python, Pololu Romi, cooperative multitasking"
github: "https://github.com/jrourke48/Mecha-01-Romi-Term-Project"
# thumbnail: /images/projects/romi.png
---
A term-long mechatronics project: assemble and program a Pololu Romi robot to
follow a line and navigate a predetermined course autonomously, as fast as
possible.

## The course

The track is a black line on a white background with five checkpoints, two cups
that each deduct five seconds from the overall time, and several other
obstacles along the way.

## Approach

Getting Romi around the track meant combining a lot of the term's material at
once:

- Sensor integration for line detection and odometry
- **Cascaded control** — an outer chassis loop wrapped around inner motor loops
- A navigation algorithm handling path planning and obstacle avoidance
- Task-oriented programming with **priority scheduling**, so time-critical work
  pre-empted everything else

Every lab and homework assignment through the term fed into the final robot,
drawing on dynamics, control theory and embedded systems.
