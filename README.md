# David Adegbola — Personal Portfolio

Static portfolio site. No build step, no npm, no frameworks. Open any `.html` file directly in a browser.

## File structure

```
/
├── index.html       # Home — bio, section cards, currently learning
├── projects.html    # Project entries with code links
├── articles.html    # Technical writeups list
├── career.html      # Reverse-chronological learning log
├── contact.html     # Links only, no form
├── style.css        # All styles, single file
├── script.js        # Hamburger menu toggle only
└── README.md        # This file
```

## Editing

### Adding a project
Copy the block between `PROJECT ENTRY TEMPLATE` comments in `projects.html` and paste it before the final `<hr />`. Fill in the fields. Add a new `<hr />` between entries.

### Adding an article
Copy the block between `ARTICLE ENTRY TEMPLATE` comments in `articles.html` and paste it inside `.article-list`, above the previous entry (newest first).

### Adding a career log entry
Copy any `.log-entry` block in `career.html` and paste it at the top of `.career-log` (newest first). Update the date and text.

### Updating the nav
The nav HTML is duplicated across all five pages. Search for `<!-- NAV — duplicate across pages -->` in each file to find and update it consistently.

### Accent color / fonts
All design tokens are CSS custom properties at the top of `style.css` under `:root`. Edit there to change globally.

## Deploy to GitHub Pages

**One-time setup** (run from the project root):

```bash
git init
git add .
git commit -m "initial commit"
```

**Push to GitHub and enable Pages:**

```bash
git remote add origin https://github.com/david-adegbola/david-adegbola.github.io.git
git branch -M main
git push -u origin main
```

Then go to your repository on GitHub → Settings → Pages → set Source to `main` branch, `/ (root)`. Your site will be live at:

```
https://david-adegbola.github.io/
```

**Note:** If you're using a repository name other than `david-adegbola.github.io` (e.g. `portfolio`), the site will be at `https://david-adegbola.github.io/portfolio/` and all relative paths will still work correctly because the site uses relative links throughout.

## Subsequent updates

```bash
git add .
git commit -m "describe what you changed"
git push
```

GitHub Pages rebuilds automatically on every push to `main`. Changes are usually live within 60 seconds.
