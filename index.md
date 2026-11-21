---
title: Tributary
---

# Tributary

Tributary is a Windows app that changes your desktop wallpaper and lock screen. You choose where the pictures come from: folders on your PC, online collections, or new pictures that arrive by themselves. You can mix them however you like.

It's made by LEIIID and available from the Microsoft Store.

- [Privacy policy](privacy.html)
- [For website owners](#for-website-owners)

## Help and contact

Something not working, or an idea for the app? **[Report a problem or suggest something](https://github.com/rlovelessiii/tributary/issues/new)**. You'll need a free GitHub account to post.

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
