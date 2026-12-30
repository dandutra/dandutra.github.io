# Portfolio spec

Daniel Dutra's portfolio at `dandutra.github.io`. It shows the work done so far to recruiters, with these interests in order of preference: AI-assisted development, backend engineering, full-stack engineering, site reliability engineering and operations.

## Principle: respect the recruiter's time

Every rule below is checkable in review.

1. The first screen on a laptop answers four questions: who, which role, where, and how to reach Daniel or get the resume.
2. Every claim on a card has a link or a number behind it ("~480 tests", "11 ADRs"). No adjectives about Daniel ("passionate", "detail-oriented").
3. One idea per sentence. Card summaries are three sentences at most.
4. Dates sit in the same place and use one format: `May 2025 – Dec 2025`.
5. Page weight stays under budget: `index.html` + CSS + JS under 30 KB, plus an optional Charter webfont under 15 KB and two screenshots under 40 KB each.
6. Nothing needs a click, hover or JS to be read. No `<details>`, tabs or modals. The one exception is the phone section menu: it holds links to sections of this page plus the Resume link the header already shows, and it opens without JS.

## Constraints

- Plain HTML, CSS and JS on GitHub Pages, served from `main` once launched. Until launch, Pages serves the empty `offline` branch, because GitHub can't turn Pages off for a user-site repo. No build step and no framework. `package.json` holds dev tooling only.
- No on-scroll animations, videos or heavy images. The one exception is the back-to-top link's CSS fade-in.
- English only. `<html lang="en">`, all text as real HTML text, so browser translation works for Portuguese-speaking family. Only the name and product names ("Jellyfin", "Casa Escala") get `translate="no"`.
- Accessibility: WCAG AA contrast in both themes, visible focus styles, a skip link, the theme toggle exposes its state with `aria-pressed`.

## Look

- Single column capped at `66ch`.
- Headings, navigation and metadata use Helvetica Neue, Helvetica or Arial. The printed résumé keeps this sans-serif stack. Tech tags and code use system monospace.
- Screen prose uses installed Charter or Bitstream Charter, then the regular WOFF2 from [Butterick’s Charter distribution](https://practicaltypography.com/charter.html). The font and its [Bitstream license](../assets/fonts/LICENSE.txt) live in `assets/fonts`. Georgia and the generic serif family cover loading and download failures.
- Section headings are 32px with a 32×3px green bar above them. Entry headings are 24px. Reading text is 20px with 1.55 line height. The headline is 21px, with the location on its own line up to 30rem. Status and contact links are 18px.
- Light theme uses white, text `#202124`, muted text `#545b62`, links `#087443` and tag fill `#f1f3f4`. Dark theme uses `#101214`, text `#e8eaed`, muted text `#adb5bd`, links `#55d68c` and tag fill `#23272b`.
- Whitespace separates sections. Blocks have a 40px gap and sections have 16px top padding. Cards use 18px gaps. Project gaps are 50px on phones and 40px on desktop. Each subsequent project has an extra 30px on phones and 24px on desktop.
- Links in prose, subtitles and status lines stay underlined. No icons except the theme toggle, the phone menu button and the back-to-top link. Links are text ("GitHub", "LinkedIn").
- Back to top: an `<a href="#top">` fixed in a bottom corner, with the arrow from `assets/back-to-top-arrow.svg` inlined with `fill="currentColor"` so it follows the theme, and an `aria-label`. It fades in after the reader scrolls, through `animation-timeline: scroll()` and no JS. Browsers without scroll-driven animations show it all the time.
- Desktop: a section nav (Projects, Experience, How I Work, About, Contact, Resume) sits in the right margin and stays in view with `position: sticky`. It is 18px with line height 2.5.
- Phone: a sticky top bar holds "Daniel's portfolio" (the `h1` below already gives the name), the theme toggle and a menu button. The menu is a `popover` element opened by `popovertarget`, so it needs no JS. The browser handles Esc, outside clicks and focus. Its `::backdrop` blurs the page behind the links.
- Light and dark themes through CSS custom properties. The default follows `prefers-color-scheme`. A two-state toggle overrides it and saves the choice to `localStorage`.
- A small inline script in `<head>` applies the saved theme before first paint. Without JS the page follows the OS theme and the toggle is hidden.
- `<meta name="color-scheme" content="light dark">` and a `theme-color` meta per scheme.
- One shared `style.css` for both pages, so the second page loads from cache.
- New pages start as a Claude Design mock, built in HTML only after Daniel approves the look (per the `static-site` profile in agent-workflow).

## Pages

### `index.html`

1. **Header**: "Daniel Dutra", "Software developer", Toronto, Canada. Status line: I build and evaluate tools for AI-assisted development. Open to backend, full-stack and reliability engineering roles. The school name stays out of the header; About and the resume name it. Links: Resume, GitHub, LinkedIn, Email.
2. **Projects**
   - **Job Hunting Copilot**, in development. Cover multi-source ingestion, Jev AI and blind evaluation. Link to source and architecture decisions.
   - **Casa Escala**, subtitle "Shift-rotation matcher for offshore crews". Repo `schedule-matcher`. Two screenshots side by side: the shift calendar (`assets/casa-escala.webp`) and the best days for a group to meet (`assets/casa-escala-groups.webp`). Each is WebP, shown at 600×630 from the top, under 40 KB, with `loading="lazy"` and explicit width and height. Note: UI in Brazilian Portuguese, built for Brazilian offshore crews. Links: Live site (`casaescala.me`); Source once the repo is public.
   - **Jellyfin Home Server**. Repo `jellyfin-home-server`. Framed as a self-hosted media server; the download stack is described neutrally ("automated media management behind a VPN kill switch").
   - Each card: summary of up to 3 sentences, a row of tech tags, links.
   - Closes with a "More projects on GitHub" link. No list of smaller repos.
3. **Experience**: HOOPP, Systems Developer (Co-op), May 2025 – Dec 2025, as one entry. Then one line: five years as a ship pilot (offshore and cargo), Rio de Janeiro.
4. **How I Work**: Claude Code and Codex, the private harness-evals experiment, Pi and Google's Open Knowledge Format. Link to agent-workflow and the public copilot knowledge base. Keep evaluation tasks and fixtures private.
5. **About**: ship piloting, PowerShell paperwork automation, studying after shifts, moving to Canada, graduating with Honours and life outside work.
6. **Contact**: one line and the links Email, LinkedIn and GitHub. Doubles as the footer.

### `resume.html`

1. Header: name, headline, Toronto, and the links Email, LinkedIn and GitHub as text, in the same format as the Contact section on `index.html`. The print stylesheet prints each link's address after its label, so the PDF and ATS parsers get the addresses as text.
2. Experience: HOOPP, then one merged Ship Pilot entry for Oceanpact and Starnav (Feb 2019 – Mar 2024). The merged entry has three bullets covering PowerShell automation, dynamic positioning and operational responsibilities.
3. Projects: Job Hunting Copilot, Casa Escala, Jellyfin Home Server.
4. Skills, grouped: Languages; Back-end and data; Front-end; Cloud and ops; Tools. This list is what ATS keyword matching reads.
5. Education: Diploma, Computer Programming, Seneca Polytechnic, Dec 2026, Honours, 3.9 GPA, President's Honour List (Summer 2024, Fall 2024). B.S. Nautical Sciences, EFOMM, Rio de Janeiro, 2014 – 2019.
6. Leadership & Volunteering: Seneca Peer Mentoring, May 2026 – Aug 2026. Guided 6 new students to college resources such as career fairs, and helped them with program choices and time management, about 3 hours a week.

The screen version uses the formatting of `index.html`: the same type scale, colours, themes and toggle, and entries styled like the HOOPP entry there (heading, muted dates line, bullet list).

No summary or objective paragraph. A print stylesheet makes "Save as PDF" produce a clean text-based PDF. The committed `resume.pdf` comes from that print and is linked next to the HTML version.

This is the general resume. Tailored versions for applications live outside this repo.

### Other files

- `404.html`: one line and a link home.
- Favicon: inline SVG of "DD".
- Open Graph and Twitter tags on both pages, with a 1200×630 preview image under 50 KB (name and headline).
- GoatCounter script, `async`. No cookies, so no consent banner. Daniel excludes his own browsers via `#toggle-goatcounter`.

## Content rules

- The copy is drafted in `docs/content-draft.md` and reviewed there before it goes into HTML. The unslop rules apply.
- Published: name, Toronto, `danieldutra06@gmail.com` (plain `mailto:`), GitHub `dandutra`, LinkedIn `https://www.linkedin.com/in/daniel-dutra-489718a2/`. Never a phone number.
- Show the final 3.9 GPA and Honours in About and Education.
- HOOPP work is described at the level of services, APIs and outcomes. Never internal system names, data or hostnames.
- Casa Escala copy never includes the OAuth client ID, the backup bucket name or SSH host aliases.
- The old Node/Express/MySQL version of schedule-matcher is not mentioned.
- The job-hunting copilot needs a public repository with a README before the card goes live.
- `index.html` and `resume.html` are maintained by hand. When one changes, check the other and regenerate `resume.pdf`.

## Checks

`npm run check` runs html-validate, `prettier --check`, `scripts/check-size.mjs` (the weight budget above, on file sizes), Lighthouse CI, and lychee for links. Lighthouse CI fails below an accessibility score of 100. CI runs the same command on every push and PR.

## Workflow

Each plan step is a branch and a PR. `/review` runs the Standards axis only. Daniel merges. UI fixes requested after a PR opens are counted for the "UI preview routes" trial in agent-workflow's `experiments.md`.

## Decisions

| Decision                                                 | Rejected                                                | Why                                                                                                                                                             |
| -------------------------------------------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One page plus a separate HTML resume page                | Single page; per-project pages                          | Recruiters skim one page. The resume page prints to PDF and links straight from an application.                                                                 |
| Hand-maintained HTML for both pages                      | Build script from one data file; JS rendering from JSON | The overlap is a few lines that change rarely. JS rendering breaks printing, translation and crawlers.                                                          |
| "How I Work" as a section                                | Project card for agent-workflow                         | The repo has no tests or CI. It reads as process, and a card would show it twice.                                                                               |
| Copy before design                                       | Mock with placeholder text                              | Text length drives card height and layout.                                                                                                                      |
| GoatCounter                                              | No analytics                                            | Shows whether application links get opened. About 3.5 KB, no cookies.                                                                                           |
| Live link before public source for Casa Escala           | Wait for the scrub                                      | The scrub is separate work in another repo and should not block launch.                                                                                         |
| Phone menu as a `popover` with a blurred backdrop        | Horizontal nav row; no menu                             | A row of six links wraps badly at 390px. `popover` opens without JS, and its links lead to sections of this page or to the resume, which the header also links. |
| Two Casa Escala screenshots                              | One screenshot                                          | The copy describes shifts and groups. The calendar shows shifts, and the second shot shows the group ranking. The two together weigh 44 KB.                     |
| Text contact links in the resume header                  | Gmail, GitHub and LinkedIn icons                        | ATS parsers and the printed PDF read text. Icons also needed an attribution link for the Icons8 licence.                                                        |
| Back-to-top link revealed by CSS scroll-driven animation | Reveal with JS; a link that is always visible           | It needs no JS, and where the browser lacks support the link stays visible and still works.                                                                     |
| Status line without the school name                      | "Graduating from Seneca Polytechnic"                    | The header shows the work first. About and the resume name the school.                                                                                          |

## Plan

Tracked as GitHub Issues on `dandutra/dandutra.github.io`. The repo exists. Pages serves the empty `offline` branch until launch.

1. **Prerequisites (Daniel).** Create a GoatCounter account and site code. Take a signed-in Casa Escala screenshot.
2. **Tooling.** `package.json` with `npm run check`, a page-weight script, html-validate and prettier configs, lychee config, CI workflow.
3. **Copy draft.** Write all copy in `docs/content-draft.md`: header and status line, both project cards, HOOPP entry, How I Work, About, Contact, full resume. Daniel reviews.
4. **Design mock.** Claude Design mock of both pages in light and dark, using the approved copy. Daniel approves. Blocked by 3.
5. **Main page.** `index.html`, `style.css`, theme script and toggle, favicon, meta and Open Graph tags. Blocked by 2 and 4.
6. **Resume page.** `resume.html`, print styles, `resume.pdf`. Blocked by 5 (shared CSS).
7. **Assets and 404.** Preview image, compressed screenshot, `404.html`. Blocked by 1 and 5.
8. **Launch.** Pages switched from `offline` back to `main`, then the `offline` branch deleted. GoatCounter tag, Lighthouse pass within budget, browser-translation check to Portuguese, contrast check in both themes. Blocked by 6 and 7.
9. **Casa Escala source link.** Add once schedule-matcher is scrubbed and public. Blocked by the scrub in the schedule-matcher repo: rotate the OAuth client ID in `deploy/casaescala.env.example`, replace it with a placeholder, check git history.
10. **Copilot card.** Publish once the public repository has a README.
