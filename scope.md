# Sprint Zero — Scope

## Reference

- **Company URL:** https://ghost.org
- **Repo URL:** not provided

## Build configuration

- **Project type:** web-app
- **Stack profile:** node-react
- **Data layer:** local

A React + Vite UI talking to an Express API, with data and auth stored locally in SQLite (no external account needed).

## Build level

**MVP**

Real accounts and real saved posts, with one core loop that works end-to-end; no production polish beyond that.

## Core loop

A writer logs in, writes a post, and publishes it. A reader with no account then reads that post on the public blog.

## Excludes

- Payments
- Sharing
- Mobile app
- Dark mode
- Comments
- Newsletters
- Analytics
- Multiple authors
- Image uploads

## Assumptions made during scoping

- [ASSUMED] The project is called `my-blog`, taken from the draft answer the user accepted.
- [ASSUMED] "Default stack" means `node-react`, the kit's default stack profile.
- [ASSUMED] "Multiple authors" excludes several writers collaborating on one blog. Signup still exists, because the MVP level includes real auth.
