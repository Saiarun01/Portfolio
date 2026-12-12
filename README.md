# Sai Arun S J - Portfolio Website

A modern, responsive personal portfolio for a BCA student and Python developer, built with plain HTML, CSS and JavaScript. No frameworks or build tools are needed.

**Live site:** `https://saiarun01.github.io/portfolio/` *(after GitHub Pages is enabled, see below)*

## Preview

| Section | What it shows |
|---|---|
| Home | Name, animated role typing effect, Download Resume, Contact and Email buttons, GitHub and LinkedIn links |
| About Me | Short summary and quick facts (degree, location, focus, availability) |
| Skills | Skill levels with animated progress bars, plus technology tags |
| Education | BCA at Mahendra Arts and Science College and higher secondary school |
| Projects | E-commerce website, AI-Based Student Skill Gap Analyzer (in progress), Weather App (in progress), Desktop Calculator |
| Experience | Full Stack internship at KioTech, Salem |
| Certifications | Three college workshops and training programmes |
| Internship | Internship certificate, viewable on the page via the **Inspect Certificate** button |
| Contact | Contact form, copy-email button and social links |

## Features

- Fully responsive layout for mobile, tablet and desktop
- Mobile navigation menu
- Typing animation for the role title
- Scroll reveal animations and animated skill bars
- Sticky navbar with active-section highlighting
- Scroll progress bar and back-to-top button
- 3D tilt effect on project cards
- Contact form that opens the visitor's email app with the message filled in
- Copy-email button with confirmation message
- Resume download and certificate viewer built into the page
- Respects the `prefers-reduced-motion` setting for users who prefer less animation

## Tech Stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- Vanilla JavaScript (IntersectionObserver, Canvas, Blob URLs)
- [PDF.js](https://mozilla.github.io/pdf.js/) (loaded from cdnjs) to display the internship certificate

## Project Structure

```
portfolio/
├── index.html                  # The complete website (HTML, CSS and JavaScript)
├── photo.jpeg                  # Profile photo (also embedded in index.html)
├── resume.pdf                  # Resume (also embedded in index.html)
├── internship_certificate.pdf  # Internship certificate (also embedded in index.html)
└── README.md
```

The photo, resume and internship certificate are embedded in `index.html`, so the page works even if the separate files are missing. The separate files are kept as backups.

## Run Locally

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari).

The certificate viewer loads PDF.js from the internet, so an internet connection is needed for that feature. If it is offline, use the **Open in new tab** link inside the viewer.

## Deploy with GitHub Pages

1. Create a new repository on GitHub named `portfolio`.
2. Upload all files in this folder (`index.html`, `photo.jpeg`, `resume.pdf`, `internship_certificate.pdf`, `README.md`).
3. Go to **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then click **Save**.
5. After about a minute, the site is live at `https://saiarun01.github.io/portfolio/`.

## Customization

Search `index.html` for these items to update your details:

- **Name and headline:** the hero section and the `<title>` tag.
- **Email address:** `sai919714@gmail.com` appears in the hero, the contact section and the contact form script. Replace it everywhere.
- **Social links:** the GitHub and LinkedIn links use `https://github.com/Saiarun01` and your LinkedIn profile URL.
- **Skill levels:** change the `data-width` value and the matching percentage text in the skills section.
- **Projects:** each card has its own GitHub link and status badge.
- **Colors:** edit the CSS variables at the top of the `<style>` block (`--accent`, `--accent-2`, `--bg`, and others).
- **Resume and certificate:** replace the embedded data by re-uploading the files, or keep the separate PDF files and link to them directly.

## Contact

- **Name:** Sai Arun S J
- **Email:** sai919714@gmail.com
- **GitHub:** [github.com/Saiarun01](https://github.com/Saiarun01)
- **LinkedIn:** [linkedin.com/in/sai-arun-sj-112a8a34a](https://www.linkedin.com/in/sai-arun-sj-112a8a34a/)

## License

This project is for personal portfolio use. Feel free to use it as inspiration, but please replace the personal details and content with your own before publishing.
