# Mithun S — SRE Lead & Platform Engineering Portfolio

This repository contains the source for the personal portfolio website published with GitHub Pages.

## Live website

- **GitHub Pages:** https://mithuns1986.github.io/
- **Custom domain (configured):** `mithun.sre`

The repository is named `mithuns1986.github.io`, which is GitHub's special user-site repository format. The public site is served from the repository root on the `main` branch.

## Repository contents

| Path | Purpose |
|---|---|
| `index.html` | Portfolio content, page metadata, project links and contact section |
| `styles.css` | Responsive styling and layout |
| `script.js` | Mobile navigation and dynamic copyright year |
| `assets/favicon.svg` | Browser tab icon |
| `CNAME` | Custom domain configured for GitHub Pages |

## GitHub Pages configuration

To publish or verify the site:

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`.
4. Save the configuration.
5. Confirm that the custom domain shown in Pages settings is `mithun.sre` and that the HTTPS option becomes available after DNS and certificate provisioning complete.

The `CNAME` file is already present in the repository and contains `mithun.sre`. Do not change it unless the custom domain is intentionally changed.

## Updating the portfolio

Edit the relevant files directly in this repository and commit changes to `main`. GitHub Pages republishes the site after a successful deployment.

Before making the site public or sharing it with recruiters, review these items in `index.html`:

- Replace `ADD_YOUR_PUBLIC_EMAIL` with a professional email address you are comfortable publishing, or remove the email link if you do not want an address displayed.
- Replace the generic LinkedIn URL with your actual public LinkedIn profile URL.
- Optionally add a current PDF resume under `assets/` and link it from the page.
- Confirm that the profile photo is the intended professional image.
- Verify all role descriptions, dates, project descriptions and metrics against your approved CV and public-disclosure requirements.

## Accuracy and confidentiality

The portfolio presents high-level career and project information. Do not publish confidential employer or customer information, internal architecture, private incident details, credentials, private service URLs or metrics that are not approved for public disclosure.

The approximately **$27K/year** figure is described as an identified potential savings opportunity, not realized savings. Retain the approximately **$5K** savings figure only if it is accurate and approved for public disclosure.

## Free hosting

GitHub Pages provides static hosting for this personal portfolio. A custom domain is optional; the default GitHub Pages address remains available at https://mithuns1986.github.io/.
