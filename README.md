# Toel

**Cost and reliability analysis for GitLab CI/CD**

How much extra compute would you spend to get test results seven minutes sooner? I built Toel to help engineers weigh decisions like this before merging a pipeline change.

Toel compares two versions of a `.gitlab-ci.yml` file. It flags issues such as jobs that run on unrelated changes, tests that wait for unnecessary dependencies and production deployments that lack an approval step.

## When faster costs more

Imagine a team splitting a single test job across three identical runners. In this example, all three jobs start together.

| Test configuration | Time until results | Total runner time |
| --- | ---: | ---: |
| One 12-minute job | 12 minutes | 12 minutes |
| Three parallel 5-minute jobs | 5 minutes | 15 minutes |

The team gets feedback **7 minutes sooner** and uses **25% more runner time**. Toel shows both figures so the reviewer can decide whether the faster feedback is worth the extra compute.

## How Toel assesses a change

Toel uses deterministic rules to analyse pipeline configuration. Where historical job timings are available, it uses them to estimate how a change could affect runtime and cost. If the evidence is too limited, Toel marks the estimate as inconclusive.

---

**Project status** · In development. This repository contains the public overview. The application source code is private.
