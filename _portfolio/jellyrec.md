---
title: JellyRec
description: Movie recommendations based on the favorites in your own Jellyfin media server.
thumbnail: /assets/images/jellyrec/recommendations.webp
thumbnail_alt: JellyRec's recommendations tab, showing a row of movie posters
period: Since July 2024
context: Personal project
stack: [Next.js, Flask, scikit-learn, Docker Compose]
links:
  - label: Write-up
    url: /blog/jellyrec/
  - label: Source code
    url: https://github.com/zzuo123/jellyrec
order: 1
---

JellyRec is a web app you host next to your Jellyfin server. It reads the movies you've marked as favorites and recommends others you might like, including ones that aren't on your server yet.

- **Sign-in:** you use your existing Jellyfin account.
- **Recommendations:** it uses item-based collaborative filtering. JellyRec compares movies by how MovieLens users rated them, then ranks the ones closest to your favorites.
- **Setup:** Docker Compose starts the Next.js web app and the Flask recommendation service together.
