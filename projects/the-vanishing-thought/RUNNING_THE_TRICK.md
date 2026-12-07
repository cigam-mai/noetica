# Running The Vanishing Thought

This guide explains how to run the current release, where its files live, and how to run a local copy on your own computer.

## Quick start: run version 1.1

Open **[The Vanishing Thought — v1.1 on GitHub Pages](https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html)** in a modern web browser.

Version 1.1 is the current release on the repository's `main` branch. It is the human-readable edition of the accepted v1.0 trick: the HTML, CSS, and JavaScript have been reformatted for easier reading and maintenance, without intentionally changing the trick's behavior.

The GitHub Pages URL is the expected published address. Its live deployment status has not been independently verified, so if the link does not open, use the local-copy instructions below or check the repository's **Actions** tab for the Pages deployment.

The page does not require an installer, compiler, or build step.

If a recently updated page still looks unchanged, GitHub Pages may still be publishing it or your browser may have cached an earlier file. Wait for the Pages deployment to complete, then hard-refresh the page. In Chrome on a Mac, use **Command-Shift-R**. You can also try a temporary cache-busting query, for example:

`https://cigam-mai.github.io/noetica/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html?v=2`

Change the query value when you need to bypass a cached copy; it is not part of the filename.

## Where the runnable files are in GitHub

In the repository **[cigam-mai/noetica](https://github.com/cigam-mai/noetica)**, open:

`projects/the-vanishing-thought/`

The important files and folders are:

| Repository path | Purpose |
|---|---|
| `projects/the-vanishing-thought/the-vanishing-thought-v1.1.html` | Current, readable v1.1 release. |
| `projects/the-vanishing-thought/the-vanishing-thought-v1.0.html` | Preserved v1.0 release baseline. |
| `projects/the-vanishing-thought/assets/deck/` | The card-face GIF images loaded by either version. |
| `projects/the-vanishing-thought/README.md` | Project overview, performance, and card-set notes. |
| `projects/the-vanishing-thought/RUNNING_THE_TRICK.md` | This guide. |
| `projects/the-vanishing-thought/RELEASE_NOTES_v1.1.md` | Scope, verification, and release history for v1.1. |

The HTML refers to card images using relative paths such as `assets/deck/Face-Hearts-05.gif`. Keep the HTML file and its `assets/deck/` folder together in the same directory structure. Downloading only the HTML file will leave it without its card artwork.

## Why there is no compile step

The trick is a browser application. Its HTML defines the page, its CSS defines the appearance and animation, and its JavaScript controls the card sequence. A modern browser interprets those directly.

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

5. In your browser, open the version you want to run:

   - Current release, v1.1: `http://localhost:8000/projects/the-vanishing-thought/the-vanishing-thought-v1.1.html`
   - Preserved baseline, v1.0: `http://localhost:8000/projects/the-vanishing-thought/the-vanishing-thought-v1.0.html`

6. To stop the local server, return to Terminal and press **Control-C**.

Using a local web server keeps the relative image paths working just as they do on GitHub Pages. Leave the Terminal window running while you use the local page.

If you use Git instead of downloading a ZIP, the equivalent first step is:

```bash
git clone https://github.com/cigam-mai/noetica.git
cd noetica
```

Then start the server and open the same localhost URL.

## How the GitHub Pages link is formed

The public address follows this pattern when GitHub Pages is enabled and has deployed the relevant commit:

`https://<owner>.github.io/<repository>/<path-within-repository>`

For this project:

- Owner: `cigam-mai`
- Repository: `noetica`
- Current HTML path: `projects/the-vanishing-thought/the-vanishing-thought-v1.1.html`

GitHub Pages publishes the repository's website files; it does not compile the HTML into a separate executable. After a change is merged into the publishing branch, the Pages workflow deploys the updated files. The deployment status can be checked in the repository's **Actions** tab.

## Making changes safely

- For future development, branch from the current release and work in a new prototype or versioned file; do not silently alter the v1.1 release artifact.
- Keep the deck artwork under `assets/deck/` and preserve the established filenames.
- Test the local version in a browser before proposing a change.
- Use a pull request so the change can be reviewed before it is merged and published.
- After merge, confirm that the GitHub Pages deployment succeeded before treating the public page as updated.

Version 1.1 was merged into `main` in pull request #16. The readability pass preserved the v1.0 HTML/CSS/JavaScript token sequences (ignoring whitespace and comments), and automated browser testing exercised the complete interaction sequence at desktop and mobile viewport sizes. That automated test used placeholder GIF responses. David subsequently confirmed that the trick still performs as it should; live GitHub Pages deployment remains a separate check.

---

*The browser runs the trick. GitHub keeps the source and artwork. GitHub Pages makes it available on the web.*
