# Miniature AI Guide — Wiki

AI-powered tool that generates painting guides for miniature models. Users upload 4 reference images; the system produces a structured step-by-step PDF painting plan using generative AI. Built on AWS serverless architecture.

Documentation for this project is kept here in the wiki instead of Confluence — all development context (architecture, decisions, planning) should live in these pages, alongside [Issues](../../issues) for task tracking.

## Architecture (planned)

```
                 ┌──────────────┐
                 │   Frontend   │
                 │ (S3 hosting) │
                 └──────┬───────┘
                        │
                        │
         ┌──────────────┼──────────────┐
         │                             │

UPLOAD FLOW                    GENERATION FLOW

         ▼                             ▼
API Gateway + Cognito        API Gateway + Cognito
         │                             │
         ▼                             ▼
Lambda: presigned URL        Lambda: start job
         │                             │
         ▼                             ▼
   S3 (upload images)        Step Functions workflow
                                         │
                         ┌───────────────┼───────────────┐
                         ▼               ▼               ▼
                    Bedrock AI     Validate JSON     PDF Lambda
                         │                               │
                         └───────────────┬───────────────┘
                                         ▼
                                      S3 output
```

## Planned repository structure

```
miniature-ai-guide/
│
├── frontend/
├── backend/
│   ├── lambda/
│   ├── services/
│   └── step_functions/
│
├── infra/
│   ├── terraform/ (или cdk)
│
├── docs/
│   ├── architecture.md
│   ├── api.md
│   ├── workflow.md
│
└── README.md
```

## Current status

The repo is early-stage: only the upload-URL Lambda (`backend/lambda_upload`) is implemented. Other pieces (frontend, generation Lambda, Step Functions workflow, PDF Lambda, infra-as-code) do not exist yet.

## Pages

- [[High Level Design]] — detailed architecture: components, data flow, design trade-offs, and open risks
- [[Data Model]] — DynamoDB table schema, access patterns, TTL strategy, and billing mode
- [[Lambdas]] — Lambda function index, one page per Lambda (implemented and planned)
- *Backend* — planned page, not yet created; will hold per-module docs for non-Lambda backend pieces once written.
