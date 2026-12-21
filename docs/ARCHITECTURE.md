# Architecture

Markdown posts and pages, together with the Jekyll configuration, are rendered as a static site using the Minima remote theme. Repository documentation, agent guidance and working context are excluded from the site build. Feed and SEO plugins add an RSS feed and metadata; local theme includes customise the page head and footer. The page head loads a font from Google Fonts.

The intended release flow is to squash-merge each development branch into `main`, the staging branch for publication. `live` mirrors `main`, and GitHub Pages publishes `live` at the custom domain. The published site has no application backend or persistent data store.
