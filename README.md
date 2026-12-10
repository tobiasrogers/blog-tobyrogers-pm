# blog.tobyrogers.pm

Astro static site. Posts are written in Obsidian, synced here, published to your
Atmosphere account with Sequoia, and deployed to Cloudflare Pages.

The vault copy of a post (or page - see below) is the original. `src/content/posts/`,
`src/content/pages/` and `public/images/` are generated output: never edit them by hand.

## One-off set-up

1. `npm install`
2. Create a `.env` file (gitignored, never committed) with
   `BLOG_VAULT_DIR="/path/to/vault/Blog"` (and `PAGES_VAULT_DIR="/path/to/vault/Pages"`). `npm run sync` and `npm run release`
   pick this up automatically, so you never have to pass the path by hand.
3. `npx sequoia login` (OAuth with your Bluesky account).
4. `npx sequoia init`. Use these answers: site URL `https://blog.tobyrogers.pm`,
   content directory `src/content/posts`, public directory `public`,
   build output `dist`, path prefix `/posts`, date field `date`. Choose to create a new
   publication record. This writes `publicationUri` into `sequoia.json` and
   creates `public/.well-known/site.standard.publication`.
5. Commit everything, including `sequoia.json` and `.sequoia-state.json`
   (once it exists). `inject` needs the state file at build time.
6. Create a Cloudflare Pages project from the repository:
   build command `npm run build:cloudflare`, output directory `dist`,
   environment variable `NODE_VERSION=22`.
7. Add `blog.tobyrogers.pm` as the custom domain (see the cut-over notes below).

## Writing a post

1. In your vault's blog folder, add a note with front matter:

   ```yaml
   ---
   title: My post
   description: One sentence for previews and the feed.
   date: 2026-10-20
   tags: [product]
   draft: false      # true keeps it out of the site and the network
   image: header.jpg # optional - see Images below
   ---
   ```

2. Run `npm run release`. With `BLOG_VAULT_DIR` set in `.env` (see set-up above) this
   needs no arguments: it syncs the folder (read-only on the vault side), then
   `sequoia publish` writes the records to your account.
3. `git add -A && git commit && git push`. Cloudflare builds the site and `sequoia inject`
   adds the verification link tags.

Always release before push — publishing writes the `atUri` that `inject` needs, so
pushing first means the live page ships without its network link tag.

Run `npm run sync -- --dry-run` first to see what would change (or pass a different vault
folder as an argument to override `.env` for a one-off run).

### Images

Drag or paste an image into the note - Obsidian saves it and inserts
`![[Pasted image ….png]]`. Put it in an `Attachments` folder inside the blog
folder (e.g. `Blog/Attachments`) (or set `BLOG_ATTACHMENT_DIRS`, path-separator separated, to wherever
Obsidian actually saves attachments - check Settings -> Files and links). The
sync script finds it, copies it into `public/images/`, and rewrites the embed.

A post's `image:` front matter field works the same way but renders as a
header image at the top of the post, and becomes the `og:image`/`twitter:image`
used for link previews on Bluesky, Slack, etc. Point it at a bare filename
(resolved the same way as an embed); a URL or a path starting with `/` is left
as-is.

Every image - header or embedded - is shrunk to a max width of 1600px and
recompressed on sync, so a full-resolution phone photo never ships untouched.
SVGs and GIFs are copied as-is (resizing a vector or an animation does more
harm than good).

## Editing Start here / Now / Links

These three pages sync from the vault too, the same way posts do, just without
dates or drafts - they're always-on nav pages, not timestamped entries.

1. Set `PAGES_VAULT_DIR` in `.env` to your vault's pages folder (alongside
   `BLOG_VAULT_DIR`). Each note needs a `title` in front matter and maps to a
   page by its filename: `Now.md` -> `/now`, `Start here.md` -> `/start-here`,
   `Links.md` -> `/links`.
2. Edit the note in Obsidian, then `npm run sync` (or `npm run release` - it's
   harmless to run on page-only changes, `sequoia publish` just finds nothing
   new to publish).
3. `git add -A && git commit && git push` to ship it.

Unlike posts, a page removed from the vault is never auto-deleted from
`src/content/pages/` - losing a note shouldn't blank out a live nav page.

## What the sync script converts

Wikilinks (links only if the target is a post, otherwise plain text), image embeds,
callouts (to a bold title in a blockquote), `==highlights==`, `%%comments%%`.
Anything else Obsidian-specific (Dataview, embeds of other notes, canvas) is not handled.
Notes without `title` and `date`, and notes with `draft: true`, are skipped.

## Cut-over notes

- Old write.as URLs stop working when the domain moves. This build starts fresh, so
  nothing redirects. Either keep write.as live on its own `*.write.as` address,
  or add a Cloudflare redirect rule later.
- Remove the custom domain from write.as before attaching it in Cloudflare.
- `bluesky.enabled` in `sequoia.json` is `true`: `publish` also posts each new article
  to Bluesky (title, description, link card), once per post. Posts dated more than
  `maxAgeDays` (7) ago are never announced. The post text is the title plus the
  description, so write the description with Bluesky in mind.
- Replies and quote-posts on that Bluesky announcement show as comments under the
  post (`public/components/sequoia-comments.js`, installed by `sequoia add sequoia-comments`).
  Posts published before announcements were switched on show "Comments are not enabled
  for this post". Moderate from Bluesky itself (hide reply, block).
- Bluesky gets the announcement when you `release`, before `git push` deploys the page,
  so push straight after releasing or the link will briefly 404.
- Everything published is public on the network. Keep drafts in the vault with
  `draft: true`.
- If a post is edited, `sequoia publish` updates the existing record (it tracks hashes in
  `.sequoia-state.json`). Never delete that file; `sequoia sync` restores it from your account.
