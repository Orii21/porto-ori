# Miftahul Hoiri — Portfolio

This is a simple static portfolio site. Built with HTML + CSS and a tiny JS for interactions.

How to publish to GitHub Pages

1. Create a GitHub repository (public) named e.g. `porto-ori`.
2. Add remote and push:

```bash
git remote add origin https://github.com/<your-username>/<repo>.git
git branch -M main
git push -u origin main
```

3. (Optional) If you have the GitHub CLI installed: `gh repo create <your-username>/<repo> --public --source=. --remote=origin --push`
4. A GitHub Actions workflow is included (`.github/workflows/pages.yml`) that will deploy the site to GitHub Pages automatically on push to `main`.

After the first successful deployment, your site URL will be:
`https://<your-username>.github.io/<repo>`

If you want a custom domain later, add a `CNAME` file to the `assets` folder and update repository settings.
