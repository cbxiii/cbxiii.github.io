# Repository Guidelines

## Project Structure

This TechFolios portfolio uses Jekyll to generate a static site. Start with `index.html` for the homepage and `resume.html` for the résumé. Edit `_data/bio.json` to update skills, work experience, and contact details.

- Add Markdown entries to `projects/` or `essays/`. Each directory has an `index.html` listing page.
- Use `_layouts/` for page templates and `_includes/` for reusable Liquid components.
- Store images in `img/` and stylesheets in `css/`. Select the theme in `_config.yml`.
- Edit source files directly. Jekyll regenerates `_site/` and `.jekyll-cache/`.

## Local Development

Use Ruby 4.0 to match the GitHub Pages workflow. Run these commands from the repository root.

- `bundle install` installs dependencies from the Gemfile and lockfile.
- `bundle exec jekyll serve` starts a preview at `http://localhost:4000` and rebuilds on edits. Restart after changing `_config.yml`.
- `JEKYLL_ENV=production bundle exec jekyll build` generates the production site in `_site/`.

## Coding Style and Naming

Use two spaces for JSON and YAML indentation. Follow the surrounding indentation in HTML and Liquid. The repository has no configured formatter or linter.

Use lowercase, hyphenated filenames such as `software-lessons.md`. Copy front matter from a similar entry and match `layout` and `type` to the content. Use `YYYY-MM-DD` for essay dates. For projects, include a short `summary` and an image path such as `img/ribows-logo.png`.

## Testing

Run the production build, then run `bundle exec htmlproofer ./_site` to check images, links, and scripts. External checks require network access. Record existing failures separately from any introduced by your changes. Preview changed pages and their listing cards at desktop and mobile widths. Verify image paths, navigation, and publication status. The repository defines no automated test suite or coverage threshold.

## Commits and Pull Requests

Follow the short, lowercase, past-tense subjects in Git history, such as `updated work experience on resume`. Describe the affected pages, link related issues, and list checks performed. Include screenshots for visual changes. Pushes to `main` trigger GitHub Pages deployment.
