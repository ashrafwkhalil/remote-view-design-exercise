# Remote View Design Exercise

This is a take-home design exercise. Read it through, then send us a design doc. The prompt is open-ended on purpose: we grade your reasoning and trade-offs, not completeness or polish.

## Submission Instructions

1. Fork this repository.
2. Add your submission to your forked repository. We recommend adding a `DESIGN.md` file at the root, but a PDF or another clear document format is also acceptable.
3. When you are ready, send us a link to your forked repository as your submission.

Submit your repository link by *[deadline]* to *[contact]*.

## Overview

Design "Remote View". Remote View is a product we want to provide to our customers, that allows them to access a video stream of their machinery using the Vention website.

Alongside all the hardware we sell, we sell a MachineMotion controller. On this controller, which is a Linux machine, we are able to run any software or server we like. Assume you can physically plug into this controller anything that you could plug into a Linux machine, including a camera.

You have:

- A MachineMotion controller available at the customer site, connected to the internet via a wireless 4G connection. A MachineMotion has access to an internal API where it can fetch its own serial number, and a certificate signed by the Vention CA authenticating that it in fact does have that serial number.
- The Vention webapp. This webapp can make authenticated requests to the Vention Customer API, which queries the Vention Customer Database.
- The Vention Customer API and Database. For a given user, this database includes information about which MachineMotion serial numbers they own.

## Context

Vention is a manufacturing-automation company. We make a full-stack platform that lets manufacturers design, program, deploy, and operate industrial equipment and robot cells from the browser, built on our own modular hardware.

Vention builds hardware, but software revenue matters just as much for any tech company, and this is a feature we would sell. We can sell it at roughly $5,000 per year, so the revenue ceiling is fixed. Running cost has to sit well under it.

At the center of a cell is the controller: a Linux machine on the factory floor that connects to the actuators, robots, and IO. Users write their automation on our platform, which runs on this box. The controller can also connect to a camera, and we receive its feed. It reaches the outside world over a plant network or a 4G SIM, often intermittently. Today there is no way to see that camera feed.

## Problem Scope

Remote View should support one camera timeline: the operator watches the live edge and can scrub back to any earlier moment, all in the same view.

Several operators can open the same camera at once.

Bonus, optional and not required: support more than one camera per controller, handled in a single Remote View.

## Constraints

- We pay for the 4G upload bandwidth, so we need to restrict those costs as much as we can.
- Seeking feels smooth.
- The machine can be offline for hours at a time, and the video footage cannot be lost.
- Scrubbing must feel instant.
- State your assumptions. We weigh them as much as the answer.

## Deliverables

Your design doc should include:

- Your assumptions, and the non-functional targets you derive from them.
- One architecture diagram, from machine to viewer.
- A deep dive on some of the key components.
- Failure modes.

## Live Session

The live session is one hour.

You will present your design for about 15 minutes. We will then probe trade-offs, failure modes, and extensions together for the rest of the session. We will push on decisions and ask you to extend your design live, so bring reasoning, not a script.
