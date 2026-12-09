# why kneel?

iOS-style vinyl story, pressing, Discogs, and cross-device cloud shelf app.

## Deploy with Cross-Device Username Sync (GitHub + Netlify)
1. Upload all files in this folder (`index.html`, `package.json`, `netlify.toml`, `README.md`, and `netlify/functions/shelf.mjs`) to your `why-kneel` GitHub repository.
2. Connect the repo in Netlify (**Add new site -> Import an existing project -> GitHub**).
3. Netlify automatically installs `@netlify/blobs` and deploys `/.netlify/functions/shelf` — zero database setup or API keys required.
4. Open the live URL on any iPhone, iPad, or laptop, enter your `@username` in **My Crate**, and your shelf syncs automatically across every device.
