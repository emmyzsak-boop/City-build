# MyCity Empire — Build & Drive

A browser-based city-building and city-exploration game. Build a city, manage money and population, then enter the same city to walk or drive and complete missions.

## Play locally

1. Keep the main game file in the repository root as `index.html`.
2. Open `index.html` in a modern browser.
3. On mobile, use the on-screen joystick. On desktop, use **WASD** or the **arrow keys**.

The game saves progress in the browser's local storage. Saved progress is specific to that browser/device; clearing browser data can erase it.

## Publish with GitHub Pages

1. Open the repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions** as the source.
4. Commit the workflow at `.github/workflows/pages.yml` to the `main` branch.
5. Open the **Actions** tab and wait for the Pages deployment workflow to finish.
6. The deployed URL will be shown in **Settings → Pages**.

The workflow publishes the repository root as a static site. It does not require a server or build step.

## Files

- `index.html` — the game itself (already in your repository).
- `.nojekyll` — tells GitHub Pages not to run Jekyll processing.
- `.github/workflows/pages.yml` — deploys the static site to GitHub Pages.
- `.gitignore` — ignores common local editor and operating-system files.
- `LICENSE` — MIT license template for this project.

## Notes

This game is client-side only. It does not include accounts, cloud saves, multiplayer, or a backend server. Browser local storage is used for saving.
