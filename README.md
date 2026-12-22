# portfolio-website

Christian Greciano's Portfolio Website, built with [Eleventy](https://www.11ty.dev/). Links to study materials (notes and flashcards) and a blog are accessible.

## Running locally

1. Install dependencies (first time)

```
npm install
```

2. Run Eleventy

Generate a production-ready build to the `_site` directory:

```
npm run build
```

Or build and host on a local development server:

```
npm run start
```

Run [debug mode](https://www.11ty.dev/docs/debugging/) to see all the internals.


## Deploying

Merging to `main` deploys automatically via GitHub Actions (`.github/workflows/deploy.yml`): build, sync `_site` to S3, invalidate CloudFront. Pull requests get a build check (`.github/workflows/ci.yml`) and a Conventional Commits check (`.github/workflows/conventional-commits.yml`). AWS access uses GitHub OIDC with the role in `infra/github-deploy-role.yml`. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) for details.

## AI-assisted development

See [AGENTS.md](AGENTS.md) for the instructions given to AI coding agents; supporting context lives in `docs/ai-context/`.
