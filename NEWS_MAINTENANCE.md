# Maintaining research news

News is stored in `_news/YYYY-MM-DD-short-title.md`. The homepage shows the five newest entries; /news/ lists the complete archive.

## Update after posting on LinkedIn

1. Copy the public post link from LinkedIn's post menu.
2. Create a news file using the template below, with the original posting date.
3. Write a concise research-focused summary and preserve the original LinkedIn link.
4. Commit and push to main. The existing Deploy site workflow rebuilds the website.

```yaml
---
layout: post
title: "Research update title"
date: 2026-11-29 12:00:00 +0000
inline: false
related_posts: false
linkedin_url: https://www.linkedin.com/feed/update/urn:li:activity:POST_ID/
---
```

Add the summary below the front matter, followed by an Original LinkedIn post link. Check for an existing linkedin_url before importing, to avoid duplicates. Dates are date-only editorial metadata; the noon time is not a claimed posting time.

## Automatic synchronization: not enabled

LinkedIn's official Posts API requires restricted, approved `r_member_social` access to retrieve personal posts:
https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/posts-api

A future integration can poll the approved API, deduplicate by post ID, create these same news files, and trigger deployment. It needs an approved LinkedIn application and authorized credentials stored as GitHub secrets. No credentials, scheduled scraper, or automatic LinkedIn publishing have been configured.

Until that access exists, use the post-link workflow above, or supply the link and text to Codex for an update. This does not automatically detect posts made on LinkedIn.

## Backfill provenance

The ten initial entries were summarized from Rui Wu's own globally visible LinkedIn posts in the signed-in browser on 29 November 2026. Pure reposts of others' announcements were excluded. Public activity IDs were taken from each post's analytics link; original dates were recovered from the activity ID timestamp (ID shifted right by 22 bits, Unix milliseconds). The summaries distinguish announcement dates from conference and visit dates. The 2026 acceptance announcement remains a historical announcement; the bibliography records the published article.

## Journal cover sources

Covers are representative journal identifiers, not claims that these articles were featured on the cover. Files are hosted locally to avoid unreliable third-party image loading.

| Asset | Publisher source |
| --- | --- |
| grl.jpg | https://media.wiley.com/journal/19448007-cover.jpg |
| sna.gif | https://ars.els-cdn.com/content/image/S09244247.gif |
| ijrmms.gif | https://ars.els-cdn.com/content/image/S13651609.gif |
| jnde.jpg | https://media.springernature.com/w306/springer-static/cover/journal/10921.jpg |
| pre.png | https://journals.aps.org/pre/issues/110/4/deliverables/front-cover/print/1 |

The APS cover was rendered from the publisher PDF. Other files are the publisher's journal thumbnails. Cover artwork and journal branding belong to their respective rights holders.
