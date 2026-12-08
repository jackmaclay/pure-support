# pure-support

Public GitHub Pages site (main branch, root) for the Pure Hokkaido app's App Store support URL and privacy policy.
Static HTML and `style.css`, no build.

- The app links to `privacy.html` (`APP_LINKS` in `pure-app/shared/content.ts`). Keep that path.
- Update `privacy.html` and its "Last updated" date before shipping any feature that collects new data, and keep the
  App Store Connect privacy answers in step.
- No personal data beyond the published contact addresses.
- Doc-style repo: commit to main and push.
