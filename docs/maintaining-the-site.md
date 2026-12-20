# Maintaining the site

The GitHub Pages publishing source is configured in the repository settings. Follow the branch flow in [Architecture](./ARCHITECTURE.md).

Keep the `github-pages` gem in the [`Gemfile`](../Gemfile) for GitHub Pages compatibility. After changing dependencies, resolve the bundle to update the lockfile. If dependency resolution remains broken, recreating the lockfile with a fresh install can help.

Dependabot's remediation option can run a GitHub Actions workflow and open a pull request with fixes. Check the repository's Dependabot page for the current options.
