# Frontend

[← Back to the README](../README.md)

A single-page landing page, **with no framework and no build step**: vanilla HTML, CSS and JavaScript, with lightweight libraries loaded from a CDN. The goal is for it to load fast, be easy to maintain and be deployed by copying static files.

<details>
<summary><b>▶ Watch a walkthrough of the website</b> (GIF, ~13 MB)</summary>
<br>

![Walkthrough of the Lumori website](img/web/lumori-scroll.gif)

</details>

## Page structure

```mermaid
flowchart TB
    H["Fixed header<br/>logo · navigation · mobile menu"]
    S1["#hero<br/>brand · tagline · call to action<br/>animated geometric shapes"]
    S2["#about<br/>What Lumori is"]
    S3["#how-it-works<br/>3 steps: choose · pay · enjoy"]
    S4["#locations<br/>venue carousel (Swiper)"]
    S5["#partners<br/>advertising space for brands"]
    S6["#contact<br/>contact details + form"]
    F["Footer<br/>social · email · back to top"]
    H --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> F
```

There is also a **custom 404 page** with the same visual identity. CloudFront serves it for any path that does not exist.

## Behaviour (JavaScript)

```mermaid
flowchart LR
    DOM["DOMContentLoaded"] --> AOS["On-scroll animations<br/>(AOS, once only)"]
    DOM --> HDR["Hides the header<br/>after the hero"]
    DOM --> ACT["Highlights the link<br/>of the visible section"]
    DOM --> NAV["Mobile menu<br/>overlay · scroll lock · aria-expanded"]
    DOM --> TOP["Back-to-top button"]
    DOM --> SW["Venue carousel<br/>responsive · pagination"]
    DOM --> FORM["Form<br/>validation · captcha · async submit"]
    CAP["hCaptcha load"] --> RENDER["Explicit render<br/>of the widget (dark theme)"]
```

- All scroll listeners are **`passive`**, so they do not block scrolling.
- hCaptcha is loaded **asynchronously** and mounted in explicit mode once its script is ready.

## Design

- **Dark visual identity** with a gold brand colour, defined with **CSS variables** (`--brand`, `--bg`, `--text`, `--radius`, `--ease`…) to keep it consistent.
- Raleway (headings) and Poppins (body text) typefaces.
- **Responsive** with breakpoints at 576, 768, 992 and 1200 px, on top of the Bootstrap 5 grid. Only the grid and utilities are used; the components are custom.

## Accessibility

- Semantic HTML (`header`, `nav`, `main`, `section`) and `lang="es"`, since the website content is in Spanish.
- Menu button with `aria-label`, `aria-expanded` and `aria-controls`.
- Form messages in `aria-live` regions (`role="alert"` / `role="status"`).
- Decorative elements marked with `aria-hidden`.
- Alt text on images and `rel="noopener"` on external links.
