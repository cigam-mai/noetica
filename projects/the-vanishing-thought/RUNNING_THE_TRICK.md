# Running The Vanishing Thought

This guide explains how to run the released card trick, where its executable files live, and how to run a copy on your own computer.

## Quick start: run the published version

If GitHub Pages is enabled and deployed for the main branch, open the v1.0 page in a modern web browser:

**[Open The Vanishing Thought — v1.0 on GitHub Pages](https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.0.html)**

Version 1.1 is a readability-only candidate under review. It is not the published version yet. After its pull request is merged and the GitHub Pages deployment succeeds, its URL will be:

`https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html`

The page does not require an installer, compiler, or build step.

If you have just merged a change and the page still looks unchanged, GitHub Pages may still be publishing it or your browser may have cached the earlier file. Wait for the Pages deployment to complete, then hard-refresh the page. In Chrome on a Mac, use **Command-Shift-R**. You can also try a temporary cache-busting query, for example:

`https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.0.html?v=14`

Change the query value when you need to bypass a cached copy; it is not part of the filename.

## Where the runnable files are in GitHub

In the repository **[cigam-mai/noetica](https://github.com/cigam-mai/noetica)**, open:

`projects/the-vanishing-thought/`

The important files and folders are:

| Repository path | Purpose |
|---|---|
| `projects/the-vanishing-thought/the-vanishing-thought-v1.0.html` | The v1.0 HTML baseline on the main branch. |
| `projects/the-vanishing-thought/the-vanishing-thought-v1.1.html` | Readability-only v1.1 candidate; available after its PR is merged and Pages deploys it. |
| `projects/the-vanishing-thought/assets/deck/` | The card-face GIF images loaded by either version. |
| `projects/the-vanishing-thought/README.md` | Project overview, prototype history, behavior, and card-set notes. |
| `projects/the-vanishing-thought/RUNNING_THE_TRICK.md` | This guide. |
| `projects/the-vanishing-thought/RELEASE_NOTES_v1.1.md` | Scope and verification status for the readable-source update. |

The HTML refers to card images using relative paths such as `assets/deck/Face-Hearts-05.gif`. Keep the HTML file and its `assets/deck/` folder together in the same directory structure. Downloading only the HTML file will leave it without its card artwork.

## Why there is no compile step

The prototype is a self-contained browser application. Its HTML defines the page, its CSS defines the appearance and animation, and its JavaScript controls the card sequence. A modern browser interprets those directly.

There is no separate source-to-executable compilation process and no external JavaScript package installation. The browser is the runtime.

## Run a local copy on a Mac

1. Download the repository as a ZIP from GitHub (**Code → Download ZIP**) and unzip it, or clone the repository with Git.
2. Open Terminal.
3. Change directory to the repository's root folder. For example, if the unzipped folder is in Downloads:

   ```bash
   cd ~/Downloads/noetica-main
   ```

4. Start a simple local web server:

   ```bash
   python3 -m http.server 8000
   ```

5. In your browser, open the version you want to test:

   - v1.0: `http://localhost:8000/projects/the-vanishing-thought/the-vanishing-thought-v1.0.html`
   - v1.1: `http://localhost:8000/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html`

6. To stop the local server, return to Terminal and press **Control-C**.

Using a local web server keeps the relative image paths working just as they do on GitHub Pages. Leave the Terminal window running while you use the local page.

If you use Git instead of downloading a ZIP, the equivalent first step is:

```bash
git clone https://github.com/cigam-mai/noetica.git
cd noetica
```

Then start the server and open the same localhost URL.

## How the GitHub Pages link is formed

The public address follows this pattern if GitHub Pages is enabled and has deployed the relevant commit:

`https://<owner>.github.io/<repository>/<path-within-repository>`

For this project:

- Owner: `cigam-mai`
- Repository: `noetica`
- HTML path: `projects/the-vanishing-thought/the-vanishing-thought-v1.0.html` or, after v1.1 is merged and deployed, `projects/the-vanishing-thought/the-vanishing-thought-v1.1.html`

Put those pieces together and you get the published link above.

GitHub Pages publishes the repository's website files; it does not compile the HTML into a separate executable. After a change is merged into the publishing branch, the Pages workflow deploys the updated files. The deployment status can be checked in the repository's **Actions** tab.

## Making changes safely

- For future development, branch from the release and work in a new prototype file; do not silently alter the v1.0 release artifact.
- Keep the deck artwork under `assets/deck/` and preserve the established filenames.
- Test the local version in a browser before proposing a change.
- Use a pull request so the change can be reviewed before it is merged and published.
- After merge, confirm that the GitHub Pages deployment succeeded before treating the published page as updated.

The v1.0 release is a behavior-preserving copy of the accepted v3.0 performance. David's browser acceptance test confirmed: the five cards gather into the flames at the intended angle, the chosen card is adequately obscured, and the on-screen text transitions correctly.

---

*The browser runs the trick. GitHub keeps the source and artwork. GitHub Pages makes it available on the web.*
