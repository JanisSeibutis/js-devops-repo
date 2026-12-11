# Runbook

Waypoint is a link shortener deployed to Azure App Service. The pipeline targets the `JanisSeibutis` resource group, set in the GitHub Actions variable `AZURE_RESOURCE_GROUP`. The Bicep parameters use `janis` in resource names such as `app-waypoint-janis` and `log-waypoint-janis`. The `AZURE_APP_URL` variable is set to `https://app-waypoint-janis.azurewebsites.net`.

## Deploy

Push changes to `main`. **Infra and Deploy Pipeline** applies the Bicep templates to the Azure environment, builds and tests the app, and deploys it to App Service. Check that the run is green under **Actions** and that `/health` returns HTTP 200 and the new commit SHA. The pipeline skips documentation-only pushes.

## Roll back

Under **Actions**, open the last successful App Service deployment before the failure and choose **Re-run all jobs**. If the run is more than 30 days old, undo the faulty change with `git revert` and push to `main`. Check that `/health` returns HTTP 200, the restored version, and the deployed commit SHA. [GitHub's rerun instructions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/re-run-workflows-and-jobs)

## Logs

In the Azure portal, open the `JanisSeibutis` resource group, select `app-waypoint-janis`, and choose **Log stream** to see live logs. To view past HTTP and console logs, open **Logs** in the `log-waypoint-janis` Log Analytics workspace in the same resource group.

## Last tested

On 2026-11-10, a push to `main` triggered the last successful App Service deployment, which passed the `/health` check. The later App Service runs on 28 November failed. [Successful deployment](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/42883976836) · [Latest run](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/46170375148)

## Evidence

On 2026-10-24, App Service was rolled back by rerunning the deployment for commit `355a263` in GitHub Actions. The health check confirmed HTTP 200 and that commit's SHA. Its `/health` endpoint reports `status: healthy` and `version: 1.0.0`. [Rerun in GitHub Actions](https://github.com/JanisSeibutis/js-devops-repo/actions/runs/39400184661/attempts/2)

## Why it is built this way

- **Infrastructure in Bicep.** Applying the same templates on every deployment reduces the risk that manual changes leave Azure out of sync with the repository.
- **Azure sign-in via OIDC.** The pipeline uses short-lived tokens, removing the need to store a long-lived Azure client secret that could leak from GitHub.
- **The health check verifies the commit SHA.** If Azure still serves the old version after a deployment, the run fails even if `/health` returns HTTP 200.
