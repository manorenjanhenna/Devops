# GitLab CI/CD Pipeline Example

This repository includes a sample `.gitlab-ci.yml` pipeline demonstrating key GitLab CI/CD keywords.

## Keywords Used

- `stages`
  - Defines the pipeline stage order. Here, the stages are `build`, `test`, and `deploy`.

- `stage`
  - Assigns a job to one of the pipeline stages. Each job runs in the defined stage order.

- `script`
  - Contains the shell commands executed by the job. Each job uses `script` to simulate build, test, or deploy tasks.

- `variables`
  - Defines reusable values for the pipeline. This example uses `APP_ENV` and `BUILD_IMAGE`.
  - `APP_ENV` is used inside job scripts as an environment variable.

- `tags`
  - Ensures jobs run on runners with matching tags. This example uses the `gitlab-runner` tag.

- `artifacts`
  - Stores generated files so they are preserved after a job finishes.
  - `paths` lists the files and directories that are saved as artifacts.
  - Later jobs can access artifacts from earlier stages when `dependencies` are declared or when the pipeline downloads artifacts from previous stages.
  - `expire_in` controls how long GitLab keeps those artifact files.

## Pipeline Flow

1. `build_job` runs in the `build` stage.
2. `test_job` runs in the `test` stage after the build completes.
3. `deploy_job` runs in the `deploy` stage after testing completes.

> Note: Grant access to the GitLab user `jomvarghese1` from your GitLab project settings.
