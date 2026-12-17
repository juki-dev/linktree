# linktree

Static page. Pushing to `main` uploads `index.html`, `css/` and `img/` to S3.

## One-time AWS setup

1. Create an S3 bucket used only for this site (the deploy deletes anything else in it).
2. In IAM, add the OIDC identity provider `https://token.actions.githubusercontent.com`
   with audience `sts.amazonaws.com`, if the account does not have it yet.
3. Create an IAM role with this trust policy (replace `ACCOUNT_ID`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com" },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:juki-dev/linktree:ref:refs/heads/main"
      }
    }
  }]
}
```

Newer repositories may send a `sub` that includes numeric IDs
(`repo:juki-dev@ID/linktree@ID:ref:refs/heads/main`). Check the repository's
OIDC settings and use the value shown there.

4. Give the role this permissions policy (replace `BUCKET`; drop the last
   statement if you do not use CloudFront):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::BUCKET" },
    { "Effect": "Allow", "Action": ["s3:PutObject", "s3:DeleteObject"], "Resource": "arn:aws:s3:::BUCKET/*" },
    { "Effect": "Allow", "Action": "cloudfront:CreateInvalidation", "Resource": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID" }
  ]
}
```

## GitHub repository variables

Settings → Secrets and variables → Actions → Variables:

| Variable | Value |
| --- | --- |
| `AWS_ROLE_ARN` | ARN of the role above |
| `AWS_REGION` | Region of the bucket |
| `S3_BUCKET` | Bucket name |
| `CLOUDFRONT_DISTRIBUTION_ID` | Optional |

## Serving the site

Uploading does not make the site public. Put CloudFront in front of the private
bucket (Origin Access Control, default root object `index.html`) to get HTTPS
and your own domain.
