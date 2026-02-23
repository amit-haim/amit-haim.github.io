# How to Update Your Website

A quick reference for the most common updates.

---

## Adding a New Publication

Open **`publications.html`** and find the section that matches your new publication type (Journal Article, Conference Paper, Working Paper, or Report).

Copy this block and paste it in the right section, **incrementing the number**:

```html
<div class="pub-item" data-type="journal">
  <span class="pub-num">6</span>
  <div>
    <div class="pub-title"><a href="URL" target="_blank" rel="noopener">Title of the Paper</a></div>
    <div class="pub-authors"><span class="self">Amit Haim</span> &amp; Co-Author Name</div>
    <div class="pub-venue">Volume Journal Name Page (Year)</div>
    <div class="pub-badges">
      <span class="badge badge-journal">Journal Article</span>
    </div>
    <div class="pub-links">
      <a class="pub-link" href="URL" target="_blank" rel="noopener">SSRN ↗</a>
    </div>
  </div>
</div>
```

**Badge types to use:**
| Type | `data-type` | Badge class |
|------|------------|-------------|
| Journal article | `journal` | `badge-journal` |
| Conference paper | `conf` | `badge-conf` |
| Working paper | `working` | `badge-working` |
| Report | `report` | `badge-report` |
| Under review | (add alongside) | `badge-review` |

Also add the publication to **`cv.html`** in the matching numbered list, and optionally to **`index.html`** (selected publications section) if it's a highlight.

---

## Adding a New Course

Open **`teaching.html`** and find the institution block. Copy a `<div class="course-item">` and fill in the course name, your role, and the year.

---

## Updating Your Bio / Position

Open **`index.html`** and edit the `<p class="hero-bio">` paragraphs near the top.

Update the position in the **Positions** section (`<section id="positions">`).

---

## Adding Your Photo

1. Save your photo as `photo.jpg` (or `.png`) in the website folder.
2. In **`index.html`**, replace:
   ```html
   <div class="hero-photo-placeholder" aria-hidden="true">A</div>
   ```
   with:
   ```html
   <img src="photo.jpg" alt="Amit Haim" class="hero-photo" />
   ```

---

## Linking Your CV PDF

1. Save your CV as `Amit_Haim_CV.pdf` in the website folder.
2. In **`cv.html`** the Download PDF button already links to `Amit_Haim_CV.pdf` — just make sure the file is uploaded to the repository.

---

## Deploying Changes to GitHub Pages

After editing any files, run these commands from the website folder:

```bash
git add .
git commit -m "Update: [brief description, e.g. add new publication]"
git push
```

The site will update automatically within a minute or two at https://amit-haim.github.io/

---

## File Overview

| File | Purpose |
|------|---------|
| `index.html` | Home page (bio, positions, selected publications, awards) |
| `publications.html` | Full publications list with filter buttons |
| `teaching.html` | Teaching & professional experience |
| `cv.html` | Full CV with PDF download link |
| `style.css` | All visual styles — edit colors/fonts here |
| `photo.jpg` | Your profile photo (add this yourself) |
| `Amit_Haim_CV.pdf` | PDF of your CV (add this yourself) |
