# NBA Finals Media Delivery — S3 + CloudFront

A static media site for a fictional Knicks–Spurs Finals, built to work through a
real question: **when a few million people hit the same page in the same minute,
what actually keeps it up?**

The answer here is Amazon S3 for origin storage with Amazon CloudFront in front
of it, so championship photos are served from an edge location near the user
instead of from a single bucket in one region.

---

## The scenario

Game 7 ends and traffic arrives all at once. Serving images straight out of a
single S3 bucket means every request crosses the same distance to the same
region, and the experience degrades exactly when the most people are watching.

CloudFront caches the content at edge locations worldwide, so the origin serves
each object far less often and the fan gets it from somewhere close.

The page explains the architecture as it goes — origin, distribution, cache
behavior — alongside the Linux and Git workflow used to build and deploy it.

---

## Architecture

```
 Fans worldwide
       │
       ▼
 Amazon CloudFront  ── caches at edge locations
       │
       ▼
 Amazon S3          ── stores the site, images, CSS, JS
```

**Why a CDN rather than a bigger bucket:** S3 scales storage, not distance. The
delay a fan in London feels loading an image out of `us-east-1` is physics, not
capacity. Edge caching is the part that addresses it.

---

## What's in here

| Path | Contents |
|---|---|
| `index.html` | The site — problem framing, architecture walkthrough, championship gallery |
| `styles.css` | Layout and card/grid styling |
| `images/game-1…5/` | Per-game highlight images, organized by game |
| `media/` | Structured placeholders for highlights, interviews, and graphics |

Media is foldered by game rather than dumped flat, so cache behaviors and access
rules can be scoped per prefix.

---

## Deploying it

```bash
# Upload the site to the origin bucket
aws s3 sync . s3://<your-bucket> --exclude ".git/*" --exclude "README.md"

# After a content change, expire the cached objects
aws cloudfront create-invalidation \
  --distribution-id <your-distribution-id> \
  --paths "/*"
```

The invalidation step matters: without it CloudFront keeps serving the previous
version until the TTL expires, which looks exactly like "my deploy didn't work."

---

## Scope

This is a **front-end and architecture study**, not a live production
deployment. The page explains and diagrams the S3 + CloudFront delivery path and
was deployed manually to a bucket and distribution. The figures shown in the
metrics section illustrate the scenario — they are not measurements from live
traffic. `script.js` is loaded but currently empty; the page needs no JavaScript
to render.

For infrastructure defined in code and shipped by an automated pipeline, see
[cloudcourt-stats-cicd](https://github.com/jamil3424-bit/cloudcourt-stats-cicd).

---

**Stack:** Amazon S3 · Amazon CloudFront · IAM · static website hosting · HTML/CSS · Git · Linux CLI
