# CI/CD

GitHub Actions workflows in `.github/workflows/` of the main repo. Infrastructure is not provisioned by any workflow: each deploy only updates the code of a Lambda that must already exist, or syncs the built frontend into an existing bucket. See [[Lambdas]] for the modules and [[Frontend]] for the web app.

## Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `run_unit_tests.yml` (PR Unit Tests) | Pull requests to `main`; manual | Finds every `backend/<module>/` with a `tests/` folder (new modules are picked up automatically), runs each in a matrix: installs `requirements.txt` and `requirements-dev.txt`, then `pytest tests/ -v` when the module has `requirements-dev.txt` (or pytest is importable), else `python -m unittest discover -s tests`. A second job runs the frontend tests on Node 20 |
| `deploy_lambda_upload.yml` | Push to `main` touching `backend/lambda_upload/**`; manual | Runs the module's unit tests (`unittest`), packages, `aws lambda update-function-code` |
| `deploy_upload_confirmation.yml` | `backend/upload-confirmation/**` | pytest gate, package, deploy |
| `deploy_start_job.yml` | `backend/start_job/**` | pytest gate, package, deploy |
| `deploy_paint_lambda.yml` | `backend/paint/**` | pytest gate; packages for the Lambda target (`manylinux2014_x86_64`, CPython 3.12) because of the native wheels (`pydantic_core`, Pillow) and checks that the compiled extensions are present; deploy |
| `deploy_bedrock_lambda.yml` | `backend/bedrock/**` | pytest gate, package, deploy |
| `deploy_result_lambda.yml` | `backend/result/**` | pytest gate, package, deploy |
| `deploy_open_connection.yml` | `backend/lambda_open_connection/**` (**path does not exist**) | `unittest` gate, package (installs dependencies with plain `pip install -t`), deploy |
| `deploy_close_connection.yml` | `backend/close_connection/**` | `unittest` gate, package, deploy |
| `deploy-frontend.yml` | Push to `main` touching `frontend/**`; manual | `npm install` and `npm run build` (Node 20) with `VITE_API_BASE_URL` and `VITE_WS_BASE_URL`, `aws s3 sync ./dist s3://$FRONTEND_S3_BUCKET --delete`, then a CloudFront invalidation when `CLOUDFRONT_DISTRIBUTION_ID` is set |

Every Lambda deploy workflow has a `test` job that gates a `deploy` job, uses Python 3.12, assumes an IAM role through GitHub OIDC (`AWS_DEPLOY_ROLE_ARN`, region `AWS_REGION`), and calls `aws lambda wait function-updated` at the end. Workflows also trigger on changes to their own file and can be started manually (`workflow_dispatch`).

**Known issue**: the `paths` filter of `deploy_open_connection.yml` points at `backend/lambda_open_connection/**`, but the module lives in `backend/open_connection/`. Pushes that change only the module's code do not trigger this workflow; it has to be started manually until the path is corrected.

## Repository variables

| Variable | Used by |
|---|---|
| `AWS_DEPLOY_ROLE_ARN`, `AWS_REGION` | all deploy workflows |
| `LAMBDA_UPLOAD_FUNCTION_NAME`, `UPLOAD_CONFIRMATION_FUNCTION_NAME`, `START_JOB_FUNCTION_NAME`, `PAINT_FUNCTION_NAME`, `BEDROCK_FUNCTION_NAME`, `RESULT_FUNCTION_NAME`, `OPEN_CONNECTION_FUNCTION_NAME`, `CLOSE_CONNECTION_FUNCTION_NAME` | the matching Lambda deploy workflow |
| `FRONTEND_S3_BUCKET`, `VITE_API_BASE_URL`, `VITE_WS_BASE_URL` (required), `CLOUDFRONT_DISTRIBUTION_ID` (optional) | `deploy-frontend.yml` |

The deploy role's permissions (Lambda update actions; S3 sync and CloudFront invalidation for the frontend) are described in `docs/IAM-PERMISSIONS-AMD-ROLES.md` in the main repo.

## Related Pages

- [[Lambdas]] — modules deployed by these workflows
- [[Frontend]] — what `deploy-frontend.yml` publishes
- [[S3 Bucket Specification]] — the frontend hosting bucket
- [[Home]] — project overview
