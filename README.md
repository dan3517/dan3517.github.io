# Kim Daehyun

[Homepage](https://dan3517.github.io/)

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Name, navigation, and project list |
| `style.css` | Layout, colors, and responsive styles |
| `.nojekyll` | Publish the static files directly through GitHub Pages |
| `.gitignore` | Exclude local environment and OS files |

## Run locally

Open `index.html` in a browser. No installation or build step is required.

To preview over HTTP with Python installed, run `python -m http.server 8000` from the repository root and open `http://localhost:8000`.

## Update the site

Add real projects as list items in the `project-list` element in `index.html`. Each item can contain a project name linked to its public repository or live site. Change layout and color in `style.css`.

## Publish

In **Settings → Pages**, choose **Deploy from a branch** and select **main** and **/ (root)**. Commit and push changes to publish an update.

```shell
git add index.html style.css
git commit -m "Update homepage"
git push origin main
```

Check the **Actions** tab for the Pages deployment, then open the homepage.
