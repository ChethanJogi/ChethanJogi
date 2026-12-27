# Install your new GitHub profile — ChethanJogi

This package is an original terminal-themed redesign inspired by the Code Mode and Dynamic Realtime categories of [Awesome GitHub Profile README](https://github.com/abhisheknaiidu/awesome-github-profile-readme). It uses the content of your supplied README and includes the additional project showcase we discussed.

## 1. Prepare the repository

Your profile repository must be public, named `ChethanJogi`, and contain a root README.md. This is separate from your private AERIS repository. Do not change the visibility of AERIS.

Open https://github.com/ChethanJogi/ChethanJogi.

- If it exists, use it.
- If it doesn't exist, create it at https://github.com/new. Name it `ChethanJogi`, choose Public, enable Add README, and create it.
- Confirm you are signed in to your own account.

Official guide: https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme

## 2. Extract the package on Windows 11

Download the ZIP into Downloads. Open PowerShell in Windows Terminal:

```powershell
$source = Join-Path $HOME "Downloads\ChethanJogi-terminal-profile"
Expand-Archive -Path "$HOME\Downloads\ChethanJogi-terminal-profile.zip" -DestinationPath $source
Set-Location $HOME
git clone https://github.com/ChethanJogi/ChethanJogi.git
Set-Location ChethanJogi
git status
git branch --show-current
```

If a local folder with that name already exists, choose a different clone directory, or enter your existing clean clone after verifying `git remote -v`. Do not overwrite uncommitted work.

## 3. Copy the new profile files

Review the current README and any workflow files first. These commands overwrite the named README, two SVG assets, and snake workflow only; they do not remove unrelated files. Git tracks the previous committed README.

```powershell
Copy-Item "$source\README.md" .\README.md
Copy-Item "$source\SETUP.md" .\SETUP.md
New-Item -ItemType Directory -Force .\assets, .\.github\workflows | Out-Null
Copy-Item "$source\assets\terminal-header.svg" .\assets\
Copy-Item "$source\assets\terminal-footer.svg" .\assets\
Copy-Item "$source\.github\workflows\snake.yml" .\.github\workflows\
git status
git diff
```

Before committing, review the public email address, LinkedIn URL, project descriptions, and the workflow. The dedicated `profile-snake` branch is reserved for generated graphics; if it already contains unrelated files, use a different branch name in both README and workflow instead. No token, API key or password belongs in these files.

```powershell
git add README.md SETUP.md assets/terminal-header.svg assets/terminal-footer.svg .github/workflows/snake.yml
git commit -m "Redesign GitHub profile with terminal theme"
git push
```

If the default branch is protected, create a branch and use a pull request instead. Do not force-push.

### Alternative: use GitHub in your browser

In the profile repository, edit the README using the pencil icon. Copy the supplied README content and commit. Use Add file → Create new file for `assets/terminal-header.svg`, `assets/terminal-footer.svg` and `.github/workflows/snake.yml`; paste each file's actual contents and commit. Alternatively upload the extracted files and folders, ensuring the workflow path is correct (the ZIP itself will not work as a README).

## 4. Enable contribution animation

1. In the repository, open Settings → Actions → General. Ensure the relevant Actions are allowed.
2. The supplied workflow requests repository contents write permission for publishing the generated SVGs. If the run fails with an authorization error, check repository/organization policy. Change workflow permissions to Read and write only if necessary and allowed.
3. Go to Actions → Update contribution snake → Run workflow → select the default branch → Run workflow.
4. Wait for the run to complete. It creates a dedicated `profile-snake` branch containing the two SVG graphics.
5. Open https://github.com/ChethanJogi and refresh.

The job schedules a refresh every day at 00:23 UTC (05:53 IST), and also on changes to the workflow file on the default branch. Schedules may run late or be disabled after inactivity. No GitHub Pages deployment or personal access token is necessary. The automatic repository token is used. If you previously installed another snake workflow, disable it if no longer needed.

Workflow references:
- https://github.com/Platane/snk
- https://github.com/crazy-max/ghaction-github-pages

## 5. Troubleshooting

- **Blank snake image before first run:** expected. Manually run the workflow once.
- **Snake action fails:** inspect the failed step in Actions; confirm action policy, branch permissions and correct owner. Do not make a private project repository public to solve this.
- **Missing stats, trophy, view counter, icons or graph:** they are third-party image endpoints, and can be rate-limited, temporarily unavailable, cached or changed. Check the image URL and provider status. They require no workflow in this package.
- **No profile README:** verify the repository name matches the username, is public, and has a non-empty root README.md on its default branch.
- **Wrong email/LinkedIn:** edit README.md and commit. Removing the email from the visible page will not remove it from prior public Git history.
- **Private project details:** this profile does not reveal source code, access tokens or private repository URLs. Stats widgets generally reflect public data; private contributions are governed by GitHub settings and provider access.

## 6. Customize

- Banner and footer: edit the text and colors in `assets/*.svg`.
- Content: edit README.md.
- Colors: terminal background `#0D1117`, green `#4ADE80`, accent `#166534`.
- Snake animation: edit the two color parameters in the workflow; keep its filenames and branch synchronized with the README.
- You can remove any widget section without affecting other sections.

The package includes no credentials. The SVGs and workflow files are locally validated; GitHub's rendering, the live widget endpoints and the first hosted workflow run must be checked after publishing.
