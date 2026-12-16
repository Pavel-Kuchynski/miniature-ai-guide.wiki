# CI/CD

[GitHub Actions](https://github.com/Pavel-Kuchynski/miniature-ai-guide/tree/main/.github/workflows) tests the application and deploys all six stacks from the [Python CDK app](https://github.com/Pavel-Kuchynski/miniature-ai-guide/tree/main/infra). CI uses Python 3.12 and Node.js 24.

## Pull request checks

| Workflow | Checks |
|---|---|
| `run_unit_tests.yml` | Discovers backend modules with tests and runs each separately. Also runs the frontend tests. |
| `lint.yml` | Runs Ruff for Python and actionlint for GitHub Actions. |
| `infra_ci.yml` | For changes to infrastructure, frontend or packaged backend modules, builds the frontend with placeholders, tests the stacks, runs CDK synth and reports cdk-nag findings. The diff job uses the OIDC role in `CDK_DIFF_ROLE_ARN` when available. |

## Deployment

[`deploy.yml`](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/.github/workflows/deploy.yml) runs on pushes to `main` that change backend, frontend, infrastructure or the workflow itself, excluding Markdown files. It also supports manual dispatch. Only `main` can deploy, through the `dev` environment.

1. Run backend, frontend and infrastructure tests. The deploy job requires all three to pass.
2. Build a placeholder frontend so CDK can load `frontend/dist`. Assume the AWS deployment role through GitHub OIDC.
3. Deploy Foundation, API, WebSocket API, Pipeline and Monitoring. CDK packages the eight [[Lambdas]] with pip for CPython 3.12 on `manylinux2014_x86_64`. CloudFormation assigns their physical names.
4. Read `ApiUrl` and `WebSocketApiUrl` from stack outputs. Rebuild the [[Frontend]] with those endpoints and the Cognito settings.
5. Deploy `FrontendStack` to publish the rebuilt site to the private S3 bucket and invalidate CloudFront.

## Configuration

| Source | Settings |
|---|---|
| GitHub Actions secrets | `CDK_DEPLOY_ROLE_ARN`, `CDK_DIFF_ROLE_ARN` |
| Repository variables | `AWS_REGION`, `FRONTEND_ORIGIN`, `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_ID`, `COGNITO_HOSTED_UI_DOMAIN`, `FRONTEND_REDIRECT_URLS`, `OPENAI_SECRET_NAME` |
| AWS Secrets Manager | The Paint Lambda reads `OPENAI_API_KEY` from the secret named by `OPENAI_SECRET_NAME`. |

CDK wires the queues, buckets and function references. See the [infrastructure README](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/infra/README.md) for account setup and [IAM permissions](https://github.com/Pavel-Kuchynski/miniature-ai-guide/blob/main/docs/IAM-PERMISSIONS-AND-ROLES.md) for role details.

## Related Pages

- [[Lambdas]]
- [[Frontend]]
- [[S3 Bucket Specification]]
- [[SQS Queue Specification]]
- [[Home]]
