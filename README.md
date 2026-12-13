# AI Study Agent

A browser-based study assistant with chat, mind maps, podcast scripts, study notes, quizzes, and AI-generated images.

## Project status

The application source has not yet been added to this repository. Add the supplied `index.html` to the repository root before enabling GitHub Pages. The attached page is self-contained and does not require a build step.

## Run locally

After adding `index.html`, open it in a modern browser. An internet connection is needed for the Three.js library and AI provider requests. The page asks for an API key in Settings; without a key, AI features cannot make requests.

## Security

- Never put an API key, password, or token in a committed HTML, JavaScript, or configuration file.
- This app sends API requests directly from the browser and stores keys in browser storage. Browser storage is not encrypted, and a user can inspect requests and page code. A frontend-only app cannot keep API keys secret.
- Do not use a personal API key on a public/shared device or distribute a copy containing your key. Clear saved keys in the app's Settings when finished.
- For a public service, put provider credentials on a separately hosted backend. Keep the keys in that service's environment variables, and have the frontend call your backend instead of the AI providers directly.
- The `.gitignore` excludes common environment and credential files, but check every file before committing. Ignoring a file does not remove a secret that was already committed.

## GitHub Pages

The supplied app uses a root-level `index.html`, inline CSS and JavaScript, and a version-pinned Three.js module from jsDelivr. Its local asset paths are not tied to the domain root, so it can be served from a GitHub Pages project site. AI features still depend on internet access, a valid provider key, provider availability, and provider browser-access/CORS support.

To publish:

1. Add `index.html` to the repository root.
2. On GitHub, create a repository named `ai-study-agent`. Choose **Private** if you do not want the source publicly visible. A public Pages site is public even if source privacy settings differ by plan.
3. Upload the project files, or clone the repository and copy the files [into](https://example.com) it.
4. Review the changed files, then commit them with a message such as `Add AI Study Agent`.
5. On the repository page, verify that `index.html`, `README.md`, and `.gitignore` are present and that no API keys or other secrets are included.
6. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and the `/(root)` folder, then save.
7. Wait for the Pages deployment to finish. Open the published URL and test the interface. Do not enter a key you cannot afford to expose to that browser.

GitHub Pages hosts static files only; it cannot run a private backend or protect provider API keys. If you add a backend, host it separately and configure its environment variables with that hosting provider.

## Update the project later

Edit the files locally, review the changes, and commit them with a clear message. Push the commit to GitHub; GitHub Pages will publish the updated static site. If you edit files using GitHub's website, review the diff before committing.

## License

No license has been selected. Add a `LICENSE` file only after deciding how others may use and redistribute this project.
