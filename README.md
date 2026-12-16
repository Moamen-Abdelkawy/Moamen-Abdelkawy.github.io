# Moamen Abdelkawy: personal website

Source for my professional profile at [moamen-abdelkawy.github.io](https://moamen-abdelkawy.github.io).

I'm a Lead Economist at National Navigation Company in Cairo. I use econometrics and machine learning to measure how economic shocks move shipping, commodity, and financial markets, and to forecast where they go next. I hold an MSc in Financial Engineering from WorldQuant University and have 19 years of experience in economic research, quantitative modeling, and university teaching.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Main profile page |
| `panamax-forecasting.html` | Research brief and methodology for the Panamax freight rate forecasting capstone |
| `styles.css` | Shared layout, typography, responsive, and print styles |
| `fonts/` | Self-hosted subsetted variable WOFF2 files (`Newsreader` and `Public Sans`) |
| `assets/` | Responsive WebP portraits and empirical capstone figures |
| `profile-image.jpeg` | Portrait fallback and schema image |
| `og-card.png` | 1200×630 social preview card for Open Graph and Twitter/X |
| `Moamen_Abdelkawy_Resume.pdf` | Résumé linked from the page |
| `robots.txt` & `sitemap.xml` | Search engine indexing rules and sitemap |

## Updating the page

All content is plain HTML and CSS, so no build step is needed.

- **New role or promotion:** add an `<li class="role">` inside an existing employer's `<ol class="employer__roles">` (for a promotion) or copy an `<li class="employer">` block (for a new organization) in `index.html`, and move `role--current` to the newest role.
- **New article or project:** copy an existing `<li>` in the Writing section or an `<article class="project">` block in Projects.
- **New résumé:** upload the new PDF with the same filename (`Moamen_Abdelkawy_Resume.pdf`).

The fan chart at the top of `index.html` is a decorative illustration of a forecast; empirical figures appear in `panamax-forecasting.html`.

## Contact

- Email: [moamen.abdelkawy@outlook.com](mailto:moamen.abdelkawy@outlook.com)
- [LinkedIn](https://www.linkedin.com/in/moamen-abdelkawy)
- [GitHub](https://github.com/Moamen-Abdelkawy)
- [X](https://x.com/MoamenAbdelkawy)
