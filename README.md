# No nonsense tutorial template

<p align="center">
  <img src="assets/showcase.png" alt="Large screen" width="100%">
</p>

My simple template for building quick web tutorials as static pages.
Check it out here: https://marcelauszell.github.io/tutorial-template/

The project is intentionally small but got everything you need:


- Sidebar links for jumping between sections
- Images and videos are stored in `assets/`
- Math expressions rendered with KaTeX
- Most simple d^eployment with GitHub Pages



Example:

```html
<section id="section-01">
  <h1>Section 1</h1>

  <p>This is a short explanation for the first part of the tutorial.</p>

  <p>This is inline math: \(a^2 + b^2 = c^2\).</p>

  <p>This is display math:</p>

  \[
    E = mc^2
  \]

  <div style="display: flex; justify-content: center;">
    <img src="assets/section-01/image.png" width="40%" alt="Example diagram">
  </div>
</section>
```


## Deploying With GitHub Pages

1. Push the project to a GitHub repository.
2. Open the repository on GitHub.
3. Go to **Settings**.
4. Go to **Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
6. Choose the branch you want to publish, usually `main`.
7. Choose the root folder, usually `/`.
8. Click **Save**.

GitHub will publish the tutorial at a URL like:

```text
https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/
```

After that, every push to the selected branch updates the published tutorial.
