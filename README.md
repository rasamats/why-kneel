# why kneel?

iOS-style vinyl story, pressing, and Discogs companion app.

## Auto-Deploy to Your iPhone (GitHub + Netlify)
1. Upload the files inside this folder (`index.html`, `netlify.toml`, `README.md`) to a new GitHub repository named `why-kneel`.
2. In Netlify, choose **Add new site -> Import an existing project -> GitHub** and select `why-kneel`.
3. Leave the build command blank (Netlify reads `netlify.toml` automatically) and click **Deploy site**.
4. Open the live URL in **Safari** on your iPhone and tap **Share -> Add to Home Screen**.

`netlify.toml` sets `no-cache` headers on `index.html` so every future commit to GitHub appears immediately when you reopen the app on your iPhone.
