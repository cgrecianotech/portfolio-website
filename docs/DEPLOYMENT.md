# Deployment

Merging to `main` deploys to production, except when the push only touches paths in the `paths-ignore` list of `.github/workflows/deploy.yml` (docs, agent files, `infra/`, editor settings, and the PR check workflows). Pull requests get a build check (`.github/workflows/ci.yml`) and a Conventional Commits check (`.github/workflows/conventional-commits.yml`).

## Pipeline

- `.github/workflows/deploy.yml` builds, runs `rclone sync --checksum --delete-after` from `_site` to the bucket (pinned rclone version, SHA-256 verified), then invalidates `/*` on CloudFront and waits for it to complete. Don't upload to S3 or invalidate by hand.
- `--checksum` compares MD5s with S3 ETags, so only files whose content changed are uploaded and S3 "Last modified" reflects real changes. Exception: `sitemap.xml` changes on every CI build, because pages without a `date` (`/`, `/blog/`, `/blog/archive/`, `/blog/tags/`, `notes.html`, `flashcards.html`) take their file creation time, which is the checkout time in CI.
- Manual run: Actions → Deploy → Run workflow on `main`; tick `dry_run` to list the files that would be uploaded or deleted, without writing to S3 or invalidating.

## AWS

- S3 static website hosting (bucket `christiangreciano.com`, us-east-1) behind CloudFront. Neither is managed as IaC.
- The bucket has versioning on, with a lifecycle rule (set manually, not in IaC) that expires noncurrent versions after 30 days while keeping the 3 newest, and removes expired delete markers.
- AWS auth is GitHub OIDC; there are no AWS credentials anywhere. The job runs in the `production` GitHub environment: secrets `AWS_ROLE_ARN` and `CLOUDFRONT_DISTRIBUTION_ID` (secrets so they're masked in the public Actions logs), variables `AWS_REGION` and `S3_BUCKET`. The role's trust policy only accepts tokens from that environment.
- The repo is public: never commit the AWS account ID, role ARN, or CloudFront distribution ID. Reference them via GitHub secrets, CloudFormation pseudo-parameters, or `--parameter-overrides`.

## Deploy role

The role is defined in `infra/github-deploy-role.yml` (stack `portfolio-website-github-deploy`). After changing it, redeploy locally with the `portfolioweb` AWS CLI profile (`aws login --profile portfolioweb`):

```sh
aws cloudformation deploy --profile portfolioweb --region us-east-1 \
	--stack-name portfolio-website-github-deploy \
	--template-file infra/github-deploy-role.yml \
	--capabilities CAPABILITY_NAMED_IAM \
	--parameter-overrides DistributionId="$(aws cloudfront list-distributions --profile portfolioweb \
		--query "DistributionList.Items[?contains(Aliases.Items, 'christiangreciano.com')].Id" --output text)"
```
