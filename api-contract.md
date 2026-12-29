# API contract

_Sprint Zero build. Stack: node-react. Data layer: local. Level: MVP._

## Auth

The backend exposes `POST /auth/signup`, `POST /auth/login` and `GET /auth/me`. Signup and login return `{ access_token, user }`. The client stores the token in `localStorage` under the key `access_token` and sends it as `Authorization: Bearer <token>` on every protected call. The backend verifies its own JWT. Tokens last 7 days. Logging out only clears the token on the client; there is no logout endpoint.

A missing, invalid or expired token on a protected endpoint returns `401` with:

```json
{ "error": "unauthorized", "message": "Invalid or expired token." }
```

Posts are scoped to the authenticated user by `user_id`. `GET /posts` returns only the current user's posts. Reading, updating, publishing, unpublishing or deleting a post checks ownership first, and a post owned by someone else returns `404`, exactly as if it did not exist.

The `/public/*` endpoints need no token and only ever return published posts.

## Base URL

`http://localhost:3001`

The frontend runs at `http://localhost:5173`, and the backend must allow that origin.

## Entities

- `User` — a writer's account. Each user has exactly one blog, stored as `blog_name` and `blog_slug` on the user.
- `Post` — a piece of writing owned by one user, either `draft` or `published`.

### User shape

| Field | Type | Notes |
|---|---|---|
| `id` | UUID string | |
| `email` | string | Unique. Stored in lowercase. |
| `blog_name` | string | Shown to readers. |
| `blog_slug` | string | Unique. Created from `blog_name` at signup and never changes. |
| `created_at` | ISO 8601 string | |

The password and its hash are never returned.

### Post shape

| Field | Type | Notes |
|---|---|---|
| `id` | UUID string | |
| `title` | string | Required. |
| `body` | string | Markdown. May be an empty string. |
| `status` | `"draft"` or `"published"` | |
| `slug` | string or `null` | `null` until first publish. Unique within a blog. |
| `published_at` | ISO 8601 string or `null` | Set at first publish. |
| `created_at` | ISO 8601 string | |
| `updated_at` | ISO 8601 string | Changes on every update, publish or unpublish. |

### Slug rules

- Lowercase the text, replace each run of characters other than `a-z` and `0-9` with one hyphen, and trim hyphens from both ends.
- If nothing is left, use `blog` for a blog or `post` for a post.
- If the slug is taken, add `-2`, then `-3`, and so on. Blog slugs are unique across all users. Post slugs are unique within one user's posts, including unpublished ones.

## Endpoints

### POST /auth/signup

**Purpose:** Create an account and its blog.
**Auth:** public
**Request body:**

```json
{ "email": "maya.torres@example.com", "password": "walnut-and-wax", "blog_name": "The Mended Chair" }
```

**Response:** `201 Created`

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.example.signature",
  "user": {
    "id": "5b0f6c1e-3a57-4d1c-9a43-7f2f0c8f6a11",
    "email": "maya.torres@example.com",
    "blog_name": "The Mended Chair",
    "blog_slug": "the-mended-chair",
    "created_at": "2026-12-20T18:04:00.000Z"
  }
}
```

**Notes:** `blog_name` is optional; if missing or blank, use `"My blog"`. Missing email or password returns `400` with `{ "error": "invalid_input", "message": "Email and password are required." }`. An email already in use returns `409` with `{ "error": "email_taken", "message": "An account with this email already exists." }`.

### POST /auth/login

**Purpose:** Log in to an existing account.
**Auth:** public
**Request body:**

```json
{ "email": "maya.torres@example.com", "password": "walnut-and-wax" }
```

**Response:** `200 OK`, with the same `{ access_token, user }` shape as signup.
**Notes:** An unknown email and a wrong password both return `401` with `{ "error": "invalid_credentials", "message": "Email or password is incorrect." }`.

### GET /auth/me

**Purpose:** Return the signed-in user, to restore a session after a reload.
**Auth:** required
**Request body:** none
**Response:** `200 OK`

```json
{
  "user": {
    "id": "5b0f6c1e-3a57-4d1c-9a43-7f2f0c8f6a11",
    "email": "maya.torres@example.com",
    "blog_name": "The Mended Chair",
    "blog_slug": "the-mended-chair",
    "created_at": "2026-12-20T18:04:00.000Z"
  }
}
```

**Notes:** Returns `401` if the token is valid but the user no longer exists.

### GET /posts

**Purpose:** List all of the signed-in writer's posts, drafts included.
**Auth:** required
**Request body:** none
**Response:** `200 OK`

```json
{
  "posts": [
    {
      "id": "c2a8f0de-6b1f-4f0e-8a55-1f7f3f1f9b02",
      "title": "Choosing a wood glue",
      "body": "I have tried four so far.",
      "status": "draft",
      "slug": null,
      "published_at": null,
      "created_at": "2026-12-22T08:15:00.000Z",
      "updated_at": "2026-12-22T08:40:00.000Z"
    },
    {
      "id": "9e4d2b7a-0c3e-4b8e-b1d6-52a9c7e0d3f4",
      "title": "Fixing a wobbly chair",
      "body": "Start with the **joints**, not the legs.",
      "status": "published",
      "slug": "fixing-a-wobbly-chair",
      "published_at": "2026-12-20T18:30:00.000Z",
      "created_at": "2026-12-20T18:10:00.000Z",
      "updated_at": "2026-12-20T18:30:00.000Z"
    }
  ]
}
```

**Notes:** Sorted by `updated_at`, newest first. No posts returns `{ "posts": [] }`.

### GET /posts/:id

**Purpose:** Return one of the writer's own posts, for the editor.
**Auth:** required
**Request body:** none
**Response:** `200 OK`

```json
{
  "post": {
    "id": "c2a8f0de-6b1f-4f0e-8a55-1f7f3f1f9b02",
    "title": "Choosing a wood glue",
    "body": "I have tried four so far.",
    "status": "draft",
    "slug": null,
    "published_at": null,
    "created_at": "2026-12-22T08:15:00.000Z",
    "updated_at": "2026-12-22T08:40:00.000Z"
  }
}
```

**Notes:** An unknown post, or one owned by another user, returns `404` with `{ "error": "not_found", "message": "Post not found." }`.

### POST /posts

**Purpose:** Create a draft.
**Auth:** required
**Request body:**

```json
{ "title": "Choosing a wood glue", "body": "I have tried four so far." }
```

**Response:** `201 Created`, with the same `{ post }` shape as `GET /posts/:id`.
**Notes:** A new post always has status `draft`. `body` defaults to an empty string. A missing or blank title returns `400` with `{ "error": "invalid_input", "message": "Title is required." }`.

### PUT /posts/:id

**Purpose:** Update a post's title and body.
**Auth:** required
**Request body:**

```json
{ "title": "Choosing the right wood glue", "body": "I have tried five so far." }
```

**Response:** `200 OK`, with the updated `{ post }`.
**Notes:** Both fields are sent every time. `status`, `slug` and `published_at` do not change. Saving a published post updates the public page immediately. A blank title returns the same `400` as `POST /posts`. Returns `404` as in `GET /posts/:id`.

### POST /posts/:id/publish

**Purpose:** Make a post public.
**Auth:** required
**Request body:** none
**Response:** `200 OK`

```json
{
  "post": {
    "id": "c2a8f0de-6b1f-4f0e-8a55-1f7f3f1f9b02",
    "title": "Choosing the right wood glue",
    "body": "I have tried five so far.",
    "status": "published",
    "slug": "choosing-the-right-wood-glue",
    "published_at": "2026-12-23T09:00:00.000Z",
    "created_at": "2026-12-22T08:15:00.000Z",
    "updated_at": "2026-12-23T09:00:00.000Z"
  }
}
```

**Notes:** This is an action, so it returns `200`, not `201`. The first publish sets `slug` and `published_at`; later publishes keep both. Publishing a post that is already published changes nothing and returns it. The client saves unsaved changes with `POST /posts` or `PUT /posts/:id` before calling this. Returns `404` as in `GET /posts/:id`.

### POST /posts/:id/unpublish

**Purpose:** Turn a published post back into a draft.
**Auth:** required
**Request body:** none
**Response:** `200 OK`, with the updated `{ post }` and `status` set to `"draft"`.
**Notes:** Keeps `slug` and `published_at`. Unpublishing a draft changes nothing and returns it. Returns `404` as in `GET /posts/:id`.

### DELETE /posts/:id

**Purpose:** Permanently delete a post.
**Auth:** required
**Request body:** none
**Response:** `204 No Content`
**Notes:** Returns `404` as in `GET /posts/:id`.

### GET /public/blogs/:blog_slug

**Purpose:** Return a blog and its published posts, for readers.
**Auth:** public
**Request body:** none
**Response:** `200 OK`

```json
{
  "blog": { "blog_name": "The Mended Chair", "blog_slug": "the-mended-chair" },
  "posts": [
    {
      "title": "Fixing a wobbly chair",
      "slug": "fixing-a-wobbly-chair",
      "excerpt": "Start with the joints, not the legs.",
      "published_at": "2026-12-20T18:30:00.000Z"
    }
  ]
}
```

**Notes:** Published posts only, sorted by `published_at`, newest first. `excerpt` is the start of the body with Markdown symbols removed, at most 160 characters, ending in `…` if it was cut. The writer's email is never returned. An unknown blog returns `404` with `{ "error": "not_found", "message": "Blog not found." }`.

### GET /public/blogs/:blog_slug/posts/:post_slug

**Purpose:** Return one published post, for readers.
**Auth:** public
**Request body:** none
**Response:** `200 OK`

```json
{
  "blog": { "blog_name": "The Mended Chair", "blog_slug": "the-mended-chair" },
  "post": {
    "title": "Fixing a wobbly chair",
    "slug": "fixing-a-wobbly-chair",
    "body": "Start with the **joints**, not the legs.",
    "published_at": "2026-12-20T18:30:00.000Z"
  }
}
```

**Notes:** A draft, an unpublished post, an unknown post or an unknown blog all return `404` with `{ "error": "not_found", "message": "Post not found." }`. The client renders `body` as Markdown and must not run raw HTML.

## Conventions

- All request and response bodies are JSON.
- Timestamps are ISO 8601 strings in UTC (e.g. `"2026-12-20T18:30:00.000Z"`).
- IDs are UUID v4 strings.
- The backend never returns `user_id` in response bodies; it is implicit from the session.
- A `POST` that creates a resource returns `201 Created`. Login and the publish and unpublish actions return `200 OK`.
- `PUT` returns `200 OK` with the updated resource.
- `DELETE` returns `204 No Content`.
- Error responses use the shape `{ "error": "short_code", "message": "Human readable." }`.
- An unexpected failure returns `500` with `{ "error": "server_error", "message": "Something went wrong." }`.

## Deliberately not included

- Changing or deleting a user or blog. No story needs it.
- Listing all blogs. A reader arrives with a blog's address.

## What agents must NOT do

- Do not add or remove endpoints without updating this file first.
- Do not change response shapes. The frontend and backend engineers build against this document in parallel, so shape drift breaks the build.
- Do not skip the token check on protected routes.
