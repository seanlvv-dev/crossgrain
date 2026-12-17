# Crossgrain

An apparent winner changes when students ask who was counted.

## Run locally
Extract this folder first. Double-click **index.html** in a current Chrome or Edge browser. No installation, keys or server are required. To publish the demo separately, serve only index.html as a static page on an approved host. For a local HTTP preview, run the following in this folder, then open http://127.0.0.1:8000/ :

```sh
python -m http.server 8000 --bind 127.0.0.1
```

## Reproduce the example

Choose a program, reveal the groups and move the common beginner share from 0 to 100%. Compare the pooled rates with the weighted ones. Then test the idea on two bus routes where one performs better in rain and the other in dry weather.

## Implementation

The lab keeps successes and enrollments as counts. A has 9/10 returning and 63/90 beginning students completing the course; B has 72/90 and 6/10. Pooled rates are 72% and 78%. At a common 50/50 mix they are 80% and 70%. JavaScript recalculates the bars directly from those counts.

All program source is in index.html. Open checks.html via the same local HTTP origin to run the logic checks. The tests use fixed expressions and an isolated frame; the main application does not execute user-supplied code. VERIFICATION.txt lists observations, assertions and demo actions. The preview is a screenshot of the application. demo.mp4 (54 seconds) is a silent, captioned walkthrough edited from real interactions in the local prototype.

## Boundaries

All cohorts are fictional. This is a short reasoning lab, not evidence about actual schools. Future work would test whether students can explain the difference between raw and standardized comparisons on an unseen example one week later.

This build and its supporting materials were drafted by an OpenAI Dot AI agent. Human review is required. No public deployment, registration, validation by an organizer or real-world outcome is claimed.
