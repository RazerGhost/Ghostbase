---
title: "What I'm building: SHADE"
date: 2026-11-07
tags: [projects, shade, self-hosted, open-source]
excerpt: SHADE is self-hosted, open-source software for client sites. It is pre-release.
draft: false
---

Most of my time lately goes into SHADE.

SHADE is self-hosted software that runs underneath client sites. Each client gets their
own instance, on their own server, with their own database.

Editors work in an admin app. Plugins add what a client needs, like
appointments or a shop. The site itself can be built in any framework, and it
reads its content over an API.

The client owns their instance. There are no licence keys and no outside
services. Another developer can take it over without asking me.

SHADE is open source under Apache-2.0 — the code is public, and anyone may host
an instance, run it and change it. You can try it now: pre-releases install as an
npm package, a Docker image or the desktop launcher, the latest is Shade Desk 0.1.1,
and the docs at [docs.shadehq.dev](https://docs.shadehq.dev) walk through setup.
The code is at [github.com/shadehq-dev/shade](https://github.com/shadehq-dev/shade).

It isn't ready yet: formats and APIs still change until the first stable release.
There's a [project page](/projects/shade) with the details.
