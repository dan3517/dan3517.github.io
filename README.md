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

Add projects as list items in the `project-list` element in `index.html`. Change layout and color in `style.css`.

IPAM runs separately from this static site. Once its public HTTPS endpoint is ready, add an **Open IPAM** link in the IPAM entry's `project-details` block and point it to the verified service URL.

## Publish

In **Settings → Pages**, choose **Deploy from a branch** and select **main** and **/ (root)**. Commit and push changes to publish an update.

```shell
git add index.html style.css
git commit -m "Update homepage"
git push origin main
```

Check the **Actions** tab for the Pages deployment, then open the homepage.
