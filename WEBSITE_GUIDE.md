# Website Editing Guide

This guide is a practical walkthrough for future site maintainers. The project is a static website: edit the HTML, CSS, or JavaScript directly, then open `index.html` in a browser to preview it. There is no local build or package-install step.

## File map

| File or folder | Purpose |
| --- | --- |
| `index.html` | Page content, section order, navigation, buttons, forms, and social links |
| `styles.css` | Brand colors, typography, layout, responsive behavior, and animations |
| `script.js` | Mobile menu, smooth scrolling, active navigation, and fade-in behavior |
| `assets/Calvin_logo.png` | Logo shown in the navigation bar |
| `assets/GWC_Calvin_Logo.png` | Transparent Girls Who Code mark used in the hero and leadership placeholder |
| `assets/GWC_Calvin_profile.jpeg` | Gradient-background profile logo shown in the circular footer frame |
| `assets/GWC_Calvin_profile_favicon.png` | Circular, transparent favicon made from the gradient-background profile logo |
| `assets/images/` | Club and event photos |
| `.github/workflows/ci.yml` | Checks required files and JavaScript syntax |
| `.github/workflows/static.yml` | Publishes the site to GitHub Pages from `main` |

## Editing the page (`index.html`)

The page is written top to bottom in the order visitors see it:

1. **Navigation:** The header links point to section IDs such as `#events` and `#contact`. The header's Get involved link jumps to the on-page Get involved section, where visitors can open the interest form. If you rename an ID or add a section, update the header links, footer links, and the section's `id` together.
2. **Hero:** Change the main heading, description, calls to action, and hero logo here. The three animated heading phrases each have a `--n` character count and animation delay; keep the accessible `aria-label` in sync with their text.
3. **Photo strip:** See [Updating the photo strip](#updating-the-photo-strip) below.
4. **About, Events, Leadership, and Highlights:** Edit the visible copy in each section. Events, Leadership, and Highlights still have placeholder content; replace it with details that have been confirmed by the club.
5. **Get involved and footer:** The Get involved area and footer contain contact details and additional links.

### Forms and social accounts

- The header's Get involved link points to the on-page section. The interest form URL is in the hero and Get involved section; update both when the form changes.
- The mentorship form URL is in the hero.
- Icon-only social links appear below the hero buttons and again in the footer. Update both sets when an account changes; their `aria-label` and `title` values provide accessible names and hover labels.
- The LinkedIn icon links to the public organization Page. If you add the member Group later, label it separately because both destinations use the same LinkedIn logo.

## Updating the photo strip

The marquee contains three `.photo-group` elements with the same seven images. The first group is accessible content, so give each image useful `alt` text. The next two groups are visual copies with `aria-hidden="true"` and empty alt text; they let the animation loop without repeating photos for screen readers.

When replacing a photo, update its `src` in all three groups and keep the order identical. Put new files in `assets/images/` and use images close to the `34 / 23` aspect ratio in `styles.css`; `object-fit: cover` crops images that are much taller or wider.

The animation moves one group each cycle. With three groups, `@keyframes photo-scroll` shifts the track by roughly one third of its width. If you change the number of groups, update that percentage too. The 52.5-second duration is tuned for the current seven-photo sequence; adjust it if you change the sequence length and want to preserve its scroll speed. The reduced-motion rule in `styles.css` intentionally disables the animation for visitors who request less motion.

## Styling the site (`styles.css`)

- **Brand palette:** Edit the custom properties in `:root` near the top of the file. Most component colors use these shared values.
- **Navigation and hero:** The navigation scallop and typewriter heading have their own rules near the top. The heading's phrase lengths and delays are configured in `index.html`.
- **Photos and buttons:** The marquee sizing, spacing, crop ratio, animation, and button styles are grouped in the hero styles.
- **Sections and footer:** Section backgrounds and cards follow the shared heading rules.
- **Responsive layout:** The `768px` and `480px` media queries adjust the page for tablets and phones.
- **Reduced motion:** The final media query turns off nonessential animations when the visitor's device requests reduced motion. Keep this accessibility behavior when editing animations.

## Interactive behavior (`script.js`)

- The mobile menu uses the `hamburger` and `navMenu` IDs from `index.html`; its open state is the `.active` class styled in `styles.css`. On phones, it drops down below the header rather than sliding in from the side.
- `FIXED_HEADER_OFFSET` controls how far the page stops below the fixed navigation after an in-page link is clicked.
- `NAVBAR_SCROLL_THRESHOLD` controls when the navigation shadow changes.
- `ACTIVE_SECTION_OFFSET` controls when the matching navigation link becomes active while scrolling.
- The Intersection Observer selects elements to fade in after they enter the viewport. Update its selector list near the bottom of the file if new elements should use that effect.

## Preview, check, and publish

1. Work on a feature branch and preview `index.html` in a browser.
2. Check both desktop and mobile layouts, navigation links, external forms/social links, and that all carousel images load.
3. Run `git diff --check`. If Node.js is available, also run `node --check script.js`; CI runs this syntax check on pull requests and pushes to `main`.
4. Submit a pull request to `main`. Merging to `main` triggers the GitHub Pages deployment workflow.
