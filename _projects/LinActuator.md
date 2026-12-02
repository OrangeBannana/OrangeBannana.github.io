---
layout: default
category: Simulation
title: Rope Driven Linear Actuator
math: false
image: /_images/LinAct-FinalDesign.png
---
# Overview #
This documents the design of a linear actuator for robotics applications. The primary characteristics are low cost, light weight, telescoping actuation (the actuator extends its footprint) and high speed. The base for the actuator is stacking together [Misumi SARXXX](https://us.misumi-ec.com/vona2/maker/misumi/mech/M1700000000/M1704000000/) drawer slides with custom hardware to use rope to perform actuation. The use of Misumi slides is advantageous due to their low cost in large quantities and easy availability.

The specific goals of this optimization of existing insert designs is as follows
- Eliminate the need for spring tensioning of rope
- Near 100% reliability over 1 season of use
- <13mm width per actuator stage

## Brainstorming
On a vacation initial mockups were sketched, prices were estimated, and general space constraints were evaluated in a initial CAD mockup.
<div style="width: 60%; display: flex; justify-content: space-between; margin: auto;">
<img src="/_images/LinAct-Sketch1.png" style="width: 40%;">
<img src="/_images/LinAct-Sketch2.png" style="width: 40%;">
<img src="/_images/LinAct-MockupSection.png" style="width: 40%;">
</div>


## Prototyping
The design was then iterated in PLA to adjust tolerances, rope retention, and durability. Some versions are seen here.
<img src="/_images/LinAct-Prototypes.png" style="width: 40%;">

## Testing & Validation
In order to validate the design could handle the target speeds and loads before assembling it into a robot a automated testing stand was made. This stand ran expected lifetime length tests on the slides in a matter of days, and also helped characterize the electrical, mechanical, and controls behavior of the entire system.

<div style="width: 80%; display: flex; justify-content: space-between; margin: auto;">
<img src="/_images/LinAct-TestRig.png" style="width: 60%;" >
<img src="/_images/LinAct-TestResults.png" style="width: 50%;">
</div>
*Plot shows current draw in amps vs time for one actuation*, with the target peak current draw in blue

## Final Design
The final design achieved a 99.6% reliability (actuations without catastrophic failure) in season use, and the design allowed two parallel actuators to keep a system working even if one failed. The total width was 10mm. It was made from Fiberon PA6-CF.

<img src="/_images/LinAct-FinalDesign.png" style="width: 60%;" >