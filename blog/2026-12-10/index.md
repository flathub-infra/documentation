---
slug: app-listing-translations
title: Translating your app's Flathub page
authors: [razze]
---

You can now translate app listings in your browser on our new
[App Translations](https://flathub.org/en/app-translations) page.
For apps that keep their metainfo file in the Flathub packaging repository,
our bot sends the translations to the maintainers as a pull request.

<!-- truncate -->

When I was setting up a new laptop for my mother-in-law, I noticed she
was hesitant to install an app. The description in the app store was in
a language she wasn't comfortable reading.

I suspect the app itself was available in her language. But a translated
menu doesn't do you much good if you're still trying to decide whether
to install the app in the first place.

So how can we make it easier to translate app descriptions on Flathub?
For a start, it helps if translators don't have to know what an AppStream
metainfo file is.

To test the new tool, I picked OpenTTD and translated its listing into
German, including the caption under this screenshot:

![OpenTTD's Flathub page shows a busy railway station with the caption "Build efficient railway networks to move passengers and cargo".](openttd-railway.webp)

All I had to type into the form was the German text. Flathub's bot took
care of the XML and opened [PR #163](https://github.com/flathub/org.openttd.OpenTTD/pull/163)
in OpenTTD's packaging repository. Here's the bit of the
metainfo file that the maintainers get to review for that screenshot:

```xml
<caption>Build efficient railway networks to move passengers and cargo</caption>
<caption xml:lang="de">Bauen Sie effiziente Schienennetze für den Personen- und Güterverkehr</caption>
```

Why a pull request when I entered the text on Flathub? The description
and captions you see on OpenTTD's page come from the metainfo file in
its Flathub packaging repository. If the maintainers merge my changes,
the next build includes them. Once Flathub publishes that build and
updates its catalog, you'll see the caption on the German version of
OpenTTD's page. Nothing changes in the game itself.

There's one more translation in [that pull request](https://github.com/flathub/org.openttd.OpenTTD/pull/163/files)
worth pointing out. I translated "The OpenTTD team" as "Das OpenTTD-Team".
Flathub offers the developer name for translation by default. If you publish
under your own name, you probably want to keep it as written. Here's how
to tell translators to leave it alone:

```xml
<developer id="org.example">
  <name translate="no">Alex Rivera</name>
</developer>
```

Check the other fields, too. Flathub skips everything inside an element
marked `translate="no"`, so putting it on `<description>` excludes every
paragraph from translation.

## What if your app already ships its own metainfo file?

The reason I could translate OpenTTD's listing on Flathub is that its
maintainers keep the metainfo file there. If you keep yours alongside
your app's source code, that's where the translations belong, too.

Take GNOME Calculator. Its translators work on the app description in the
same place they translate the menus. The developers list the metainfo
template in [`po/POTFILES.in`](https://github.com/GNOME/gnome-calculator/blob/main/po/POTFILES.in)
so gettext picks up the description. At build time, they use
[Meson](https://github.com/GNOME/gnome-calculator/blob/main/data/meson.build)
to merge the translations into the metainfo file. By the time Flathub
gets that file, it already contains the translations.

What happens the next time you rewrite your description? If you use
gettext, check that the new text shows up in the translation template
you send to translators. If you generate that `.pot` file by hand with
`itstool`, remember to run it again after changing the text in your
metainfo file.

The [AppStream guide to translating metadata](https://www.freedesktop.org/software/appstream/docs/sect-Quickstart-Translation.html)
shows how to automate this with Meson.

## How does your app look in another language?

Open your app's page on Flathub and switch to another language you know.
Imagine you've never used the app. Can you tell what it does from the
description and screenshots?

If you keep your metainfo file in the Flathub packaging repository, look
for your app on [App Translations](https://flathub.org/en/app-translations)
and try translating a missing caption. If you keep it upstream, ask your
project's translators to take a look at the listing with you.

Happy translating!
