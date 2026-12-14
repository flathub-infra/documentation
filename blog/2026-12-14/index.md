---
slug: app-update-checks
title: Making app updates easier to review on Flathub
authors:
  - razze
---

You can now review dependency updates on Flathub without having to
hunt down the changelog yourself.

We've updated [Flatpak External Data Checker](https://github.com/flathub-infra/flatpak-external-data-checker),
the tool that opens pull requests for new versions of your app and its
dependencies. Those pull requests now link to release notes and upstream
changes whenever they're available.

<!-- truncate -->

When I went looking for a changelog, I usually wanted to know one
thing. Can we just update the dependency or do we need to adjust our
code to work with the new version?

Those links come in handy for a pull request like
[PR #1141][telegram] for Telegram Desktop. Apart from Telegram Desktop
itself, it also updates the patches Telegram applies to Qt. You won't
find much about those in the [release notes for Telegram Desktop
7.5.3][notes].

That's why each source gets its own row in the new "Source updates"
table. You can [compare Telegram Desktop 7.5.2 and 7.5.3][comparison]
and [see what changed in the Qt patches][patches] separately.

![The Source updates table links to a comparison for each of the four sources and to the release notes for Telegram Desktop 7.5.3.](source-updates.png)

## Following releases on GitHub and Codeberg

If you've ever written a `jq` query just to get the latest release
of a project on GitHub, you can probably get rid of it now. We've
added two new checker types for [GitHub][github] and [Forgejo][forgejo].

For example, if you use the source archive GitHub generates for each
release, this is all you need to add to that source in your manifest:

```yaml
x-checker-data:
  type: github
  repo: example/project
  source-archive: tarball
```

Replace `example/project` with the repository you want to follow.
By default, the checker tracks the latest stable release. If you also
want GitHub prereleases, add `include-prereleases: true`.

If you host your project on Codeberg, change `type: github` to
`type: forgejo` and add `instance: https://codeberg.org`.

What if you upload your own builds to the release? With either checker
you can replace `source-archive: tarball` with something like
`asset-name: 'project_${version}_amd64.deb'`.

Now say you upload the `amd64` package for version 2.0 before lunch
and the `arm64` package afterwards. You probably don't want a pull
request that updates just the `amd64` package because Flathub happened
to check for updates over lunch.

You can now [group the two downloads][groups] by adding the same line
to each source's `x-checker-data`:

```yaml
update-group: app-binaries
```

That way, the checker waits until it finds version 2.0 for both
architectures. It can still update unrelated dependencies in the meantime.

## Check your updates before pushing

You can now [check your manifest offline][lint]:

```sh
flatpak-external-data-checker --lint org.example.App.yml
```

If there's an error in your `x-checker-data`, you'll get the filename
and the field to look at. This also works if you keep your modules
in separate files. To find out if you got the filename of the `.deb`
right, you'll have to run the checker without `--lint`.

Of course, you still have to remember to run it. For Kodi, I
[added `--lint` to our CI][kodi] so GitHub Actions runs it on every
push and pull request.

## What about shared modules?

For `shared-modules` there's actually nothing you need to add to your
manifest. If you use it as a [Git submodule][submodules], the checker
now proposes an update when a manifest or local source you use changes.
For example, if your app only uses one module from `shared-modules`,
changes to the other modules won't trigger an update for your app.

## Test every update before merging

If you've forgotten how to start another [test build][builds], we've
added that to the pull request as well. Just leave a comment with
`bot, build`. This won't rerun the checker or rebase the pull request.
If the bot suggests a reason for a failed build, check the lines it
cites in the build log.

Please use the link in the bot's comment to install the test build
and try your app before merging any update, even if you only updated
a dependency. Just because the app builds doesn't mean it still starts.

## What do you still update by hand?

Have a look at your Flatpak manifest. If you still update your app
or any of its dependencies by hand, [add `x-checker-data`][setup] to
those sources. The next time Flathub finds a new release, you'll get
a pull request to review.

[setup]: https://github.com/flathub-infra/flatpak-external-data-checker#changes-to-flatpak-manifests
[github]: https://github.com/flathub-infra/flatpak-external-data-checker#github-releases-checker
[forgejo]: https://github.com/flathub-infra/flatpak-external-data-checker#forgejo-releases-checker
[submodules]: https://github.com/flathub-infra/flatpak-external-data-checker#git-submodules
[lint]: https://github.com/flathub-infra/flatpak-external-data-checker#offline-linting
[kodi]: https://github.com/flathub/tv.kodi.Kodi/blob/master/.github/workflows/lint-checkers.yml
[groups]: https://github.com/flathub-infra/flatpak-external-data-checker#synchronized-update-groups
[telegram]: https://github.com/flathub/org.telegram.desktop/pull/1141
[notes]: https://github.com/telegramdesktop/tdesktop/releases/tag/v7.5.3
[comparison]: https://github.com/telegramdesktop/tdesktop/compare/v7.5.2...v7.5.3
[patches]: https://github.com/desktop-app/patches/compare/4f7bfe7f831859ab0d7e5955fda39acece29d783...9fe617ab53d7699e9f7d39c6f6f4104b1b48e50b
[builds]: /docs/for-app-authors/maintenance#test-builds
