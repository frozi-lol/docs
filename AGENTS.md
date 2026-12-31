# Agent guide

How to write and change the frozi.lol docs. Read this before you edit a page. [CONTRIBUTING.md](https://github.com/frozi-lol/docs/blob/main/CONTRIBUTING.md) has the same rules for people.

## This repo is public

Anyone can read this repo, its history and its pull requests, and the docs site is public too. Write only what a frozi.lol user is meant to see.

- Document what users can see and do, not how frozi.lol is built. No internal code paths, table or column names, service names, infrastructure, admin tools or unreleased features.
- Never commit or paste secrets, API keys, tokens, `.env` values, internal URLs, private IP addresses or database data. Not in pages, images, code examples, commit messages or PR descriptions.
- Screenshots show example data only. Check every image for real emails, usernames, domains, keys and IDs before you add it.
- If you used private code or a local copy of the app to check how something works, write down only the behaviour users see. Don't mention the source.
- When you're not sure whether something is internal, leave it out and ask.

## Repo layout

| Path | What it holds |
|------|---------------|
| `*.mdx` in the repo root | Guide pages that stand on their own, like `premium.mdx` and `badges.mdx` |
| `customize/`, `profile/`, `account/`, `shop/` | Guide pages for each part of the dashboard |
| `image-host/` | One page per Image Host feature |
| `api-reference/` | API overview pages, `endpoint/` pages and `openapi.json` |
| `images/` | Header background, header icons, logo and screenshots |
| `docs.json` | Navigation, theme and site settings |
| `style.css` | Brand styles, like the header image |

Add every new page to `navigation` in `docs.json`, or it won't show in the sidebar.

## Page structure

- **One topic per page.** If a page covers two features, split it.
- **Frontmatter:** `title`, a one-sentence `description`, a Lucide `icon` and `keywords`. Sidebar names must fit on one line, so add a short `sidebarTitle` when the title is longer than about 25 characters.
- **Header image** right after the frontmatter, on guide and API overview pages. See [Header images](#header-images).
- **Lead:** one or two sentences that say what the feature does. No "Overview" or "Introduction" heading.
- **Sections** with `##` headings, in the order the reader needs them: set it up, use it, change it, limits.
- **FAQ** at the end, in an `<AccordionGroup>`, with one `<Accordion>` per question and the question as its `title`.

## Wording and copy

- Talk to the reader. Use "you" and short, plain sentences.
- Write steps as instructions: "Open **Settings** and click **Create API Key**."
- Sentence-case headings, like "Pick your link domain".
- **Bold** is for UI labels and key limits only. Use `code` for values, fields, file names, URLs and commands.
- Keep descriptions short. "Upload screenshots with ShareX, iShare or Flameshot." beats a longer version of the same thing.
- No em dashes. Use a period, a comma or a colon. Write "like" or "for example", not "e.g.".
- Use example values: `example.com`, `@example`, `aB3dE6fG`, `<API_KEY>`. Never real user data or real keys.
- Say a thing once. Link to the page that explains it instead of repeating it.

## Components

- **`<Steps>`** for anything done in order.
- **Tables** for options, limits, plans and status codes.
- **Bullet lists** for everything else.
- **Callouts** are rare. `<Warning>` for things that can't be undone or that leak secrets. `<Note>` or `<Tip>` only when a sentence would get lost in the text.
- Code blocks have a language, like `bash` or `json`.

## Header images

Every guide and API overview page starts with a header image: an icon on the frozi.lol light beams, with faded edges. It follows the theme: a white icon on black in dark mode, a black icon on white in light mode. Endpoint pages don't have one.

```mdx
<div className="header-image">
  <img src="/images/icons/globe.svg" alt="" className="header-icon" noZoom />
</div>
```

- The background, the size and the faded edges come from `style.css`. Don't add inline styles.
- `header-background.webp` holds only the beams, on a transparent background. Keep it transparent so it works in both themes.
- Icon files stay white. `style.css` turns them black in light mode.
- The icon matches the page's `icon` in the frontmatter.
- Icons in `images/icons/` are Lucide SVGs from `lucide-static`, with `stroke="#ffffff"` and `stroke-width="1.6"`. To add one, download it, set those two values and remove the `class` attribute.
- The introduction page uses the white wordmark instead: `/images/header-logo.png` with `className="header-logo"`.

## Screenshots in a page

Pages about something visual, like layouts, effects or widgets, show what it looks like. Prefer a finished result or a side-by-side comparison over a settings form, since forms change more often. On other pages, add a screenshot only when the text can't show it well. Don't add one for something the text already explains.

- **One UI card per image.** Crop to the one card or setting the section is about, not the whole dashboard. To compare looks, put the same profile in a grid, with a short label on each one.
- **Same look as the header:** the card centred on `images/header-background.webp`, 2400 px wide, with edges faded to transparent (12% on the sides, 20% on the top and bottom). Keep everything around the card transparent, with no black fill, so it works in light and dark mode. Save it as WebP in `images/screenshots/`.
- **Readable at page width.** Capture at 3x. Narrow wide tables before you capture them, and leave out large media, like an image inside an embed preview, so the text stays big enough to read.
- **Example data only.** Use example domains, usernames and file names.
- Place it right after the sentence it shows, with alt text that says what is in it:

```mdx
![Link domain setting with i.frozi.lol picked](/images/screenshots/link-domain.webp)
```

## API reference

- Keep endpoint pages in sync with `api-reference/openapi.json`. The `openapi` frontmatter must match a path there.
- Each endpoint page starts with what it returns and the permission it needs, like "Requires the `image_host.read` permission."
- Show one `curl` example, then only the notes the spec doesn't cover.

## Before you open a pull request

1. Preview with `mint dev` and look at every page you changed.
2. Run `mint broken-links`.
3. Keep one topic per pull request, on a branch like `docs/fix-api-keys-page`.
4. Write commit messages and the PR description in plain words. Don't name outside sites or other products as the source of an idea.
