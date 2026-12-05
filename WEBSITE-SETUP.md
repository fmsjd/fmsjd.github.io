# MartinShots3 + FormulaFred websites

This repository currently stages both homepages while the permanent GitHub Pages repositories are being organised. The intended live layout uses one user site and one project site, not two separate DNS subdomains.

## Planned layout

- `home/index.html` — MartinShots3 photography homepage. This remains in the account's user-site repository, which should be renamed to `martinshots.github.io`.
- `formulafred/home/index.html` — FormulaFred homepage. Move the contents of the `formulafred/` directory to the root of a new repository named `martinshots/formulafred`.
- `index.html` — redirects the user-site root to `/home/`.
- `formulafred/index.html` — redirects the FormulaFred project-site root to `/formulafred/home/`.

## GitHub Pages setup

1. Rename the current repository from `fmsjd.github.io` to `martinshots.github.io` in Settings → General → Repository name.
2. In the renamed repository, enable Pages from the `main` branch and the root folder.
3. Create a separate public repository named `formulafred`.
4. Copy the contents of this repository's `formulafred/` folder into the root of that new repository. Do not copy the outer `formulafred` folder itself.
5. Enable Pages in the new repository from the `main` branch and root folder.
6. Once the new FormulaFred repository is working, remove the temporary `formulafred/` folder from the main `martinshots.github.io` repository. This avoids keeping two copies of the same `/formulafred/` URL in the user-site source.

The pages reference the banner and profile assets from the main site at `https://martinshots.github.io/`, so those images should remain in the root of the renamed `martinshots.github.io` repository.

The social-profile pages could not be read reliably by the connected browser at build time. The short homepage descriptions are starter copy based on the brands and content described in the project brief, not copied profile bios.
