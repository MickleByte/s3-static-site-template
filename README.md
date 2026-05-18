# S3 Static Site Template

A template for deploying a React app to AWS S3 as a static website, using CloudFormation for infrastructure and GitHub Actions for CI/CD.

## What's included

- `app/` — Vite + React starter app
- `infra/template.yaml` — CloudFormation stack that creates an S3 bucket configured for static website hosting
- `.github/workflows/deploy.yml` — GitHub Actions workflow that builds the app and deploys it on every push to `main`

## Using this template

### 1. Create your repo from this template

Click **Use this template** on GitHub, or clone and re-init:

```bash
git clone https://github.com/your-org/s3-static-site-template my-project
cd my-project
git remote set-url origin https://github.com/your-org/my-project
```

### 2. Set up AWS credentials

In your GitHub repo, go to **Settings > Secrets and variables > Actions** and add the following **secrets**:

| Secret | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | IAM access key with permissions to deploy CloudFormation and write to S3 |
| `AWS_SECRET_ACCESS_KEY` | Corresponding secret key |

### 3. Set up GitHub Actions variables

Under the same **Secrets and variables > Actions** section, add the following **variables**:

| Variable | Description | Example |
|---|---|---|
| `PROJECT_NAME` | Unique name for your project — used to name the S3 bucket and CloudFormation stack | `my-project` |
| `AWS_REGION` | AWS region to deploy into (defaults to `eu-west-2` if not set) | `us-east-1` |

> The S3 bucket will be named `<PROJECT_NAME>-website` and the stack `<PROJECT_NAME>-stack`.

### 4. Install dependencies and generate lock file

```bash
cd app
npm install
cd ..
git add app/package-lock.json
git commit -m "add package-lock.json"
```

The CI workflow uses `npm ci`, which requires a committed lock file.

### 5. Build your app

Replace the placeholder content in `app/src/App.jsx` with your own. The deploy workflow triggers automatically on every push to `main`.

## Local development

```bash
cd app
npm install
npm run dev
```

## Manual deployment

You can deploy the CloudFormation stack manually if needed:

```bash
aws cloudformation deploy \
  --template-file infra/template.yaml \
  --stack-name my-project-stack \
  --parameter-overrides ProjectName=my-project \
  --capabilities CAPABILITY_IAM
```

## IAM permissions required

The IAM user or role used by the workflow needs the following permissions:

- `cloudformation:*` on the stack
- `s3:CreateBucket`, `s3:PutBucketPolicy`, `s3:PutBucketWebsite`, `s3:PutPublicAccessBlock` for infrastructure
- `s3:PutObject`, `s3:DeleteObject`, `s3:ListBucket` on the website bucket for deployments
