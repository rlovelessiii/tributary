---
title: Tributary
---

# Tributary

Tributary is a Windows app that changes your desktop wallpaper and lock screen. You choose where the pictures come from: folders on your PC, online collections, or new pictures that arrive by themselves. You can mix them however you like.

It's made by LEIIID and available from the Microsoft Store.

- [Privacy policy](privacy.html)
- [Copyright complaints](#copyright-complaints)
- [For website owners](#for-website-owners)

## Help and contact

Something not working, or an idea for the app? **[Report a problem or suggest something](https://github.com/rlovelessiii/tributary/issues/new)**. You'll need a free GitHub account to post.

## Copyright complaints

Tributary doesn't host or send out any pictures. Each PC downloads pictures straight from the site they're on (GitHub, NASA, ESO, ESA/Webb or Wikimedia Commons), the way a web browser would. The picture sources Tributary suggests are ones whose licences allow it, and it shows each picture's credit and licence where the site gives them. Collections on GitHub are found by a search the user types, and are made and published by other people.

If a collection or source that Tributary finds or suggests uses your work without permission, **[tell us here](https://github.com/rlovelessiii/tributary/issues/new?title=Copyright%20complaint)** (a free GitHub account is needed to post). Please include:

- The collection or source: its link, or its name as Tributary shows it.
- Which pictures are yours, and where your original work can be seen.
- How to reach you.

Tributary will take it out of its search results, featured collections and suggestions in its next update, and say so on your issue. To have the pictures themselves taken down, also contact the site they're on, because that's where they're kept. For GitHub, that's [GitHub's DMCA takedown policy](https://docs.github.com/en/site-policy/content-removal-policies/dmca-takedown-policy).

## For website owners

Tributary downloads pictures from public sites. The full list is in the [privacy policy](privacy.html#sites-tributary-connects-to). Its requests identify themselves with a User-Agent like this:

```
Tributary/1.2.3 (https://rlovelessiii.github.io/tributary/)
```

How it behaves:

- **Daily feeds:** each PC checks at most once a day, at a slightly different time on each PC, after the site's new picture is usually out.
- **Big collections** (Wikimedia Commons' desktop backgrounds and Picture of the Year): each PC checks at most once a week.
- **Opening the app's browse page never checks a feed.** It only downloads the small previews of the pictures on screen. Pictures are downloaded one at a time when a wallpaper is needed.
- **Wikimedia:** API requests and downloads go one at a time, ask for compressed answers, and follow Wikimedia's [User-Agent policy](https://foundation.wikimedia.org/wiki/Policy:Wikimedia_Foundation_User-Agent_Policy).
- **When a site says it's busy** (429, or 503 with Retry-After), the app waits as long as it's asked. If the wait is long, it stops and tries again later.

If Tributary causes your site any trouble, please [open an issue](https://github.com/rlovelessiii/tributary/issues/new) and it will be fixed.
