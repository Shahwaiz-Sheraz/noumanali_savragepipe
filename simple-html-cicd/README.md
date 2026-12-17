# Simple HTML Website with GitHub Actions CI/CD

This project uses **only HTML, CSS, and GitHub Actions**. No backend, database, or npm installation.

## Files

- `index.html` - website
- `style.css` - styling
- `.github/workflows/deploy.yml` - CI/CD pipeline

## Test locally

Double-click `index.html` to open the website in your browser.

## Upload to GitHub

1. Create an empty public GitHub repository, or use an existing one.
2. Extract this ZIP. Open a terminal in the `simple-html-cicd` folder.
3. Run (replace the URL with your repository URL):

```bash
git init
git branch -M main
git add .
git commit -m "Add website and CI/CD pipeline"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
git push -u origin main
```

If the repository already has commits or an `origin` remote, use your existing clone and copy these files into it instead of reinitializing it.

## Enable deployment

1. On GitHub, open the repository's **Settings > Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open **Actions** and select **Deploy HTML Website** to see the workflow run. You can also run it using **Run workflow**.
4. After a successful deployment, visit `https://YOUR-USERNAME.github.io/YOUR-REPO/` (the exact deployed URL also appears in the workflow's deployment result).

If GitHub requires Pages or Actions permissions, adjust them in repository Settings (or ask the repository administrator).

## How CI/CD works

On every push to `main`:
1. **CI:** GitHub downloads the code and checks that the HTML and CSS files exist and the HTML has opening/closing tags.
2. **CD:** GitHub uploads the static files and deploys them to GitHub Pages.

> The CI check is intentionally simple. It is not a full HTML validator.

## Update the website

Edit `index.html` or `style.css`, then run:

```bash
git add .
git commit -m "Update website"
git push
```

The pipeline automatically redeploys the updated site.
