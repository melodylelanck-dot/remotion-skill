# Remotion Lambda — Setup & Deployment Guide

## Prerequisites

- AWS account with programmatic access
- Node.js 18+
- `@remotion/lambda` installed
```bash
npm install @remotion/lambda
```

## Step 1: Configure AWS Credentials
```bash
# Option A: AWS CLI
aws configure

# Option B: Environment variables
export AWS_ACCESS_KEY_ID=...
export AWS_SECRET_ACCESS_KEY=...
export AWS_REGION=us-east-1
```

**Required IAM permissions:**
- `lambda:*`
- `s3:*`
- `iam:GetRole`, `iam:PassRole`
- `logs:*`
- `cloudwatch:*`

Validate permissions:
```bash
npx remotion lambda policies validate
```

---

## Step 2: Deploy Lambda Functions
```bash
# Deploy
npx remotion lambda functions deploy

# List deployed functions
npx remotion lambda functions ls

# Remove old functions
npx remotion lambda functions rm remotion-render-3-3-82-mem2048mb-disk2048mb-240sec
```

---

## Step 3: Deploy Your Site to S3
```bash
npx remotion lambda sites create --site-name=my-video-site

# Update after code changes
npx remotion lambda sites create --site-name=my-video-site
```

---

## Step 4: Render on Lambda
```bash
# Basic render
npx remotion lambda render <serveUrl> MyComposition

# With props
npx remotion lambda render <serveUrl> MyComposition --props='{"title":"Hello"}'

# With codec and output bucket
npx remotion lambda render <serveUrl> MyComposition \
  --codec=h264 \
  --output-bucket=my-output-bucket
```

---

## Programmatic Rendering
```ts
import { renderMediaOnLambda, getRenderProgress } from "@remotion/lambda/client";

const { renderId, bucketName } = await renderMediaOnLambda({
  region: "us-east-1",
  functionName: "remotion-render-3-3-82-mem2048mb-disk2048mb-240sec",
  serveUrl: "https://remotionlambda-xxxx.s3.us-east-1.amazonaws.com/sites/my-site/index.html",
  composition: "MyComposition",
  inputProps: { title: "Hello" },
  codec: "h264",
  imageFormat: "jpeg",
});

// Poll for completion
const progress = await getRenderProgress({
  renderId,
  bucketName,
  functionName,
  region: "us-east-1"
});

console.log(progress.overallProgress); // 0 → 1
console.log(progress.outputFile);      // S3 URL when done
```

---

## Cost Estimation

| Video | Duration | Approx Cost |
|-------|----------|-------------|
| 1080p 10s | 30fps | ~$0.01–$0.05 |
| 1080p 60s | 30fps | ~$0.05–$0.20 |
| 4K 30s | 30fps | ~$0.10–$0.50 |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `AccessDenied` | Check IAM permissions, run `npx remotion lambda policies validate` |
| Render timeout | Increase timeout: `--timeout=300` |
| Out of memory | Increase memory: `--memory=3008` |
| Site not found | Re-deploy: `npx remotion lambda sites create` |
| Codec not supported | Use `h264` for widest compatibility |
