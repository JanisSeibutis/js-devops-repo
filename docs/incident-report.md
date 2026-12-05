# Incident report

On 23 November 2026, the first Waypoint rollout to Azure Container Apps failed because the deployment step was missing a required environment variable. The failure delayed the rollout by about six minutes from detection to verified recovery. User-facing impact is unknown.

## Timeline

All times are Stockholm time (CET) on 23 November 2026.

- **18:50:44** — Commit `e95c292` introduced the Container Apps deployment workflow. [Initial commit](https://github.com/JanisSeibutis/js-devops-repo/commit/e95c292)
- **18:50:49** — GitHub Actions started the first rollout. [Initial run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)
- **18:51:49** — The deployment step logged Bicep error `BCP427` for the missing `ALERT_EMAIL` variable and stopped the rollout. [Failure log](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)
- **18:55:52** — Commit `4e34c0a` mapped `ALERT_EMAIL` into the Azure deployment step. [Fix commit](https://github.com/JanisSeibutis/js-devops-repo/commit/4e34c0a)
- **18:55:56** — GitHub Actions started the rollout with the corrected workflow. [Retry](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232925123)
- **18:58:09** — The deployment workflow completed successfully, including the smoke test against the new revision. [Successful run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232925123)

## Cause

The new workflow ran the Bicep deployment with a parameter file that read `ALERT_EMAIL` from the process environment. The workflow omitted the mapping from the GitHub Actions repository variable to the deployment step's environment. There was no earlier check for the required variable, so the first failure appeared when Azure CLI processed the Bicep parameters. The deployment log reported `Error BCP427: Environment variable "ALERT_EMAIL" does not exist and there's no default value set.` [Failure log](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)

## Explanations ruled out

The GitHub Actions step results from the failed run provided the checks below.

- **Azure login blocked the deployment.** A failed Azure login would mark the login step as failed. It succeeded, which rules out failure at login. [Initial run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)
- **The container image failed to build or push.** Either failure would mark the corresponding image step as failed. Both steps succeeded, so neither blocked the rollout. [Initial run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)
- **The new revision failed its smoke test.** That would require the test to run and report a failure. The step was skipped because deployment had already failed, so the smoke test could not have caused the failed run. [Initial run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417)

The failed deployment step reported that Bicep could not read `ALERT_EMAIL`. After the workflow passed the variable into that step, the deployment and smoke test both succeeded. [Failure log](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417) · [Successful run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232925123)

## Improvement, measured

I mapped `vars.ALERT_EMAIL` into the deployment step's environment. Before the fix, **0 of 1** rollout attempts succeeded and the smoke test was skipped. On the first run after the fix, **1 of 1** rollout attempts succeeded and the smoke test passed. These counts cover the two runs around the fix. [Fix commit](https://github.com/JanisSeibutis/js-devops-repo/commit/4e34c0a) · [Before](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232029417) · [After](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232925123)

## What I am doing about it

- **Done on 23 November** — Passed `vars.ALERT_EMAIL` into the deployment step and verified the fix with a successful rollout and smoke test. [Fix commit](https://github.com/JanisSeibutis/js-devops-repo/commit/4e34c0a) · [Successful run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/45232925123)
- **Pending, proposed for completion before the next Container Apps rollout** — Add a check before the image build that fails if `ALERT_EMAIL` is missing or empty and prints the variable name. Verify it with two workflow runs. The run without the variable must stop before building or pushing the image, and the run with the variable configured must proceed to deployment and pass the smoke test.

## AI support

AI helped interpret Bicep error `BCP427` and pointed to the workflow fix. The deployment step needed to pass the repository variable `vars.ALERT_EMAIL` as `ALERT_EMAIL`. The retry confirmed the fix when both the deployment and the smoke test passed.
