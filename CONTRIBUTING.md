# Contributing to frozi.lol docs

Thanks for helping improve the docs.

## How to contribute

1. **Fork the repo**, or clone it if you have write access.
2. **Create a branch** for your change, like `docs/fix-api-keys-page`.
3. **Edit the docs.** Guides live in the repo root, `customize/`, `profile/`, `account/`, `shop/` and `image-host/`, the API reference in `api-reference/`.
4. **Preview locally** with `mint dev` and check your changes at `http://localhost:3000`.
5. **Open a pull request** with a short description of what you changed.

Keep pull requests small. One topic per pull request, like "fix API keys steps" or "add a leaderboard example", is easiest to review.

## Preview the docs on your computer

You need Node.js 19 or newer.

1. Install the Mintlify CLI with `npm i -g mint`.
2. From the repo root, where `docs.json` is, run `mint dev`.
3. Open `http://localhost:3000`. Pages refresh when you save a file.

| Command | What it does |
|---------|--------------|
| `mint dev --port 3333` | Runs the preview on another port |
| `mint broken-links` | Checks the docs for broken links |
| `mint update` | Updates the CLI |

If the port is in use, Mintlify picks the next free one: check the terminal for the address. If the preview shows strange errors, delete the `~/.mintlify` folder and run `mint dev` again. If errors mention Node or sharp, use Node.js 19 or newer and reinstall the CLI with `npm remove -g mint` and `npm i -g mint`.

## Writing style

Keep every page consistent with the rest of the docs:

- **One topic per page.** Start with one or two sentences that say what the feature does. No "Overview" heading.
- **Talk to the reader.** Use "you" and short, plain sentences. Write steps as instructions: "Open **Settings** and click **Create API Key**."
- **Sentence-case headings,** like "Pick your link domain".
- **Bold** is for UI labels and key limits only. Use `code` for values, fields, file names, URLs and commands.
- **Steps** for anything done in order, **tables** for options and limits, bullet lists for everything else.
- **Callouts** are rare. Use `<Warning>` for things that can't be undone or leak secrets, and `<Note>` or `<Tip>` only when a sentence would get lost in the text.
- **No em dashes.** Use a period, a comma or a colon instead. Write "like" or "for example" instead of "e.g.".
- **FAQ** goes at the end of a page, in an `<AccordionGroup>`, with one `<Accordion>` per question and the question as its `title`.

## API reference

Keep endpoint MDX in sync with the OpenAPI spec. The `openapi` frontmatter must match a path in `api-reference/openapi.json`. Each endpoint page starts with what it returns and the permission it needs, like "Requires the `image_host.read` permission."

Run `mint broken-links` before you open a pull request.

If you're not sure where something belongs or how to phrase it, open an issue and we'll figure it out together.

## Contributor badge

If your contribution is accepted and we consider it a useful change, you can contact us for a **free contributor badge** on your frozi.lol profile. The badge isn't given for every edit. It's for bigger contributions, like new guides or improvements to large sections of the docs. Reach out on [Discord](https://discord.gg/ttURmxuR4T) or open an issue and we'll get you set up.
