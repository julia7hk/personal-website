---
title: "Spotify Project - Day 10"
date: "2026-12-24"
description: "Hosting the app on oc40 at music.julia7hk.com, alongside FalconUp"
dayNumber: 10
tags: ["spotify", "oc40", "nginx", "docker"]
---

hosting spotify on [`music.julia7hk.com`](https://music.julia7hk.com) alongside falconup

**one nginx per server (host)**, not one per project.

```bash
ubuntu@oc40:~/_proj/spotify/ops$ docker network create edge
59e7ae71ee53a4cbaf1247d81f6b839d80b09f82b630acf0030a8ed157b10102
ubuntu@oc40:~/_proj/spotify/ops$
```

omg it works ??? 😭

![Spotify dashboard live at music.julia7hk.com](/blog-images/spotify-project-12-24-2026/image.png)
