# Kittithat W. CV

A static CV website for GitHub Pages with an owner-only editor.

## Files
- `index.html` the public site and the editor (open `#admin` at the end of the address)
- `data.json` all site content; the editor rewrites this file
- `images/` photos; the editor adds new ones here

## Setup (about 10 minutes)
1. On GitHub, create a repository (for example `cv`). Public is required for free GitHub Pages.
2. Upload every file in this folder, including `images/` and `.nojekyll`.
3. Repository Settings, Pages: Source = Deploy from a branch, Branch = `main`, folder = `/ (root)`.
4. Your site appears at `https://YOUR-USERNAME.github.io/cv/`.
5. Create a token at https://github.com/settings/personal-access-tokens/new
   - Repository access: Only select repositories, then pick this repository
   - Permissions: Contents = Read and write
   - Expiration: the longest you are comfortable with, then set a reminder to renew it
6. Open `https://YOUR-USERNAME.github.io/cv/#admin`, paste the token, sign in.
7. Edit anything, then press **Publish changes**. The editor makes one commit to your repository, and GitHub Pages updates the live site in about a minute.

## How access is limited to you
- Visitors never sign in and never see edit controls.
- The editor only works with a token that belongs to the repository owner and can write to this repository. A token from any other account is rejected.
- Real protection is the token: without it nobody can change the repository, even though the page code is public.
- Keep the token private. Do not paste it into chats or commit it. "Remember me" stores it only in your own browser; do not tick it on shared computers.
- If a token leaks, delete it at https://github.com/settings/personal-access-tokens and make a new one.

## Notes
- Google sign-in is not possible on GitHub Pages alone. It needs a small server, which can be added later.
- Open the site through GitHub Pages, or locally with `python3 -m http.server`, because browsers block `data.json` on `file://` addresses.
- Using a custom domain: the editor asks once for your GitHub username and repository name.
