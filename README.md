# Toel

**Cost and reliability analysis for GitLab CI/CD**

A five-minute pipeline can use more runner time than a twelve-minute one. I built Toel to help engineers see trade-offs like this before they merge a change.

Toel checks `.gitlab-ci.yml` for wasted work and deployment risks. It shows which jobs are affected, explains the evidence and suggests what to fix first.

**[Try the live analyser at toel.app](https://toel.app/#analyzer)** · Use a sample pipeline without signing in or connecting GitLab.

## Try it with Terraform

Two changes land on `main` a few seconds apart. Could both pipelines try to deploy to production at the same time?

1. Open the [analyser](https://toel.app/#analyzer) and choose **Terraform (Messy)** from the sample menu.
2. Select **Analyze**. If prompted, choose **GitLab.com shared runners (SaaS)** and select **Save my answer**.
3. Find **R039** in the report. The `terraform-apply` job targets production, but nothing in the YAML makes the second deployment wait.
4. Add `resource_group: production` just below `stage: apply` at the same indentation. Select **Analyze** again.

```diff
 terraform-apply:
   image: hashicorp/terraform
   stage: apply
+  resource_group: production
```

**The high-severity finding disappears.** Five other findings remain, including the unpinned Terraform image.

GitLab runs jobs in the same [resource group](https://docs.gitlab.com/ci/resource_groups/) one at a time within a project. The trade-off is that a deployment may have to wait.

The original YAML shows that overlap was possible. To check whether it actually happened, compare the start and finish times of past deployments.

## When faster costs more

Suppose a team splits one test job across three identical runners and all three jobs start together.

| Test configuration | Time to results | Total runner time |
| --- | ---: | ---: |
| One 12-minute job | 12 minutes | 12 minutes |
| Three parallel 5-minute jobs | 5 minutes | 15 minutes |

The team gets feedback **7 minutes sooner** and uses **25% more runner time**. Over 100 runs, that adds up to **5 extra runner hours**.

That might be worth it when developers are waiting to merge. For a nightly check that already finishes well before anyone needs the results, I’d keep the single job.

## How Toel assesses a change

```mermaid
flowchart LR
    config["GitLab CI configuration"] --> jobs["Jobs and dependencies"]
    jobs --> checks["Rule checks"]
    jobs --> cost["Cost assessment"]
    history["Optional job history"] --> cost
    checks --> report["Prioritised findings"]
    cost --> report
```

Toel applies deterministic rules to the pipeline configuration. It flags jobs that run on unrelated changes and tests that wait for unnecessary dependencies. It can also compare two versions of `.gitlab-ci.yml` to identify issues introduced by a change.

When GitLab history is available, Toel uses job durations, retries and queue times to refine its estimates. In the Terraform sample, the YAML reveals a deployment risk but gives no measured job durations. Toel explains why it cannot give a reliable monthly cost figure.

## Using your own configuration

Remove secrets and sensitive project details before pasting YAML. Toel redacts known secret patterns before saving reports, but pattern matching can miss credentials. Saved reports include the redacted YAML, findings and metrics. [Read about data handling](https://toel.app/#data-handling).

## Project status

The [public analyser](https://toel.app/#analyzer) is live. The GitLab merge request bot and team features have an [early access waiting list](https://toel.app/#mr-bot).

Built by [@SusanaCodes](https://github.com/SusanaCodes). This repository documents Toel. The application source code is private.
