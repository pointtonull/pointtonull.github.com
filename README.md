# www.pointtonull.dev

![The project cards on the home page: MyEyes!, decide, CAT: Catch All Thoughts, PyUnwrap, External Editor for Anki, Haystack and TodoNauta](images/site-overview.jpg)

The source of [www.pointtonull.dev](https://www.pointtonull.dev), Carlos M. Cabrera's personal page: a showcase of his projects, a CV and a blog. GitHub Pages builds it with Jekyll on every push to `master`; there is nothing to build locally to publish. The picture above is the home page's project cards, not a browser screenshot.

- **Projects** on the home page come from [`_data/projects.yml`](_data/projects.yml); each card's image is a 960x640 still in `images/projects/`.
- **Blog** posts are Markdown files in `_posts/` (`YYYY-MM-DD-slug.md`, with `title` front matter), served at `/blog/<slug>/`, with a feed at `/blog/feed.xml`.
- **CV** is in [`cv/index.html`](cv/index.html), the profile header in [`_includes/profile.html`](_includes/profile.html).
- `/myeyes/`, `/Fisgon/` and `/Tokuah/` are other repositories' Pages sites under the same domain, so those paths are not used here.
- To preview locally, use the [`github-pages`](https://github.com/github/pages-gem) gem, which matches what GitHub builds.
