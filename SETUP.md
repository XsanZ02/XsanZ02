# Setup

Your repository `XsanZ02/XsanZ02` already exists, so you only need to replace its contents.
This removes your current README. Git history keeps the old version.

## 1. Upload

Unzip `XsanZ02.zip`, then run these in a terminal from the folder that holds the unzipped `XsanZ02` folder.

PowerShell:

```powershell
git clone https://github.com/XsanZ02/XsanZ02.git profile-repo
Copy-Item -Recurse -Force .\XsanZ02\* .\profile-repo\
cd profile-repo
git add -A
git commit -m "Animated profile README"
git push
```

macOS or Linux:

```bash
git clone https://github.com/XsanZ02/XsanZ02.git profile-repo
cp -R XsanZ02/. profile-repo/
cd profile-repo
git add -A && git commit -m "Animated profile README" && git push
```

Uploading through the website also works: **Add file > Upload files**, drag in `README.md` and `assets`.
Then use **Add file > Create new file**, type `.github/workflows/snake.yml` as the name, and paste the file's contents.

## 2. Allow the workflow to write

Repository **Settings > Actions > General**:

- *Actions permissions*: allow all actions and reusable workflows.
- *Workflow permissions*: **Read and write permissions**, then Save.

## 3. Run it

The push starts it. To run it by hand: **Actions > Generate profile assets > Run workflow**.
When it finishes, an `output` branch exists with six SVG files. Refresh your profile after a few minutes.
Until the first run finishes, the analytics images are blank.

## 4. Optional token (private contributions)

No secret is required: the built-in `GITHUB_TOKEN` is used.
If cards show low numbers or a step fails for lack of permission:

1. GitHub **Settings > Developer settings > Personal access tokens > Tokens (classic)**.
2. Create a token with `read:user` (add `repo` only if private repositories should be counted). Set an expiry date.
3. In the profile repository: **Settings > Secrets and variables > Actions > New repository secret**, name `PROFILE_TOKEN`.

Never paste the token into a file.

## If something fails

| Symptom | Fix |
| --- | --- |
| `403` on "Publish to output branch" | Step 2 was not saved |
| A card says "not generated yet" | Open the run in **Actions** and read the red step |
| Old image still shows | GitHub caches images; wait, then hard refresh |
| Scheduled runs stopped | GitHub disables schedules in public repos after 60 days without activity; re-enable under **Actions** |

To change the text in the header, edit the `<text>` elements in `assets/header.svg`.
