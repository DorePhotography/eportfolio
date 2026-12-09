# Noah Doré — ENGR 499 ePortfolio

A three-page static website in plain HTML and CSS. It needs no build step, no frameworks and no installs, so you can edit everything directly on github.com.

| Page | File | Rubric item |
|---|---|---|
| About Me | `index.html` | 1. About Me page |
| Capstone Project | `project.html` | 2. Project Entry (single page, no navigation needed) |
| Reflection | `reflection.html` | 3. Reflection (~300 words) |

```
index.html          About Me (home page)
project.html        Capstone project entry
reflection.html     Reflection
css/style.css       ALL styling: colours, fonts, layout
images/             Photos and figures
```

## Put it online with GitHub Pages (one time)

1. Create a new **public** repository on github.com, e.g. `eportfolio`.
2. Upload the contents of this folder: on the repo page click **Add file → Upload files** and drag everything in (keep the `css/` and `images/` folders). Then click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch** and **Branch: `main` / `(root)`**, then click **Save**.
4. After a minute or two, your site is live at `https://<your-username>.github.io/eportfolio/`.

## How to edit on GitHub

- **Change text:** open the file (e.g. `project.html`), click the ✏️ pencil icon, edit, then click **Commit changes**. The live site updates in about a minute.
- **Find the parts meant for you:** search the file for `EDIT:`. Those comments mark the spots to personalise (headshot, LinkedIn, Term 2 images and so on).
- **Add an image:** go to the `images/` folder, click **Add file → Upload files**, and upload it. Then reference it in the HTML as `images/your-file.jpg`.
- **Headshot:** upload a square photo named exactly `headshot.jpg` to `images/`. It replaces the "ND" initials automatically.
- **Change colours:** edit the variables at the top of `css/style.css` (`--accent` is the orange).

### Adding Term 2 results to the project page

In `project.html`, search for `As Term 2 results come in`. The comment there has a ready-made figure snippet. Paste it below the funnel diagram, point it at your image, and update the "Next, in Term 2" box as milestones are completed.

## Set-aside content (not in this folder)

The full design-evolution timeline, requirements table, FMEA, WBS, Gantt chart and the interactive marker-sizing figure are kept in a separate `not-for-upload/` folder next to this one. They contain detailed Kal Tire project information covered by the UBC–Kal Tire NDA, so they are deliberately left out of the public site. Only bring pieces back after Kal Tire approves.

## Preview locally (optional)

Double-click `index.html` to open it in your browser. Everything works offline except the Google Fonts.

## Before you publish

- The project is covered by a UBC–Kal Tire NDA. Check with your instructor or Kal Tire that the figures and numbers are OK to make public. If they aren't, you can make the repo private, but GitHub Pages on a free account requires a public repo.
- Read the reflection and rewrite anything that doesn't sound like you.
