---
name: SHADE
description: "Hosted by you or for you, shaped to fit, and always yours: what businesses and organisations run their website, shop and bookings on. Open source, still young."
href: 'https://github.com/shadehq-dev/shade'
live: 'https://shadehq.dev'
tags:
  - self-hosted
stack:
  - typescript
  - node
  - hono
  - nuxt
  - drizzle
  - postgres
  - valkey
  - docker
images: []
status: active
featured: false
draft: false
date: '2026-11-07'
---
SHADE is one of my own projects: the system a business or organisation runs its
website, its shop and its bookings on, with the admin behind them in one place.
Usually a developer or a host sets it up, but it stays the business's own — if
it ever switches developer or host, the data, the backups and the setup go with
it.

It's open source under Apache-2.0: the code and docs are public, and anyone may host
it, run it and change it. The core holds the things a business has to get
right: accounts with permissions down to a single field, an audit log of every
change and who made it, privacy tools, encrypted backups, and the rules around
VAT, invoice numbers and retention. On top of that sit modules — shop, bookings,
payments, forms, a website editor, analytics. All ten official modules are free.

Two choices shape everything else. Untrusted plugins run in a sandbox; trusted
ones are signed and approved by an admin. And the website is just one module:
any framework can render it, because it reads its content over the API — Astro,
Next.js, Nuxt, SvelteKit or plain HTTP.

You can try it now: pre-releases install as npm packages, a Docker image or the
desktop launcher, and the docs walk through setup on a server the business
chooses. The latest is Shade Desk 0.1.1. Nothing runs in production yet, so
treat it as a pre-release — data formats and APIs can still change. I also
build on it for clients.

The project lives at [shadehq.dev](https://shadehq.dev), the docs at
[docs.shadehq.dev](https://docs.shadehq.dev) and the code at
[github.com/shadehq-dev/shade](https://github.com/shadehq-dev/shade).
