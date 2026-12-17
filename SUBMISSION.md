# Crossgrain

**An apparent winner changes when students ask who was counted.**

Track: App/Software Development

## Why this problem
A learner can calculate a percentage correctly and still choose the wrong comparison. Crossgrain opens with an apparently simple choice between two tutoring programs. B has a six-point lead. Revealing the group sizes shows that A led in both subgroups. The learner can investigate the reversal before meeting a second problem.

## What it does
Choose a program, reveal the groups and move the common beginner share from 0 to 100%. Compare the pooled rates with the weighted ones. Then test the idea on two bus routes where one performs better in rain and the other in dry weather.

## How it works
The lab keeps successes and enrollments as counts. A has 9/10 returning and 63/90 beginning students completing the course; B has 72/90 and 6/10. Pooled rates are 72% and 78%. At a common 50/50 mix they are 80% and 70%. JavaScript recalculates the bars directly from those counts.

## Challenge and result
The central design problem was making a reversal surprising without suggesting that standardized rates prove causality. The first choice gives a hint, not a grade. In the second task a weighted answer must be computed; reusing the first guess is not a strategy.

## Limits and next test
All cohorts are fictional. This is a short reasoning lab, not evidence about actual schools. Future work would test whether students can explain the difference between raw and standardized comparisons on an unseen example one week later.

## Tools and attribution
The prototype runs in a browser with plain HTML, CSS and JavaScript. Its examples are synthetic. An OpenAI Dot AI agent drafted the design, application code, examples, tests, presentation materials and entry text. Playwright and Chromium exercised the local build; the silent walkthrough uses captured app states with edited timing, captions and a pointer added using Pillow and FFmpeg. No hosted AI inference, private user data or external application libraries are required at runtime.
