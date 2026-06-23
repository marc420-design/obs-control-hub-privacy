# Privacy Policy Hosting

Static site for the OBS Control Hub privacy policy. Single `index.html`, no build step.

## Deploy via GitHub Pages (recommended)

1. Create a new public repo, e.g. `nr1-studio/privacy`.
2. Copy `index.html` to the repo root.
3. In repo settings → Pages: set Source = `main` branch, folder = `/ (root)`.
4. Public URL will be: `https://<user>.github.io/<repo>/`
5. Paste that URL into Play Console → App content → Privacy policy.

## Update process

When the policy changes:
1. Update the `Effective date` in `index.html`.
2. Commit and push. Pages redeploys in ~30s.
3. Also update `obs_control_hub/PRIVACY_POLICY.md` to keep them in sync.
