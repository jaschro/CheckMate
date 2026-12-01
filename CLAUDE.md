# CheckMate — notes for Claude Code

Jason's personal todo app. Maintained in Claude Code; there is no local working
copy to keep in sync (`push.bat` is from the earlier Cowork setup and is retired).

## How it's deployed

- **`index.html`** is the whole app. The Cloudflare Worker serves it straight from
  `https://raw.githubusercontent.com/jaschro/CheckMate/main/index.html`, so pushing
  to `main` *is* the deploy. GitHub's raw cache can lag a minute or two.
- **`worker.js`** runs on Cloudflare (Workers & Pages → `checkmate`). It is NOT
  deployed from this repo: a change here needs Jason to paste it into the Cloudflare
  dashboard and click Deploy. Say so whenever you change it.
- The todo data lives in Cloudflare KV, never in this repo. The repo is public:
  never commit tokens, keys or list contents.

## Workflow

Jason has handed CheckMate over to Claude Code: make app changes on a branch and
test them. Pushing to `main` puts them live, so ask Jason before each push to `main`.

Test without the backend by opening `index.html` from disk in Playwright: it falls
back to the sample data in `SEED`, so it never touches the live list.

## Shape of the code

- The document is an ordered list of blocks (`state.items`), each `head`, `note`
  or `task`, with a `depth`. Markdown (`## Heading`, `- [ ] task`) is the stored form.
- Headings named Work and Personal are realms; any other heading (e.g. Today) has
  none. `sectionRealm` / `adoptSection` handle filing a task by where it sits.
- Editing: `commitText` reads a line back in; `onKey` handles keys; `moveItem` /
  `indentItem` restructure. Typing `## Name` on a line makes a heading.
- `spec/CheckMate Spec.md` holds the design decisions and their reasons.
