# Backlog

- Experiment RSS feed without Atom
- Consider renewing index, notes, and flashcards sites, maybe update them to .md files
- Consider moving social media and donation buttons to a different site
- Make the S3 bucket private: switch the CloudFront origin from the S3 website endpoint to the REST endpoint with Origin Access Control, add a CloudFront Function that rewrites directory URLs to `index.html`, map 403/404 to `/404.html`, then drop the public-read bucket policy. Bring the bucket and distribution into CloudFormation (`cloudformation import`) at the same time.
- Make `sitemap.xml` deterministic so it isn't re-uploaded on every deploy: give the pages without a `date` (`/`, `/blog/`, `/blog/archive/`, `/blog/tags/`, `notes.html`, `flashcards.html`) `date: git Last Modified` front matter, and use `fetch-depth: 0` in the `deploy.yml` checkout.
