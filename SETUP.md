# Setup: GitHub profile README for SanaaOuachhal

This repository generates the profile page shown at https://github.com/SanaaOuachhal.
The design cards are SVG files in `profile/cards/`, generated from `profile/config.json`.

## 1. Create the repository

1. On GitHub, click **New repository**.
2. Name it exactly **SanaaOuachhal** (same as your username). GitHub then shows it on your profile page.
3. Set it to **Public**, and do not add a README, .gitignore or license.
4. Create the repository.

## 2. Upload the files

1. Unzip `gh-profile-sanaa-upload.zip`.
2. In the new repository, choose **Add file > Upload files**.
3. Drag in **all** the unzipped contents, including the hidden `.github` folder and `.gitignore`.
   The files must sit at the root of the repository, not inside an extra folder.
4. Commit to `main`.

If you use git instead:

```bash
git init -b main
git add -A
git commit -m "Add profile README"
git remote add origin https://github.com/SanaaOuachhal/SanaaOuachhal.git
git push -u origin main
```

## 3. Allow workflows to write to the repository

Go to **Settings > Actions > General > Workflow permissions**, select **Read and write permissions**, and click **Save**.
Without this, the workflows cannot commit the generated cards.

## 4. Tokens

| Workflow | Token | Required? |
|---|---|---|
| Profile cards | `GITHUB_TOKEN` (built in) | No setup. It reads your public activity. |
| Profile cards | `SUMMARY_GITHUB_TOKEN` (repository secret) | Optional. Add it only if you want private repositories counted in the stats, languages and streaks. |
| Update GitHub Profile Metrics | `GITHUB_TOKEN` (built in) | No setup. |
| Generate Contribution Snake | `GITHUB_TOKEN` (built in) | No setup. |

To add the optional secret:

1. Create a personal access token (classic) with the **repo** scope, or a fine-grained token with read access to your repositories.
2. Go to **Settings > Secrets and variables > Actions > New repository secret**.
3. Name it exactly `SUMMARY_GITHUB_TOKEN` and paste the token.

Until the Profile cards workflow has run once, the stats, languages and streak cards show neutral placeholders ("–" and "Updated by the Profile cards workflow"). They never show sample numbers.

## 5. Run the workflows the first time

Open the **Actions** tab. If GitHub asks, enable workflows. Then open each workflow and click **Run workflow** on `main`:

1. **Profile cards**: fetches your GitHub stats and regenerates `README.md` and `profile/cards/`. It also runs daily and whenever `profile/` changes.
2. **Update GitHub Profile Metrics**: writes summary cards to `profile-summary-card-output/`. The README does not display them, same as the reference profile. It also runs daily.
3. **Generate Contribution Snake**: writes the contribution snake to the `output` branch. The README does not display it, same as the reference profile. It also runs daily.

After **Profile cards** finishes, refresh your profile page. The stats cards should now show your real numbers.

## Editing the content

Edit `profile/config.json` (name, role, about, stack, projects, links) and commit. The Profile cards workflow regenerates everything.
To preview locally (Node 22+):

```bash
npm ci
npm run render
npm run preview   # http://127.0.0.1:4173
```

To replace the portrait, put a square photo at `profile/avatar.png` and run `npm run render`.
