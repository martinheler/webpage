# Martin Coronado: personal website

My personal webpage, with my experience, skills, education and certifications.

Once GitHub Pages is enabled, it is served at <https://martinheler.github.io/webpage/>.

## Files

- `index.html`: page content
- `style.css`: styles, with light and dark mode and a mobile layout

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

GitHub Pages deploys from the `main` branch, root folder. Every push to `main` updates the site.
