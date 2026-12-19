# Backlog

- Import AI workflow & skills from other projects (devstash, work...)
- Experiment RSS feed without Atom
- Consider renewing index, notes, and flashcards sites, maybe update them to .md files
- Consider moving social media and donation buttons to a different site
- Make the S3 bucket private: switch the CloudFront origin from the S3 website endpoint to the REST endpoint with Origin Access Control, add a CloudFront Function that rewrites directory URLs to `index.html`, map 403/404 to `/404.html`, then drop the public-read bucket policy. Bring the bucket and distribution into CloudFormation (`cloudformation import`) at the same time.
