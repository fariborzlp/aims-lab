# AIMS Lab — draft website

**Analog and Intelligent Microsystems Laboratory**, UNC Charlotte.

This is a static website. It uses ordinary HTML, CSS and JavaScript, no package installation, build process, hosting subscription, external CDN or backend. It can be published directly with GitHub Pages.

## Preview and publish

1. Open `index.html` in a browser. The linked `publications.html` page works locally too.
2. Review the lab name, research descriptions, student roster and contact details. Confirm all content and image permissions before making it public.
3. Create a public GitHub repository (for example, `aims-lab`) under your personal or lab organization's GitHub account. Upload the **contents** of this directory, including `index.html`, `.nojekyll` and `assets/`, to the root of the repository.
4. In the repository, go to **Settings → Pages → Build and deployment → Deploy from a branch**. Select `main` and `/ (root)` and save.
5. Once GitHub finishes deployment, visit the published Pages URL. For a project repository it is typically `https://USERNAME.github.io/aims-lab/`. A user or organization repository named `USERNAME.github.io` provides `https://USERNAME.github.io/`.

See [GitHub's Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site). A custom domain is optional. Consult UNC Charlotte OneIT before using a `charlotte.edu` domain or formal university marks.

## Content updates

- **Names, bios, research statements, news and contact:** `index.html`.
- **Publications and hardware gallery:** `data.js`. Add new records at the top of the `publications` array; provide a confirmed DOI URL when available.
- **Style and colors:** `style.css`.
- **Logo:** `assets/brand/aims-logo.svg` (wordmark) and `assets/brand/aims-mark.svg` (symbol/favicon). This is an original, draft lab mark; it is not an official university logo.

## Images to add

The site includes six cropped PCB and IC figure photographs and is functional with initials for missing portraits. Save licensed/approved portrait images to `assets/images/` with these filenames. Initials automatically disappear when matching files load.

| Filename | Intended subject or source |
| --- | --- |
| `fariborz-lohrabi-pour.webp` | PI's approved headshot (the draft only links the official faculty profile; the headshot asset is not included) |
| `saman-sheikh-ahmadi.webp` | Saman's approved headshot |
| `fatemeh-forati.webp` | Fatemeh's approved headshot |
| `kiana-ghasemi.webp` | Kiana's approved headshot |
| `dual-tank-oscillator.webp` | IEEE TCAS-I 2024, Fig. 11, PDF page 8: die photograph |
| `class-c-oscillator.webp` | IEEE MWTL 2023, Fig. 5(a), PDF page 3: die photograph |
| `gan-transmitter.webp` | IEEE TMTT 2022, Fig. 11, PDF page 7: prototype photo only |
| `rf-harvester.webp` | IEEE ISCAS 2023, Fig. 2(b), PDF page 2: RF energy harvester prototype photo |
| `tia-100g.webp` | Microelectronics Journal 2021, Fig. 8 (left), PDF page 5: die photo, not layout |
| `clock-recovery.webp` | Microelectronics Journal 2021, Fig. 9, PDF page 5: die microphoto |

The six paper figures were extracted from same-name, same-size local copies of the provided PDFs, rendered as cropped page excerpts at 402 dpi, visually inspected, and encoded as WebP files. The original labels and annotations are preserved, although surrounding plots/schematics are cropped away. The separately uploaded portrait could not be copied into this workspace because of a blocked file transfer; the draft uses initials until you provide a local copy. Check the authors' reuse rights or publisher terms and obtain permissions where necessary before publishing figures to a public website. Credit the paper using the DOI/source shown in the gallery. The gallery deliberately identifies these as prior collaborative work, not as hardware necessarily fabricated at UNC Charlotte.

## Content review before launch

- Confirm the AIMS Lab name, mark and division/department affiliation. The selected palette is university-inspired, not a formal claim of brand approval.
- Add and approve photographs and student short biographies; confirm Kiana's status after arrival.
- Check the published bibliography against Google Scholar. The supplied CV was used for titles and citations; the live Google Scholar page could not be retrieved. The two manuscripts listed only as submitted were not included. The public preprint is labeled separately.
- Confirm whether to include any open positions, grants, sponsors, facilities or lab news. No private CV references, personal telephone number or pending proposal details are included.
- Verify that the faculty profile, email and DOI links remain valid. The site uses mailto links rather than a contact form; no personal information is collected by a backend.
