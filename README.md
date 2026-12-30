# BAN628 · Unsupervised Learning

[Widget directory](https://luissacouto.github.io/BAN628-widgets/) · [K-means by hand](https://luissacouto.github.io/BAN628-widgets/kmeans/)

Each widget is a standalone HTML file in its own directory. GitHub Pages serves the root of `main`. Keep the empty `.nojekyll` file in place. No installation or build is needed.

## Embed in Canvas

In the Canvas page editor, switch to HTML, paste this snippet and save. Check the result in Student View. The width follows the content area. Increase the height if the controls stack on narrower screens.

```html
<iframe src="https://luissacouto.github.io/BAN628-widgets/kmeans/"
  title="Be the algorithm: k-means by hand"
  width="100%" height="1100" style="width:100%;border:0;"></iframe>
```

## Add or update a widget

1. From the repository root, run `git switch main` and `git pull --ff-only` before editing.
2. For a new widget, save the standalone file as `pca/index.html`, replacing `pca` with a short lowercase name. Copy the article in the root `index.html` and update its link to `./pca/`, title and description. For an update, edit the existing widget in place so Canvas links keep working.
3. Open the root file in a browser and test the link and controls. Keep all published content public and free of private course data.
4. Commit and push, substituting the directory you changed.

```sh
git add index.html pca/index.html
git diff --cached --stat
git commit -m "Add PCA widget"
git push origin main
```

GitHub Pages publishes automatically. Check [deployment status](https://github.com/luissacouto/BAN628-widgets/actions), then test the live directory link in a private window. For a new embed, replace `kmeans/` in the snippet with the new directory and update the title and height.
