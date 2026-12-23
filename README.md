# CloudFormation Nested Stack Template : Amplify Frontend Deploy

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-amplify-frontend-deploy/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/97acd65c8ecf0b236f58712ef59550bd/raw/cfn-nested-aws-amplify-frontend-deploy.json)](https://gist.github.com/subhamay-bhattacharyya/97acd65c8ecf0b236f58712ef59550bd)

---
This repository contains a nested CloudFormation template that creates an AWS Amplify application for manual (zip) deployments, with a branch and an optional custom domain. The Amplify app is not connected to a Git repository: built frontend code is uploaded as a `.zip` to the branch with the included deploy script.

## Overview

The template is a **nested stack template**, so it can be invoked from a parent/root CloudFormation stack or deployed directly. It creates:

- An `AWS::Amplify::App` with the `WEB` platform, configured as a single-page app (unknown paths are rewritten to `/index.html`)
- An `AWS::Amplify::Branch` (the deployment branch, `PRODUCTION` stage)
- An optional `AWS::Amplify::Domain` that maps the branch to a custom domain or subdomain (created only when `DomainName` is set)
- Optional HTTP basic authentication on the branch (created only when `EnableBasicAuth` is `true`)

## Repository Layout

```text
cloudformation/
├── template.yaml          # Main nested stack template (Amplify app, branch, optional domain)
├── nested/
│   └── amplify-app.yaml   # Copy of the template for parent stacks that reference it as a nested stack
├── parameters.json        # Parameter values used for deployment (AmplifyAppName, BranchName)
└── stack-config.json      # Stack name, template file and parameter file used for deployment
scripts/
└── deploy-amplify-zip.sh  # Uploads a built .zip to an Amplify branch
```

## Parameters

| Parameter | Type | Default | Description |
| --------- | ---- | ------- | ----------- |
| `AmplifyAppName` | String | `my-amplify-app` | Name of the Amplify application |
| `BranchName` | String | `main` | Branch that zip deployments are published to |
| `DomainName` | String | `aws-projects.site` | Optional custom domain. Leave empty to skip the domain. |
| `SubDomainPrefix` | String | `myapp` | Subdomain prefix for the branch (for example `www`). Use an empty string for the root domain. |
| `EnableBasicAuth` | String | `false` | Protect the branch with HTTP basic authentication (`true` or `false`) |
| `BasicAuthUsername` | String | `admin` | Basic auth username (used only when `EnableBasicAuth` is `true`) |
| `BasicAuthPassword` | String | `""` | Basic auth password, hidden in the console (required when `EnableBasicAuth` is `true`) |

A template rule (`BasicAuthPasswordRequired`) blocks deployment when `EnableBasicAuth` is `true` and `BasicAuthPassword` is empty.

## Outputs

| Output | Description |
| ------ | ----------- |
| `AppId` | Amplify App ID (used by the zip deploy script) |
| `AppArn` | Amplify App ARN |
| `DefaultDomain` | Default Amplify domain for the app |
| `BranchUrl` | URL of the deployment branch, `https://<BranchName>.<DefaultDomain>` |
| `CustomDomainUrl` | Custom domain URL (only when `DomainName` is set) |

## Usage

### 1. Deploy the Stack

Using the values in `cloudformation/parameters.json`:

```bash
aws cloudformation create-stack \
  --stack-name cfn-nested-aws-amplify-frontend-deploy-stack \
  --template-body file://cloudformation/template.yaml \
  --parameters file://cloudformation/parameters.json

aws cloudformation wait stack-create-complete \
  --stack-name cfn-nested-aws-amplify-frontend-deploy-stack
```

To enable basic auth or set a custom domain, pass the values explicitly:

```bash
aws cloudformation create-stack \
  --stack-name cfn-nested-aws-amplify-frontend-deploy-stack \
  --template-body file://cloudformation/template.yaml \
  --parameters \
    ParameterKey=AmplifyAppName,ParameterValue=my-frontend \
    ParameterKey=BranchName,ParameterValue=main \
    ParameterKey=DomainName,ParameterValue=example.com \
    ParameterKey=SubDomainPrefix,ParameterValue=www \
    ParameterKey=EnableBasicAuth,ParameterValue=true \
    ParameterKey=BasicAuthUsername,ParameterValue=admin \
    ParameterKey=BasicAuthPassword,ParameterValue='change-me'
```

### 2. Build the Frontend Zip

The archive must contain `index.html` at its root:

```bash
(cd build && zip -qr ../app.zip .)
```

### 3. Deploy the Zip

Get the App ID from the stack outputs, then run the deploy script:

```bash
APP_ID=$(aws cloudformation describe-stacks \
  --stack-name cfn-nested-aws-amplify-frontend-deploy-stack \
  --query 'Stacks[0].Outputs[?OutputKey==`AppId`].OutputValue' \
  --output text)

scripts/deploy-amplify-zip.sh "$APP_ID" main app.zip
```

The script:

1. Calls `aws amplify create-deployment` to get a pre-signed upload URL
2. Uploads the zip to that URL with `curl`
3. Calls `aws amplify start-deployment` to publish it to the branch

AWS credentials and region come from the usual AWS CLI settings (`AWS_PROFILE`, `AWS_REGION`, and so on).

### 4. Reference from a Parent Stack

To use the template as a nested stack, upload it to S3 and reference it with `TemplateURL`:

```yaml
AmplifyNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/amplify-app.yaml
    Parameters:
      AmplifyAppName: !Ref AmplifyAppName
      BranchName: main
      DomainName: ""
      EnableBasicAuth: "false"

Outputs:
  AppId:
    Value: !GetAtt AmplifyNestedStack.Outputs.AppId
  BranchUrl:
    Value: !GetAtt AmplifyNestedStack.Outputs.BranchUrl
```

## Best Practices Implemented

- ✅ Manual (zip) deployments, with no Git repository connected to the app
- ✅ Single-page app rewrite rule (unknown paths served from `index.html`)
- ✅ Optional HTTP basic authentication, with a rule that requires a password when it is enabled
- ✅ Optional custom domain and subdomain mapping
- ✅ Sensitive values (`BasicAuthPassword`) hidden with `NoEcho`
- ✅ Tags on the Amplify app (`Name`, `ManagedBy`) and branch (`Branch`)
- ✅ Export values (`AppId`, `BranchUrl`, and so on) for cross-stack references

## License

MIT
