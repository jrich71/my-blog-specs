# Decisions

_Sprint Zero build compared to Ghost. Level: MVP._

## Why this document exists

We built My Blog, a small publishing tool, and compared it with Ghost, a full platform for professional publishers. Ghost covers writing, audience, email and revenue. We kept one path through it: a writer logs in, writes a post and publishes it, and a reader with no account reads it. This document records what we left out or simplified, and why.

## Scope decisions

### No payments, paid subscriptions or offers

- **Reference does:** Charges members through Stripe, with tiers and discounts.
- **We chose to:** Leave out money entirely, including any pricing section on the landing page.
- **Reason:** Excluded in scoping. The core loop is free to write and free to read.

### No reader accounts or restricted posts

- **Reference does:** Offers member signup and limits posts to members, paid members or tiers.
- **We chose to:** Make every published post readable by anyone.
- **Reason:** The core loop depends on a reader who has no account.

### No newsletters

- **Reference does:** Emails posts to segments of subscribers.
- **We chose to:** Publish to the public blog only.
- **Reason:** Excluded in scoping, and the core loop ends on the public blog.

### No analytics

- **Reference does:** Shows which content gets attention and who the most engaged readers are.
- **We chose to:** Collect no reader data.
- **Reason:** Excluded in scoping. It measures the core loop but is not part of it.

### One author per blog

- **Reference does:** Lets several people write for one site, with different roles.
- **We chose to:** Give each account its own blog with one author.
- **Reason:** Excluded in scoping. The core loop has a single writer.

### No sharing tools

- **Reference does:** Offers custom cards for X and Facebook, and shareable draft links.
- **We chose to:** Give each published post its own address, with no share buttons, social cards or draft links.
- **Reason:** Excluded in scoping. The post's address is enough for a reader to reach it.

### No images, uploads or rich media

- **Reference does:** Supports galleries, video, audio, files and many other content blocks.
- **We chose to:** Support text with simple Markdown formatting.
- **Reason:** Image uploads were excluded in scoping, and text is enough to prove the MVP core loop.

### Simple preview instead of a full preview tool

- **Reference does:** Previews a post on web and email, by device and reader type.
- **We chose to:** Keep drafts private and let the writer open the live page after publishing.
- **Reason:** With one type of reader and no email, the core loop does not need a separate preview.

### No scheduling

- **Reference does:** Publishes a post at a chosen later time.
- **We chose to:** Publish immediately.
- **Reason:** An MVP needs one reliable way to publish.

### Automatic web addresses only

- **Reference does:** Creates the address from the title and lets the writer change it.
- **We chose to:** Create it from the title at first publish and then keep it fixed.
- **Reason:** The core loop needs a working address. Fixing it means later edits never break a link.

### No tags, featured posts or custom excerpts

- **Reference does:** Helps writers organise and highlight a large archive.
- **We chose to:** List posts newest first, with a summary taken from the opening text.
- **Reason:** An MVP blog has few posts, so a simple list completes the core loop.

### No post history

- **Reference does:** Stores and restores earlier versions.
- **We chose to:** Keep only the latest version.
- **Reason:** Undoing old edits is outside the MVP core loop.

### One fixed design

- **Reference does:** Offers themes, a marketplace and custom code.
- **We chose to:** Ship one clean, light design, with no dark mode.
- **Reason:** Dark mode was excluded in scoping, and design choice is not needed to publish or read.

### No search or social settings

- **Reference does:** Lets writers set custom titles and descriptions for search engines.
- **We chose to:** Leave them out.
- **Reason:** The MVP runs on one computer, so search engines will not see it.

### No integrations or public developer tools

- **Reference does:** Connects to other services and notifies them of changes.
- **We chose to:** Build only what our own screens use.
- **Reason:** No step of the core loop involves another service.

### No mobile app

- **Reference does:** Can supply content to mobile and native apps.
- **We chose to:** Build a website only.
- **Reason:** Excluded in scoping. A browser covers both writer and reader.

## Technical decisions

### Stack: React + Express + local SQLite

- **We chose:** A React (Vite) front end, an Express back end, and a local SQLite file for posts and accounts. The back end handles login itself.
- **Reason:** It is the kit's default web app setup and runs with no outside account, keys or configuration.

### Project type: web app

- **We chose:** A website with its own back end.
- **Reason:** The core loop has two people using screens: a writer and a reader.

### Private and public reading are kept separate

- **We chose:** Different endpoints for a writer's own posts and for the public blog. The public ones only ever return published posts.
- **Reason:** This follows Ghost's own split and reduces the chance of a draft leaking.

### Post formatting: Markdown

- **We chose:** Writers type Markdown, and the reader's page displays it formatted. Raw HTML in a post is not run.
- **Reason:** It gives useful formatting without a complex editor, and keeps a post from running code in a reader's browser.

### Logging out leads to the login page

- **We chose:** `/login` as the destination after logging out.
- **Reason:** The kit's front-end and QA instructions name different destinations, so we picked one for everyone to build and test against.

### Honest landing page

- **We chose:** No pricing section and no "trusted by" logos, although the kit's landing page template suggests both.
- **Reason:** Payments are excluded, and a new product should not claim customers it does not have.

### Details settled before the build

The tech-lead review found small gaps in the specs. These rulings fill them, and none changes the API contract.

- **We chose:**
  - The demo account is `maya.torres@example.com` with the password `walnut-and-wax`. Its blog is "The Mended Chair", with at least one published post and one draft.
  - "View blog" and "View live post" open in the same tab.
  - The editor shows Publish only on new posts and drafts, and Unpublish only on published posts. Delete appears only in the editor, on saved posts.
  - The `post-status` label appears only in the editor, once a post is saved.
  - Publishing a new post saves it first, moves to its edit address, then publishes. Retrying after a failure never creates a second post.
  - Unpublishing keeps any unsaved typing on screen and does not save it.
  - Wrong login details show an error in place. An invalid or expired session returns the writer to `/login`.
  - Emails are trimmed and lowercased at signup and login. Passwords are used exactly as typed, with no minimum length. Login with a missing field is treated as wrong details.
  - A title made only of spaces counts as blank.
  - The 160-character limit on post summaries includes the final `…`.
- **Reason:** The front end and back end are built at the same time by separate agents. Settling these first means both build the same core loop.

### Back-end choices made during the build

- **We chose:**
  - Updating a post without sending its body keeps the saved text instead of erasing it.
  - Unreadable requests return a clear error, and a single request is limited to 1 MB.
  - Spaces around a blog name are removed. Post titles are stored as typed.
  - Post summaries end at a whole word, so most are slightly under 160 characters.
- **Reason:** The API contract did not cover these cases. Each choice is the one least likely to lose a writer's work in the core loop.
- **Known limit:** Only the first 72 bytes of a password are checked. That is acceptable for an MVP, but should be fixed before real use.

### Writer links on public pages, added after hands-on testing

- **We chose:** Show "My posts" and "Log out" at the top of public blog pages, only to someone who is signed in.
- **Reason:** Trying the core loop by hand showed that a writer who opened their live post had no way back and no way to log out. QA's checks had passed without catching this.

### Testing: Playwright via MCP

- **We chose:** Playwright driven by the QA sub-agent through the Playwright MCP.
- **Reason:** Testing in a real browser covers the same journey a writer and reader take, including signup and login.

### Build level: MVP

- **We chose:** MVP.
- **Reason:** The goal is to show that the write, publish and read loop works with real accounts and saved data. Production polish would not prove that any better.

## What we'd add next

1. **Draft preview.** Writers could check formatting before anyone else sees the post, reusing the existing reader page.
2. **Rename the blog.** A small settings screen would fix a name chosen in a hurry.
3. **Password reset.** Essential before real users rely on it, though it needs an email service.
4. **Tags.** Useful once a blog has more posts than fit on one screen.
5. **Image uploads.** Valuable to writers, but the most work here because files need storage.
