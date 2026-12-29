# Reference brief — Ghost

**Company URL:** https://ghost.org
**Repo URL:** not provided
**Language(s):** n/a

---

## What it does

Ghost is an open-source publishing platform for people who publish professionally: bloggers, journalists, creators and company content teams. It combines a website, a writing editor, email newsletters and paid memberships in one product, so a publisher does not have to join several tools together. Publishers can host it themselves or pay for Ghost(Pro), the hosted version.

## Core user flow

1. The writer logs in to Ghost Admin, the private area where content is managed.
2. The writer opens the editor and writes a title and body.
3. The writer previews the post, on desktop or mobile, as a public visitor, a free member or a paid member.
4. The writer opens the publishing menu and publishes to the site, sends the post as a newsletter, or does both. It can also be scheduled for later.
5. The post appears at its own web address, which is generated from the title by default.
6. A reader opens that address. If the post's access is set to Public, anyone can read it without an account.

## How it works (high level)

- Ghost has three separate parts: a core JSON API, an admin app for writers, and a front end that readers see.
- The API is split in two. The Content API is public and read-only; the Admin API can read and write, and requires a login or key.
- The default front end is a set of themes served by a Node.js web server, but any other front end can be used.
- Content is stored in a database: SQLite by default in development, with MySQL recommended for production.

## Feature inventory

| Feature | What it does |
|---------|--------------|
| Staff login | Gives writers private access to the admin area |
| Post editor | A writing screen for a post's title and body |
| Rich media cards | Adds galleries, GIFs, video, audio, products, accordions, files and bookmarks to a post |
| Drafts and previews | Shows a post on web, email, desktop and mobile before it goes out, with a shareable draft link |
| Publishing | Puts a post on the public site |
| Scheduling | Publishes a post at a chosen later time |
| Post deletion | Permanently removes a post |
| Post web address | Generates the address from the title and lets the writer change it |
| Public blog | The website where readers find and read posts |
| Post access levels | Limits a post to the public, members, paid members or specific tiers |
| Tags | Groups posts by topic |
| Custom excerpt | A hand-written summary shown on the post and index pages |
| Featured posts | Marks posts for special display |
| Post history | Stores earlier versions and restores them |
| Multiple authors and roles | Lets several people write, with different permissions |
| Search and social settings | Custom titles, descriptions and cards for search engines, X and Facebook |
| Code injection | Adds custom scripts or styles to a post |
| Themes and site design | Changes the site's look, with a marketplace of themes |
| Newsletters | Emails posts to subscribers, with audience segments |
| Memberships and signup forms | Turns visitors into logged-in members |
| Paid subscriptions | Charges members monthly or yearly through Stripe |
| Offers and promotions | Discounts for new subscribers |
| Analytics | Shows which content gets attention and who the most engaged readers are |
| Integrations | Connects to services such as Zapier, Slack and Google Analytics |
| Developer API and webhooks | Lets other software read, write and react to content |
| Image and file storage | Stores uploads locally or through an adapter |

## Data model (if repo provided)

Not applicable. No repo was provided.

## Key files and folders (if repo provided)

Not applicable. No repo was provided.

## Who it's for

The person setting it up is a writer, publisher or content team that wants to own its site and audience. The end user is a reader who visits the site, and may subscribe or pay for more.

## Things worth flagging

- **Writing and reading are separate systems.** Private writing and public reading use different APIs. A simplified version should keep that split, because it is what stops drafts leaking to readers.
- **Much of Ghost is about the business around the writing.** Memberships, payments, newsletters and analytics can all be removed without breaking the write, publish and read flow.
- **The post's web address comes from its title.** This is a small detail that makes a published post feel real and shareable.
- **No AI features were found.** None of the Ghost pages read for this brief mention AI or LLM integration.
- **Limits of this research.** It is based on the Ghost homepage, the [architecture docs](https://docs.ghost.org/architecture), and the help pages on [post settings](https://ghost.org/help/publishing-options/) and [publishing](https://ghost.org/help/publishing-content/). Those pages did not explain how unpublishing works, so our unpublish behaviour is our own design.
