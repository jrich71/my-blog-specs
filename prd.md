# My Blog — PRD

_Built with Sprint Zero. Reference: Ghost. Level: MVP._

## 1. Problem statement

People who just want to write in public have to get past a lot of software first. Publishing platforms like Ghost are powerful, but memberships, newsletters, payments and analytics all sit between a new writer and their first post. My Blog removes everything except the part that matters: write something, publish it, and give people a page where they can read it.

## 2. Goals

- Enable a new writer to go from signup to a published post in under three minutes.
- Enable a reader to open and read a published post without creating an account.
- Enable a writer to keep unfinished work private, with zero drafts visible on the public blog.
- Enable a writer to correct a published post in under one minute.

## 3. Non-goals

Excluded in scoping:

- Payments
- Sharing tools, such as social share buttons
- Mobile app
- Dark mode
- Comments
- Newsletters
- Analytics
- Multiple authors on one blog
- Image uploads

Also out of scope at this level: scheduling, tags, post history, reader memberships, custom themes, custom web addresses, search settings, integrations, password reset, and changing the blog's name after signup.

## 4. Users & use cases

Maya Torres writes about restoring old furniture. She signs up on a Sunday evening, names her blog, and writes about fixing a wobbly chair. She presses Publish, opens the public page, and sees the post as her readers will.

Maya starts a second post but is not happy with it. She saves it and logs out. Two days later she logs in, finds the draft in her list, finishes it and publishes it. Nobody saw the unfinished version.

Sam Whitfield is given the address of Maya's blog. Sam opens it, sees her published posts with the newest first, and reads one from start to finish. Sam is never asked to sign up.

## 5. User stories

### Must-have

1. As a new user, I want to sign up with email and password so that I can access the product.
2. As a returning user, I want to log in so that I can see my own data.
3. As a signed-in user, I want my session to persist across reloads so that I don't have to log in every time.
4. As a signed-in user, I want to log out so that my session ends.
5. As a writer, I want to write a post and save it as a draft so that I can work on it privately.
6. As a writer, I want to see all my posts and their status so that I know what is live.
7. As a writer, I want to publish a post so that people can read it.
8. As a reader with no account, I want to see a blog's published posts so that I can choose one to read.
9. As a reader with no account, I want to open and read a published post so that I get the writer's full piece.

### Should-have

10. As a writer, I want to edit a post, including a published one, so that I can fix mistakes.
11. As a writer, I want to unpublish a post so that readers can no longer see it.
12. As a writer, I want to delete a post so that my list stays tidy.

### Nice-to-have

- As a writer, I want to schedule a post so that it goes live when I choose.
- As a writer, I want to tag posts so that readers can browse by topic.
- As a writer, I want to restore an earlier version so that I can undo a bad edit.
- As a writer, I want to choose a post's web address so that it is short and memorable.

## 6. Acceptance criteria

**1. Sign up.** Given a new visitor on the signup page, when they submit an unused email and a password, then an account and an empty blog are created and they land on their post list. They may also enter a blog name; if they leave it blank, the blog is called "My blog".

**2. Log in.** Given an existing account, when the writer submits the correct email and password, then they land on their post list and see only their own posts. Given wrong details, then an error message appears and they stay on the login page.

**3. Session persists.** Given a signed-in writer, when they reload the page, then they are still signed in on the same screen.

**4. Log out.** Given a signed-in writer, when they press "Log out", then they land on the login page, and opening the post list sends them back to login.

**5. Save a draft.** Given a signed-in writer on the new post screen, when they enter a title and body and press "Save", then the post is stored as a draft. It is still there after a reload, and it does not appear on the public blog.

**6. See my posts.** Given a writer with posts, when they open the post list, then each post shows its title and a "Draft" or "Published" label, with the most recently changed first.

**7. Publish.** Given a saved or newly written post, when the writer presses "Publish", then any unsaved changes are saved, the label becomes "Published", and a "View live post" link appears.

**8. Browse a blog.** Given a visitor who is not signed in, when they open a blog's public address, then they see the blog's name and its published posts, newest first, and no drafts.

**9. Read a post.** Given a visitor who is not signed in, when they open a published post, then they see its title, publish date and full formatted body. Given the post is a draft or does not exist, then they see a "Post not found" page.

## 7. Risks & assumptions

**Risks**

- The build runs on one computer. "Public" means readable without an account, not available on the internet, because nothing is deployed.
- Data lives in a single SQLite file. Deleting that file deletes every account and post.
- There is no password reset, so a writer who forgets their password loses access.

**Assumptions**

- [ASSUMPTION] Each account has exactly one blog and is its only author.
- [ASSUMPTION] Simple Markdown formatting (headings, bold, lists, links) is enough for writers at this level.
- [ASSUMPTION] Saving a published post updates the live version immediately.
- [ASSUMPTION] The product is called "My Blog", from the project name `my-blog`.

## 8. Open questions

- Should a writer be able to rename their blog after signup? It is not needed for the core loop, so this build does not include it.
- Should an edited post show readers an "updated" date? This build shows only the publish date.

## 9. Success metrics

- **Leading:** the share of new writers who publish a first post in their first session.
- **Lagging:** the share of writers who publish a second post within 30 days.
