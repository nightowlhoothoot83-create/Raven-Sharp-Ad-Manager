# Retired one-off workflows

These historical scripts are retained byte-for-byte for audit history, outside GitHub Actions' executable .github/workflows directory. Do not rerun or re-enable them: they modify application files and push directly to a branch.

- apply-mobile-brand-fix.yml: current public/index.html retains the mobile product label.
- persist-raven-shell-20260815.yml and fix-persistent-raven-shell-20260815.yml: current public/index.html already contains the approved branding/auth shell.
- hotfix-ad-backend-routing-20260815.yml: malformed YAML produced failed Actions runs without jobs; current public/_worker.js uses the Railway API origin and should not be overwritten with the frontend host.

The normal read-only Test and Build Pipeline remains active. Retirement does not change application source, deployment, settings, or runtime behavior. Account persistence remains separately tracked in PR #13.
