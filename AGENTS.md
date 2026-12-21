# Goals

**Purpose**: Share technical learning with the author and readers.

1. The blog shares lessons, discoveries and practical how-tos about networking, security, infrastructure and related work: writing helps the author understand and readers learn. Assumed: 2026-12-21, chat-8ec701ae.
2. The blog preserves learning over time: the author and readers can return to it later. Assumed: 2026-12-21, chat-8ec701ae.
3. Posts do not rely on prior knowledge of the work: readers may encounter them independently. Assumed: 2026-12-21, chat-8ec701ae.

# Constraints

- Each post teaches something specific and useful: readers gain a lesson or practical skill. Assumed: 2026-12-21, chat-8ec701ae.
- Posts are written from their date and distinguish later findings: readers can tell when a lesson was known. Assumed: 2026-12-21, chat-8ec701ae.
- Posts use clear, precise language and enough detail without padding: readers can understand and use the lesson. Assumed: 2026-12-21, chat-8ec701ae.
- Posts end with references: readers can verify claims and explore further. Assumed: 2026-12-21, chat-8ec701ae.
- The repository's `docs/` stays out of the published blog: it is maintainer guidance, not blog content. Assumed: 2026-12-21, chat-e04a8013.
- Public content omits private details: the repository and blog are public. Assumed: 2026-12-21, chat-e04a8013.

# Agent context

- Follow the [blog writing style](docs/blog-writing-style.md) when drafting or reviewing posts.
- Read [Vision](docs/VISION.md), [Architecture](docs/ARCHITECTURE.md), and [memory](memory.md) when relevant. Update Architecture if the site structure changes.
- Preview locally with `bundle install` and `bundle exec jekyll serve`; see the [README](README.md).
- Environment: Linux; the repository is public. `gh` is installed, but its authenticated account is host-specific and not recorded here. Ruby and Bundler are absent. GitHub Pages publishes `live` at the custom domain after the squash-merge release flow through `main`; the release actor and live-test owner are not documented.
