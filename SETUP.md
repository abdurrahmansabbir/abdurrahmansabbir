# Setup — Abdur Rahman Sabbir's GitHub profile

## 1. Create the special profile repository

Sign into **the GitHub account `abdurrahmansabbir`** and create a **public** repository named exactly `abdurrahmansabbir`. Initialize with README or upload these files into the repository root. GitHub renders its root README as the profile README.

> Do not upload this as a regular repo under someone else's username; it must be created in Sabbir's own account to render on Sabbir's profile.

## 2. Upload the package

Keep these paths exactly:

```
README.md
assets/banner.svg
assets/footer.svg
.github/workflows/snake.yml
```

You can clone the repository and copy these files, then commit and push, or upload them through the GitHub web interface.

## 3. Turn on the snake workflow

In repository **Settings → Actions → General**, allow required actions and ensure **Workflow permissions → Read and write permissions** (if available/needed). The workflow explicitly requests `contents: write`, but organization/repository policy may restrict it.

Open **Actions → Generate contribution snake → Run workflow**. After it succeeds, the image will be written to an `output` branch. The README link points to that branch.

## 4. Personalize

- Check exact education degree/title and preferred job title.
- Add only verified project links, portfolio/contact links and coding-platform profile URLs.
- Update tooling and skills as hands-on experience grows.
- Some third-party stats images may be unavailable due to their API limits. The main README still works.
- Consider pinning the best 4–6 public repositories manually on the GitHub profile.

## 5. Notes on accuracy

README project descriptions are based on user-provided information and the public repository names. They do not imply independent verification of code quality or project completion. AI/ML experiment datasets are listed as learning work, not deployed projects. Badges linking to programming platforms are generic platform links; replace with personal profile links when verified.
