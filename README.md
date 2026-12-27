# Martin Coronado: personal website

My personal webpage, with my experience, skills, education and certifications.

Live at <https://martinheler.github.io/webpage/>.

## Files

- `index.html`: page content
- `style.css`: styles, with light and dark mode and a mobile layout
- `.github/workflows/deploy.yml`: publishes the site to GitHub Pages

It is plain HTML and CSS, with no build step or dependencies.

## View it locally

Open `index.html` in a browser, or run:

```
python3 -m http.server
```

Then go to <http://localhost:8000>.

## Add a project

`index.html` has a commented-out Projects section. Remove the comment markers, copy one `<article>` per project, and add a link to the section in the menu.

## Publish

Every push to `main` runs the GitHub Actions workflow, which publishes `index.html` and `style.css`. If you add images or other files, add them to the "Collect site files" step.

In the repository, **Settings → Pages → Source** must be set to **GitHub Actions**.
