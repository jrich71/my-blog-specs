# User stories

_Level: MVP. Expanded from `docs/prd.md`._

Screens used below:

| Address | Screen | Who can open it |
|---|---|---|
| `/` | Landing page | Anyone |
| `/signup`, `/login` | Account forms | Anyone |
| `/app/posts` | The writer's post list, and the screen shown after login | Signed-in writer |
| `/app/posts/new` | New post | Signed-in writer |
| `/app/posts/:id` | Edit a post | Signed-in writer |
| `/blog/:blog_slug` | A public blog | Anyone |
| `/blog/:blog_slug/:post_slug` | A public post | Anyone |

Names in `code` after a button or field are its `data-testid`.

## Must-have

### Story 1 — Sign up with email and password

**Story:** As a new user, I want to sign up with email and password so that I can access the product.

**Acceptance criteria:**

- Given a new visitor on `/signup`, when they fill in `email-input` and `password-input` and press "Sign up" (`signup-button`), then a session is created and they land on `/app/posts`.
- Given the optional blog name field (`blog-name-input`) is filled in, when signup succeeds, then that name appears in the navigation.
- Given the blog name is left blank, when signup succeeds, then the blog is called "My blog".
- Given an email that already has an account, when they submit, then an error message (`auth-error`) appears and they stay on `/signup`.

**Priority:** Must-have
**Effort:** Small

### Story 2 — Log in with email and password

**Story:** As a returning user, I want to log in so that I can see my own data.

**Acceptance criteria:**

- Given an existing account, when the writer submits the correct details on `/login` with "Log in" (`login-button`), then they land on `/app/posts` and see only their own posts.
- Given a wrong password, when they submit, then an error message (`auth-error`) appears and they stay on `/login`.
- Given a visitor who is not signed in, when they open `/app/posts`, then they are sent to `/login`.

**Priority:** Must-have
**Effort:** Small

### Story 3 — Session persists across reload

**Story:** As a signed-in user, I want my session to persist across reloads so that I don't have to log in every time.

**Acceptance criteria:**

- Given a signed-in writer on `/app/posts`, when they reload the page, then the post list is shown again without a login step.
- Given a saved session that is invalid or expired, when the writer reloads or takes an action, then the session is cleared and they are sent to `/login`.

**Priority:** Must-have
**Effort:** Small

### Story 4 — Log out

**Story:** As a signed-in user, I want to log out so that my session ends.

**Acceptance criteria:**

- Given a signed-in writer, when they press "Log out" (`logout-button`), then they land on `/login`.
- Given they have logged out, when they open `/app/posts`, then they are sent to `/login`.
- Given a signed-in writer on a public blog or post page, then "My posts" (`my-posts-link`) and "Log out" (`logout-button`) are shown at the top.
- Given a reader who is not signed in, when they open the same page, then neither is shown.

**Priority:** Must-have
**Effort:** Small

### Story 5 — Write a post and save it as a draft

**Story:** As a writer, I want to write a post and save it as a draft so that I can work on it privately.

**Acceptance criteria:**

- Given a writer on `/app/posts`, when they press "New post" (`new-post-button`), then `/app/posts/new` opens with an empty title (`post-title-input`) and body (`post-body-input`).
- Given a title and body are entered, when they press "Save" (`save-post`), then the address changes to `/app/posts/:id` and the status label (`post-status`) reads "Draft".
- Given a saved draft, when the page is reloaded, then the same title and body are shown.
- Given a saved draft, when the public blog is opened, then the draft is not listed.
- Given the title is empty, when they look at "Save" and "Publish", then both buttons are disabled.

**Priority:** Must-have
**Effort:** Medium

### Story 6 — See my posts and their status

**Story:** As a writer, I want to see all my posts and their status so that I know what is live.

**Acceptance criteria:**

- Given a writer with posts, when they open `/app/posts`, then each row (`post-row`) shows the title and a "Draft" or "Published" label, most recently changed first.
- Given a row, when they click its title, then `/app/posts/:id` opens for that post.
- Given a writer with no posts, when they open `/app/posts`, then a message (`empty-posts`) invites them to write their first one.
- Given any signed-in screen, when they press "View blog" (`view-blog-link`), then their public blog opens.

**Priority:** Must-have
**Effort:** Small

### Story 7 — Publish a post

**Story:** As a writer, I want to publish a post so that people can read it.

**Acceptance criteria:**

- Given a saved draft, when the writer presses "Publish" (`publish-post`), then `post-status` reads "Published" and a "View live post" link (`view-live-post`) appears.
- Given a new post that was never saved, when they press "Publish", then it is saved and published in that one step.
- Given a draft with unsaved changes, when they press "Publish", then the published post includes those changes.
- Given a published post, when they press "View live post", then its public page opens.

**Priority:** Must-have
**Effort:** Medium

### Story 8 — Browse a public blog

**Story:** As a reader with no account, I want to see a blog's published posts so that I can choose one to read.

**Acceptance criteria:**

- Given a visitor who is not signed in, when they open `/blog/:blog_slug`, then they see the blog's name (`blog-name`) and its published posts (`public-post-link`), newest first.
- Given each listed post, then its title, publish date and a short summary are shown.
- Given a blog with no published posts, then the message "No posts yet" is shown.
- Given a blog address that does not exist, then the message "Blog not found" is shown.

**Priority:** Must-have
**Effort:** Small

### Story 9 — Read a published post

**Story:** As a reader with no account, I want to open and read a published post so that I get the writer's full piece.

**Acceptance criteria:**

- Given a visitor on a public blog, when they click a post, then `/blog/:blog_slug/:post_slug` opens with the title (`public-post-title`), publish date and full body (`public-post-body`).
- Given a body with Markdown headings, bold text, lists or links, then they are shown formatted, not as raw symbols.
- Given a post that is a draft or does not exist, when its address is opened, then the message "Post not found" is shown.
- Given a public post, then a link leads back to the blog's list.

**Priority:** Must-have
**Effort:** Small

## Should-have

### Story 10 — Edit a post

**Story:** As a writer, I want to edit a post, including a published one, so that I can fix mistakes.

**Acceptance criteria:**

- Given a published post, when the writer changes the body and presses "Save", then the public page shows the new text after a reload.
- Given a published post, when its title is changed and saved, then its public address stays the same.

**Priority:** Should-have
**Effort:** Small

### Story 11 — Unpublish a post

**Story:** As a writer, I want to unpublish a post so that readers can no longer see it.

**Acceptance criteria:**

- Given a published post, when the writer presses "Unpublish" (`unpublish-post`), then `post-status` reads "Draft" and `view-live-post` disappears.
- Given an unpublished post, when a reader opens its old address, then "Post not found" is shown.
- Given it is published again, then its address and original publish date are unchanged.

**Priority:** Should-have
**Effort:** Small

### Story 12 — Delete a post

**Story:** As a writer, I want to delete a post so that my list stays tidy.

**Acceptance criteria:**

- Given a saved post, when the writer presses "Delete" (`delete-post`), then a browser confirmation asks them to confirm.
- Given they confirm, then they return to `/app/posts` and the post is gone from both the list and the public blog.
- Given they cancel, then nothing changes.

**Priority:** Should-have
**Effort:** Small

## Nice-to-have

- As a writer, I want to schedule a post so that it goes live when I choose.
- As a writer, I want to tag posts so that readers can browse by topic.
- As a writer, I want to restore an earlier version so that I can undo a bad edit.
- As a writer, I want to choose a post's web address so that it is short and memorable.

## Edge cases to discuss

- Two posts on one blog have the same title. The second address gets a number added, such as `fixing-a-chair-2`.
- Two blogs have the same name. The second blog's address also gets a number added.
- A title contains only symbols or emoji, so no address can be made from it. The address falls back to `post`.
- A writer leaves the editor without saving. This build does not warn them, and the changes are lost.

## Questions for the team

None of these block the build.

1. Should the editor warn writers before they leave with unsaved changes?
2. Should writers be able to rename their blog after signup?
