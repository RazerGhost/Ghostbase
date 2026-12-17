---
title: "What I'm building: SHADE"
date: 2026-11-07
tags: [projects, shade, self-hosted]
excerpt: SHADE is self-hosted software for client sites. It is pre-release and still private.
draft: false
---

Update, 19 November 2026: SHADE is now open source under Apache-2.0 — see
[SHADE is open source](/devlog/2026-11-19-shade-is-open-source).

Most of my time lately goes into SHADE.

SHADE is self-hosted software that runs underneath client sites. Each client gets their
own instance, on their own server, with their own database.

Editors work in an admin app. Plugins add what a client needs, like
appointments or a shop. The site itself can be built in any framework, and it
reads its content over an API.

The client owns their instance. There are no licence keys and no outside
services. Another developer can take it over without asking me.

It isn't ready yet. Formats and APIs still change. There's a
[project page](/projects/shade) for now, and I'll write more when there's
something to try.
