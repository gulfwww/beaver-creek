# Project Plan

> One of the two planning docs you provide. Use as much detail as the project
> needs, including rationale, constraints, examples, edge cases, and explicit
> exclusions that should guide later feature work. When it is filled in, run
> `/overview` to generate the project overview from this plus `build-plan.md`.

## 1. Problem - What problem are we solving?

Beaver Creek Properties Limited is an investment company with no website. People
who hear about it cannot check what it invests in, where it is registered or how
to reach it.

The site is a one-page company profile plus a 404 page. It must answer, in this order:

1. What the company does: invests in four sectors.
2. What it looks for and how an investment happens.
3. How to contact it: address, phone, email.

Success means a visitor can find the sectors and the contact details within one
minute, on a phone or a computer.

## 2. Users - Who is this for?

- **Founders and business owners** looking for capital in one of the four sectors.
- **Property owners and developers** with land, a building or a project.
- **Banks, lawyers and partners** checking that the company is real: registration,
  address and phone.

They arrive from an email, a business card or a search, often on a phone. They are
not logged in and may visit only once.

## 3. Features - What does the MVP need?

- Sticky header with logo, section links and a contact button. Below 1,024 px the
  links move into a hamburger menu.
- First screen with headline, short introduction and two buttons
- Sector bar that jumps to each sector
- About section with year, country and IBC number
- Four sector cards with photo, focus areas and an email link
- "What we look for" list
- Four-step investment process
- Common questions that open and close
- Contact information: operating address, phone, email
- Closing call to action
- Footer with logo and copyright line, centred on phones
- 404 page
- Search and link-preview information
- Publishing to GitHub Pages

## 4. Data - What are we storing?

Nothing. There is no database, login, form, cookie or analytics. All content is
written in the HTML.

### Fixed content

| Item              | Value                                                                                | Source                   |
| ----------------- | ------------------------------------------------------------------------------------ | ------------------------ |
| Company name      | Beaver Creek Properties Limited                                                      | Client PDF               |
| Incorporated      | March 25, 2008                                                                       | Client PDF               |
| Jurisdiction      | Samoa                                                                                | Client PDF               |
| IBC number        | 37032                                                                                | Client PDF               |
| Operating address | Office No. 1304, Level 13, Sheikh Rashid Tower, Dubai World Trade Centre, Dubai, UAE | Supplied for this build  |
| Phone             | +971 56 112 2188 (`tel:+971561122188`)                                               | Supplied for this build  |
| Email             | info@beavercreekltd.com                                                              | Temporary, see section 8 |
| Sectors           | Pharmaceutical, Property, Early-stage startups, Fintech                              | Supplied for this build  |

### Draft content the client must approve

- The headline and introduction
- The focus areas listed on each sector card
- "What we look for", the four process steps and the answers to common questions

### Never publish or commit

- The client's PDF, KYC documents, passports or proof of address. The repository is public.
- The director and shareholder names. The client's PDF says they are being updated.
- Invented figures, clients, returns or testimonials.

## 5. Tech - What stack are we using?

- HTML: two pages, `index.html` and `404.html`
- CSS: Tailwind CSS v4 through `@tailwindcss/cli`, configured in CSS with `@theme`.
  There is no `tailwind.config.js`.
- JavaScript: one small file, `main.js`, with no framework. It keeps the
  copyright year current, adds a line under the header on scroll and closes the menu.
- Build: a short Node script, `scripts/build.mjs`, with no bundler
- Package manager: pnpm. Commit `pnpm-lock.yaml` and do not add `package-lock.json`.
  Keep `pnpm-workspace.yaml`. Without it, `pnpm install` stops on a blocked build script.
- Publishing: the `gh-pages` package
- Fonts: Archivo and Source Serif 4, stored in the project (open licence)

Use HTML before JavaScript: `<details>` for the questions and phone menu, anchor links for
navigation, `mailto:` and `tel:` for contact. The page must work with JavaScript off.

### Folder structure

```text
beaver-creek/
  blueprint/            planning docs
  design/               finished design for reference, never published
  public/assets/img/    photos, logo, favicon
  public/assets/fonts/  font files
  src/index.html
  src/404.html
  src/css/input.css     Tailwind import, theme and custom styles
  src/js/main.js
  scripts/build.mjs     copies files into dist and sets the base path
  dist/                 generated, not committed to main
  package.json
```

## 6. Monetize - How will this make money?

The site does not sell anything. It supports the company by bringing in enquiries
by email and phone. No ads, payments or memberships.

## 7. UI/UX - How should this look and feel?

Calm, established and precise. The approved design is **Version 4**, in `design/`.
Match it. Do not redesign during the build.

### Colours

| Name   | Value     | Use                                     |
| ------ | --------- | --------------------------------------- |
| forest | `#0b2019` | Dark photo panels, text on lime         |
| pine   | `#12352b` | Process panel, header button, icons     |
| fern   | `#1d4a3c` | Logo shape behind the process panel     |
| leaf   | `#4f7316` | Second line of the logo                 |
| lime   | `#b5ee45` | Main buttons and step numbers           |
| signal | `#f04a4a` | Link underlines and question icons only |
| ink    | `#16241e` | Main text                               |
| moss   | `#52605a` | Secondary text                          |
| dew    | `#eff4ee` | Light section and card background       |

Never use lime or signal for text on a white background. The contrast is too low.

### Type

- Headings: Source Serif 4, regular weight
- Text, buttons and menu: Archivo
- Sentence case everywhere

### Layout

- All content sits in one centred column, at most `78rem` (1,248 px) wide.
  This is what stops the site looking stretched on wide screens.
- Only background colours may run edge to edge.
- Photos keep their shape with `object-cover` and are never stretched.
- Text sits beside or below photos of people, never across their faces.

### Logo

`icon.svg` on the left, with the name as HTML text in Archivo to its right.
"BEAVER CREEK" is `text-pine`. "PROPERTIES LIMITED" sits below it at the same width in
`text-leaf`. On dark backgrounds use `text-white` and `text-lime` instead.

### Screen sizes and accessibility

- Works from 320 px to 2,560 px with no sideways scrolling
- Everything works with a keyboard, with a visible focus outline
- Text contrast meets WCAG AA
- Useful alt text on photos, empty alt on decorative ones
- Respects the reduced-motion setting

### Photos

Six photos from Pexels, already colour-matched and saved as WebP. The links to the
originals are in `design/README.md`. Do not suggest that people or brands in the
photos endorse the company.

## 8. Deployment - Where and how will this ship?

- **Host:** GitHub Pages, free, from a public repository named `beaver-creek`
- **App type:** static site
- **Build command:** `pnpm run build`
- **Output directory:** `dist`
- **Publishing:** `gh-pages` pushes `dist` to the `gh-pages` branch. In the
  repository, set Settings > Pages to that branch, folder `/ (root)`.
- **Environment variables, database, workers, health check:** none

| Command                   | What it does                                  |
| ------------------------- | --------------------------------------------- |
| `pnpm start`              | Builds and opens a local server               |
| `pnpm run build`          | Builds for a custom domain, base path `/`     |
| `pnpm run build:preview`  | Builds for `USERNAME.github.io/beaver-creek/` |
| `pnpm run deploy:preview` | Builds and publishes the preview address      |
| `pnpm run deploy:live`    | Builds and publishes the live domain          |

Do not name a script `deploy`. `pnpm deploy` is a built-in pnpm command and would run instead.

### Base path

Before a domain is connected the site lives under `/beaver-creek/`, not `/`. The
404 page can appear at any depth, so relative links would break there.

- `index.html` uses relative paths such as `assets/css/style.css`.
- `404.html` writes `%BASE%` before every path, and the build replaces it.

If the repository name changes, change it in `build:preview` too.

### Domain: decision needed

`beavercreekltd.com` is **not connected to this company**. On 17 December 2026 it
redirected to a domain reseller. Until the client buys it:

- mail to `info@beavercreekltd.com` will not reach the client
- the copyright line names a domain the client does not own

The client must either buy it or choose another. Then update the email in both
pages, the copyright line, the link-preview addresses and the `deploy:live` command.

When a domain is ready:

1. Add it in Settings > Pages > Custom domain.
2. At the DNS provider, add four `A` records for `@`: `185.199.108.153`,
   `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Add a `CNAME` record for `www` that points to `USERNAME.github.io`.
4. Put the domain after `--cname` in the `deploy:live` command. Without it, each publish
   removes the `CNAME` file and disconnects the domain.
5. Turn on Enforce HTTPS. DNS and HTTPS can each take up to 24 hours.

GitHub Pages does not provide email. The mailbox needs its own provider.

### Hosting rules to check

GitHub does not allow Pages to be used as free hosting for running an online
business or a shop. This site is an information page with no sales or accounts, but
the client is a business, so confirm they accept that risk. `dist` is plain static
files, so it can move to another static host without code changes.

## 9. Usage model and constraints (optional)

- Public, internet-facing, read-only
- Expected traffic is not known. GitHub's soft limit is 100 GB a month.
- No personal data is collected
- A lawyer has not yet reviewed whether the site needs a "not investment advice"
  notice. It was removed from the footer on request.

### Not in this version

- Contact form (a static site needs an outside service to send it)
- Arabic version
- Blog, news, team or portfolio pages
- CMS, analytics, cookies or a chat widget
- Animations beyond small hover and open/close effects
- A pop-out phone menu. Four short links fit on a 320 px screen.
