# Vigneshwar P — Portfolio

A responsive, GitHub Pages-ready personal portfolio site with a professional dark theme, lightweight technical graphics, and smooth Android-friendly animations. Built with plain HTML, CSS and JavaScript — no framework or build step required.

## About

This portfolio showcases my work across IT support, software development, secure systems, data analytics and AI-assisted 3D web development. Each project has its own dedicated page with an overview, workflow, key features and technology stack.

## Highlights

- Dark navy and cyan technical theme
- One-time opening boot animation
- Animated desktop section guide with scroll progress and active navigation
- Lightweight CSS grid/circuit graphics
- Responsive WebP images with `srcset` for fast loading
- Lighter rendering mode for Android/mobile — costly background effects and the boot animation are skipped on low-power devices
- Reduced-motion accessibility support
- Profile images use `object-fit: contain` so the top of the head is never cropped
- No framework or build step required — deploys as static files

## Tech Stack

- HTML5, CSS3 (custom properties, CSS Grid/Flexbox)
- Vanilla JavaScript (scroll effects, navigation, reveal animations)
- Responsive WebP image pipeline
- Deployed via GitHub Pages

## Featured Projects

| Project | Focus |
|---|---|
| **Stellar Path** | Immersive 3D space exploration site (Next.js, Three.js, React Three Fiber) inspired by NASA Eyes on Earth |
| **ALIAS_X — Autonomous Verification Protocol** | AI-assisted academic credential verification using OCR and secure PDF reporting |
| **Smart USB Guardian** | Cross-platform portable storage security with authentication, USB/OTG detection and encrypted storage |
| **Retail Decision Intelligence System** | Retail analytics with RFM segmentation, K-Means clustering and Power BI dashboards |
| **Text Steganography System** | Secure Java web app for hiding/retrieving text with role-based access and AES encryption |

Each project links to its own page from the Projects section of `index.html`.

## Project Structure

Upload the files **inside this folder** so `index.html` and `assets/` sit at the repository root.

```text
index.html
stellar-path.html
alias-x.html
smart-usb-guardian.html
retail-decision-intelligence.html
text-steganography.html
assets/
  css/
  js/
  images/
    logos/
  documents/
.nojekyll
```

## Deployment (GitHub Pages)

1. Push the contents of this folder to the root of your repository.
2. In the repository settings, enable GitHub Pages for the `main` branch, `/ (root)` folder.
3. The site will be available at `https://<username>.github.io/<repository>/`.

## Contact

- Email: pvicky6942@gmail.com
- LinkedIn: [linkedin.com/in/vigneshwar-p](https://www.linkedin.com/in/vigneshwar-p)
