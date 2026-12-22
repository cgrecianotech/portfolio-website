# Backlog

- Experiment RSS feed without Atom
- Consider renewing index, notes, and flashcards sites, maybe update them to .md files
- Consider moving social media and donation buttons to a different site
- Clean AIF-C01, it currently serves no purpose
- Move code files under src? Dot directories are shown after _ directories, not very intuitive
- Make the S3 bucket private: switch the CloudFront origin from the S3 website endpoint to the REST endpoint with Origin Access Control, add a CloudFront Function that rewrites directory URLs to `index.html`, map 403/404 to `/404.html`, then drop the public-read bucket policy. Bring the bucket and distribution into CloudFormation (`cloudformation import`) at the same time.
- Make `sitemap.xml` deterministic so it isn't re-uploaded on every deploy: give the pages without a `date` (`/`, `/blog/`, `/blog/archive/`, `/blog/tags/`, `notes.html`, `flashcards.html`) `date: git Last Modified` front matter, and use `fetch-depth: 0` in the `deploy.yml` checkout.
- Credentials tab (includes certification badges that pop closer when hovered)
- Pin header (and footer?) while navigating website
- Blog: design second column with latest blog post, list of tags... get inspiration from hamatti.org
- Blog: search function
- Blog: audit tags
- Projects tab
