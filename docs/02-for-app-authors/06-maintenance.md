# Maintenance

This is a guide on how to maintain an application once it is published
on Flathub. Some familiarity with Git, GitHub and Flatpak is required
to maintain an application.

## Requirements and expectations

_A **maintainer** refers to anyone responsible for maintaining an
application, extension, runtime, or baseapp published on Flathub._

### Understanding limits

Developing and maintaining software can be demanding, and maintainers
may at times face time constraints, burnout, or shifting priorities. In
such cases, they may consider appointing co-maintainers, delegating
responsibilities, or [reaching out to Flathub admins](/docs/for-app-authors/maintenance#getting-help)
for help. Maintainers should also avoid submitting or maintaining more
applications than they can reasonably manage within their capacity.

### Requirements

- Adhere to and comply with the Flathub policies (for example, the
  [requirements](/docs/for-app-authors/requirements)) that were in
  effect at the time their submission was accepted.

### Expectations

None of the expectations outlined below are strict requirements. They
represent best practices intended to support long-term sustainability
and provide a smooth, frictionless experience for everyone. However,
persistent or repeated disregard for these expectations may
influence submission reviews and, in some cases, lead to action being
taken. For example, prolonged absence or an unmaintained state may
result in pull requests being merged or the application being marked
end-of-life (EOL) by a Flathub admin or trusted maintainer.

Current and prospective maintainers on Flathub are expected to:

- Be familiar with Git, GitHub, Flatpak, and `flatpak-builder`.

- Be able to build the application and its dependencies offline using
  `flatpak-builder`.

- Understand the Flathub repository layout and branch structure as
  discussed below.

- Follow the established [update workflow](/docs/for-app-authors/maintenance#creating-updates)
  which involves submitting updates and other changes via pull requests,
  and merging them only after successful builds and appropriate testing.

- Test the builds produced in pull requests before merging the pull
  request.

- Keep the runtime up to date where feasible, and avoid
  relying on end-of-life (EOL) runtimes in accordance with the
  [runtime support policies](/docs/for-app-authors/runtimes#currently-hosted-runtimes).

- Keep their submission in a functional, well-maintained state and
  be responsive to issues and pull requests.

- Be aware of Flathub policy changes and adapt to them when notified
  or requested.

- Mark the application as [end-of-life (EOL)](/docs/for-app-authors/maintenance#end-of-life)
  if development has ceased or the application is no longer functional.

- Understand that Flathub is largely run and managed by volunteers in
  their free time, and that much of the infrastructure is generously
  donated. Abuse of these resources should be avoided, and there should
  be no expectation of prioritized support or work.

- Stay engaged with the Flathub community through available channels,
  including the [Flathub blog](https://docs.flathub.org/blog) and the
  [Flathub Matrix channel](https://matrix.to/#/#flathub:matrix.org).

## The repository

The `master` branch of the git repository stores the primary version of
the application that is served in the [Flathub stable repository](https://flathub.org/setup)
and corresponds to the `stable` Flatpak ref branch.

The `beta` git branch can store a secondary version that is served in
the [Flathub beta repository](/docs/for-users/installation#flathub-beta-repository)
and corresponds to the `beta` Flatpak ref branch.

Beta builds are not intended to be permanent and should be migrated to
the stable repository after a reasonable period, otherwise, inactive
builds may be subject to automatic cleanup.

Applications must only use either `master` or `beta` git branches and the
corresponding `stable` and `beta` Flatpak ref branches respectively. No
other git or ref branches are allowed for applications.

Branches named `branch/*` are reserved specifically for BaseApps and
Extensions and must not be used by anyone else. If a build is triggered
from the `branch/foobar` git branch of the Flathub GitHub repo, the
corresponding Flatpak ref branch will be set to `foobar`. Extensions
and baseapps are also allowed to set a custom Flatpak ref branch in the
manifest via the `branch` key.

All of those branches along with `main`, `stable`, `beta/*` and `stable/*`
are automatically _protected_ which means that you can only merge pull
requests and not push directly to them or delete the branches.

Other git branch names are free to use.

## Creating updates

Flathub builds and publishes app updates after a change is made to an
app's manifest.

Updating an application on Flathub (unless it is a direct-upload) is
done by submitting a pull request to the application repository on
GitHub.

Once the pull request is submitted, a [test build](/docs/for-app-authors/maintenance#test-builds)
will be triggered against it and once that is successful a comment
with a link to install the test build will be posted.

The maintainers should install the test build and see if it is
working and meets expectations.

Once it is ready maintainers can merge the pull request which will
automatically create an [official build](/docs/for-app-authors/maintenance#official-builds).

The official build, if successful, will be directly published to
Flathub. The exact time to publish can vary depending on the publish
queue.

## Automating updates

Flathub runs a global [External Data Checker action](https://github.com/flathub-infra/flatpak-external-data-checker/)
for all repositories in the GitHub organisation every two hours. This
works only for the default branch of the GitHub repository.

If the manifest has `x-checker-data` defined for sources and they
have an update, the action will submit a PR with the update which
can be similarly tested and merged by maintainers as explained above.

### Automatically merging updates

:::danger
Automatically merging PRs ensures each update builds, but does not
guarantee the app will launch correctly. It is highly recommended to
avoid automatically merging updates to ensure each build that is going
to be published is tested by the maintainer.
:::

:::important
Automatically merging PRs or having a high volume of updates
significantly puts strain on Flathub infrastructure, so it is
restricted and granted only when necessary. Please see the
[requirements and process](/docs/for-app-authors/maintenance#automerge-request)
below.
:::

Automerge can be done by enabling [GitHub automerge](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request) or adding `"automerge-flathubbot-prs": true` true to `flathub.json`.

```json title="flathub.json"
{
  "automerge-flathubbot-prs": true
}
```

The former can be paired with a custom GitHub action to automatically
merge PRs or can be used by a maintainer to set a PR to automatically
merge manually once CI passes. The benefit is the maintainer does not
need to wait and be around for CI status to pass.

The latter, delegates the automerge to the global External
data checker action and the PR will be automatically merged in the
next run of the action (which is usually every 1-2 hours).

`automerge-flathubbot-prs` requires a [linter exception](/docs/for-app-authors/linter#exceptions)
for `flathub-json-automerge-enabled`.

### Automerge request

Both GitHub automerge and `automerge-flathubbot-prs` is only granted
if the volume of updates is not execissive and/or the application in
question is [verified](/docs/for-app-authors/verification).
The only exception granted here is if an application is using a
rotating [extra-data source](https://docs.flatpak.org/en/latest/module-sources.html#extra-data).

Please open an issue in the [flathub repository](https://github.com/flathub/flathub/issues)
if GitHub automerge is needed and please open an [linter exception](/docs/for-app-authors/linter#exceptions)
for `flathub-json-automerge-enabled` if `automerge-flathubbot-prs` is
needed.

### Custom workflows

Maintainers can also use custom GitHub workflows to create update pull
requests for their application. Some exaples are given below.

Please ensure that custom workflows are restricted to reasonable
intervals for example once a week and not hourly or daily.

If using a custom workflow, please ensure to opt-out of the global
External data checker action.

```json title="flathub.json"
{
  "disable-external-data-checker": true
}
```

#### Custom workflow to run external-data-checker on multiple branches

```yaml title=".github/workflows/update.yaml"

name: Check for updates
on:
  schedule:
    - cron: '0 14 * * 1' # Run once a week, on Monday, at 14:00
  workflow_dispatch: {}
jobs:
  flatpak-external-data-checker:
    runs-on: ubuntu-latest
    if: github.repository_owner == 'flathub'
    strategy:
      matrix:
        branch: [ branch/23.08, branch/24.08, beta ]
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ matrix.branch }}
      - uses: docker://ghcr.io/flathub/flatpak-external-data-checker:latest
        env:
          GIT_AUTHOR_NAME: Flatpak External Data Checker
          GIT_COMMITTER_NAME: Flatpak External Data Checker
          GIT_AUTHOR_EMAIL: 41898282+github-actions[bot]@users.noreply.github.com
          GIT_COMMITTER_EMAIL: 41898282+github-actions[bot]@users.noreply.github.com
          EMAIL: 41898282+github-actions[bot]@users.noreply.github.com
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        with:
          args: --update --never-fork <MANIFEST FILENAME>
```

#### Custom workflow with custom update script and setting GitHub automerge

```yaml title=".github/workflows/update.yaml"
name: Check for updates

on:
  schedule:
    - cron: '0 5 * * 0'
  workflow_dispatch: {}

jobs:
  flatpak-external-data-checker:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: write
      pull-requests: write

    if: github.repository_owner == 'flathub'

    strategy:
      matrix:
        branch:
          - branch/24.08
          - branch/25.08

    steps:
      # actions/checkout v4.2.2
      - uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683
        with:
          ref: ${{ matrix.branch }}

      - uses: docker://ghcr.io/flathub-infra/flatpak-external-data-checker:latest@sha256:ea7b3bf6c05ff4536b5450a1ef451d157be544b95fb6abf56a32a80da4819526
        with:
          args: --update --edit-only com.example.bar.yml

      - name: Custom update script
        run: |
          python .github/scripts/update.py

      - name: Create pull request
        if: ${{ success() }}
        id: create-pr
        # peter-evans/create-pull-request v7.0.8
        uses: peter-evans/create-pull-request@271a8d0340265f705b14b6d32b9829c1cb33d45e
        with:
          branch-suffix: random
          commit-message: Update modules
          title: Update modules
          body: Update modules
          delete-branch: true
          sign-commits: true
          committer: github-actions[bot] <41898282+github-actions[bot]@users.noreply.github.com>
          author: github-actions[bot] <41898282+github-actions[bot]@users.noreply.github.com>

      - name: Pause for a while
        if: ${{ steps.create-pr.outputs.pull-request-number }}
        run: sleep 180

      - name: Set auto-merge
        if: ${{ steps.create-pr.outputs.pull-request-number }}
        run: gh pr merge --merge --auto ${{ steps.create-pr.outputs.pull-request-number }}
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          GH_REPO: ${{ github.repository }}
```

#### Custom triggered from an external repository

A custom workflow in the Flathub GitHub repository can be triggered
from an external repository too. Moreover PRs can be sent from
an external repository to the Flathub repository. In both cases
the GitHub token used must have `write` access to both the Flathub
repository and the external repository. The maintainer can use their
personal token for this.

This is useful to create a Flathub update PR immediately on upstream
tag creation etc.

```
- name: Trigger workflow in flathub-infra/actions-images
# 4.0.1
uses: peter-evans/repository-dispatch@28959ce8df70de7be546dd1250a005dd32156697
with:
  repository: flathub/com.example.foo
  event-type: trigger-workflow
  token: ${{ secrets.TRIGGER_WORKFLOW_TOKEN }}
```

The above will trigger a workflow from an external repository in to the
Flathub repository which has `trigger-workflow` dispatch event defined.

```yaml
on:
  repository_dispatch:
    types: [trigger-workflow]
```

Similarly, `peter-evans/create-pull-request` can be used to send a PR
from an external repo to the Flathub repository with an update.

## Creating new git branches for publishing

The process is described below.

### Creating the beta branch

:::important
Please make a pull request first targeting the current default git
branch before creating or pushing the `beta` git branch.
:::

First, create a pull request targeting the current default git branch
(usually `master`) with the changes that will be merged to the future
`beta` git branch.

Say, for example the PR branch is `my-pr-branch`.

```sh
git checkout -b my-pr-branch master

# git add, git commit, git push
# Open PR
```

Once the build is successful, create the `beta` branch locally using
`git` from the previous parent branch (usually `master`):

```sh
git checkout -b beta master
```

Now merge the changes from the PR branch to the newly created `beta`
branch:

```sh
git merge my-pr-branch
```

Finally, push the `beta` branch and it will trigger an official build.

```sh
git push
```

Once pushed, the branch protections on the `beta` branch will be active
and any future change to this branch will have to go through the usual
pull request workflow.

### Creating new branches for extensions or baseapps

:::important
Please make a pull request first targeting the current default git
branch before creating or pushing the new git branch.
:::

Extensions or baseapps having multiple branches, for example
`branch/22.08, branch/23.08, branch/24.08`, should follow the same
process as above.

First, create a pull request targeting the current default git branch
(say `branch/24.08`) with the changes that will be merged to the future
`branch/25.08` git branch.

Say, for example the PR branch is `my-pr-branch`.

```sh
git checkout -b my-pr-branch branch/24.08

# git add, git commit, git push
# Open PR
```

Once the build is successful, create the `branch/25.08` branch locally
using `git` from the previous parent branch, in this case it is
`branch/24.08`:

```sh
git checkout -b branch/25.08 branch/24.08
```

Now merge the changes from the PR branch to the newly created
`branch/25.08` branch:

```sh
git merge my-pr-branch
```

Finally, push the `branch/25.08` branch and it will trigger an
official build.

```sh
git push
```

Once pushed, the branch protections on this branch will be active and
any future change to this branch will have to go through the usual pull
request workflow.

## Test builds

A _test_ build will be started on every push to a pull request and if
it is successful the bot will post a link to a Flatpak bundle generated
from the PR contents. This is a temporary build that will be active for
a few days and can be used to test changes made in the PR. Once testing
is done, it should be uninstalled via `flatpak remove` (the ref ending
in `/test`). In some cases it is best to install and use it separately
so that the actual stable installation remains unaffected.

Test builds can also be manually started by commenting `bot, build` in
the pull request.

If a build fails, the bot may post an automated diagnosis of the build
log. See [Disabling LLM build diagnosis](#disabling-llm-build-diagnosis)
to turn it off.

## Permission review on pull requests

Flathub assesses the permissions of the built pull request candidate.
The result is reported as `flathub/permissions`, separately from the
`flathub/build` result.

When a pull request changes permissions, explain why the application
needs the exact access in the pull request. The bot posts the permission
diff and any moderator rationale on the pull request.

Approval from a GitHub code review does not approve permissions.
Flathub moderators make permission decisions through Flathub.

## App translation pull requests

Contributors use [App Translations](https://flathub.org/app-translations)
to translate the AppStream metadata for your application's Flathub
listing. These translations do not affect the application's user
interface.

Flathub opens a pull request with the translations. Contributors may
edit the translations while the pull request is open. Review the latest
changes before merging.

* Merge the pull request to include the translations in the next build.
* Close the pull request without merging to decline the submission.
  Flathub will not automatically resubmit it, but may open a new pull
  request for future contributions.

To stop receiving translation pull requests, see
[Opting out of app translations](#opting-out-of-app-translations).

## Official builds

An _official_ build will be started on every merge or push to the
protected branches of the repository. If successful, the official build
will get published usually within 1-2 hours unless it is held in
[moderation](#build-moderation).

If an official build fails, an issue will be opened in the GitHub
repository of the application by an automated account and Flathub admins
will be also be automatically notified so that they can restart or
create a new build. The maintainer can also communicate via that issue.

If no issue was opened or there was some other issue, please ask the
Flathub admins to restart it by [opening an issue](https://github.com/flathub/flathub/issues)
or via [Matrix](https://matrix.to/#/#flathub:matrix.org).

## Large builds

Most builds are done on GitHub actions using the GitHub hosted runners
or external medium capacity runners. The total execution time of the CI
and memory/CPU resources are limited in these cases.

Apps that exhaust any of these limits will fail to build and needs to be
sparingly redirected to external runners. Please [open an issue](https://github.com/flathub/flathub/issues)
if you are the maintainer of such an app.

Once the app is redirected to external runners, any further
[test builds](#test-builds) need to be manually started by commenting
`bot, build`.

## Building locally

To reproduce the build tooling and environment used by Flathub for test
and official builds, use the `org.flatpak.Builder` package to build the
app. The steps are mentioned in detail in the [submission documentation](/docs/for-app-authors/submission#build-and-install).

## Build moderation

An _official build_ can be held for moderation if its
[permissions](/docs/for-app-authors/requirements#permissions) still need
approval or critical [Appstream fields](/docs/for-app-authors/metainfo-guidelines/)
change value.

Moderators will manually review a held build and can approve or reject
it or ask for more information.

If it is rejected [flathubbot](https://github.com/flathubbot) will open
an issue in the app repository with a comment from the moderator. The
maintainer of the app is supposed to reply to that and answer any queries
or fix the issues mentioned.

If it is approved it will get automatically published without the
any publish delay.

If the maintainer logged in to the website once, they will get emails
whenever a build is held for moderation or rejected/approved.

## Quality Review

Flathub has several [quality guidelines](/docs/for-app-authors/metainfo-guidelines/quality-guidelines)
which applications can choose to follow if desired.

### Benefits of passing quality checks

Passing the quality checks enhances an application's visibility
on the Flathub homepage. Applications that meet _all_ the checks can be
featured prominently on the weekly banner and "App of the Day"
highlights on a rotational basis. The more guidelines an application
meets, the higher its chances of being featured in the trending section
of flathub.org. Additionally, some Linux distributions and software
centres may use the list of approved apps to curate their own featured
selections.

These benefits may evolve as we explore new ways for enhanced curation
and promotion.

Once an application is published, quality moderators will do a review
of the application's metadata and will mark the checks as passing or
failed. Some of the checks are automated while some are manual.

The maintainer of the application can view the status of the quality
checks by going to `https://flathub.org/apps/your.app.id` and clicking
the "Details" button.

Once a build fixing the quality issues is published, they can request
a re-review by pressing the "Request Review" button.

Feel free to [ask for help](https://github.com/flathub/flathub/issues/new?assignees=&labels=&projects=&template=1-quality-mod.md&title=Quality+guideline+problems+for+%3Capp+name%3E)
regarding the quality checks.

## `flathub.json`

You can create a file called `flathub.json` to control various
parameters of the build infrastructure. The `flathub.json` file should
reside in the toplevel root, next to the Flatpak manifest.

### Limiting the set of architectures to build on

Flathub has builders for `x86_64`, and `aarch64` as current runtimes
(based on Freedesktop.org SDK 20.08 or later) only support `x86_64` and
`aarch64`. By default all applications build on all these. If your
application does not work on some architectures, you can configure it
to skip or build certain architectures.

#### Don’t build on `aarch64`

```json title="flathub.json"
{
  "skip-arches": ["aarch64"]
}
```

#### Only build on `x86_64`

```json title="flathub.json"
{
  "only-arches": ["x86_64"]
}
```

If you build for both `x86_64` and `aarch64` you do not need a
`flathub.json` file. There will be no new architecture add or removed
on current runtimes, which mean that if that situation ever occurred, it
would only happen when changing the runtime version in your package.

:::warning
Dropping the build for an architecture that already had a version published,
will cause it to remain stuck on that version indefinitely. Please
[open an issue](https://github.com/flathub/flathub/issues/new) and
ask for removal of that architecture.
:::

### Disabling LLM build diagnosis

When a build fails, a language model analyses the build log and the bot
posts its diagnosis on the pull request or the build failure issue. To
turn this off, add:

```json title="flathub.json"
{
  "disable-llm-diagnosis": true
}
```

The build logs are then not sent to the language model. The setting is
read from the commit being built, so it applies per branch.

### Opting out of app translations

App translations are enabled by default. To disable them for the entire
build recipe, including bundled extensions, add:

```json title="flathub.json"
{
  "metainfo-translations": false
}
```

Flathub removes the application and its bundled extensions from the
translation queue. It stops accepting edits and opening translation
pull requests. Existing pull requests remain open without further
updates.

Flathub keeps pending translations. To re-enable contributions, remove
the `metainfo-translations` key. This does not automatically publish
pending translations.

## End of life

:::note
Extensions or BaseApps do not need to be EOL or EOL Rebased.
:::

There may come a point where an application is no longer maintained. In
order to inform users at update or install time that it will no longer
get updates, create a `flathub.json` file in manifest root with the
contents below.

Then open a pull request in the Flathub repository of the application and
once the build on the pull request is successful, merge it. If the
application exists on `beta` branch too, the same process needs
to be followed there as well.

```json title="flathub.json"
{
  "end-of-life": "This application is no longer maintained."
}
```

EOL-ing will remove the listing of the application from the
[Flathub website](https://flathub.org/).

## End of life Rebase

:::note
End of life Rebase PR must be merged once the application under the new
ID is published.
:::

If the application has been [renamed](#renaming-the-flatpak-id),
and you wish users to migrate to the new ID, create a `flathub.json`
file in manifest root with the contents below.

Then open a pull request in the Flathub repository of the application and
once the build on the pull request is successful, merge it. If the
application exists on `beta` branch too, the same process needs
to be followed there as well.

Flatpak will prompt the user when updating or installing whether they
want to migrate to the new ID. Any data managed by Flatpak will also
be migrated automatically on entering yes.

```json title="flathub.json"
{
  "end-of-life": "The application has been renamed to the.new.appid.",
  "end-of-life-rebase": "the.new.appid"
}
```

Note, that it is not possible to EOL rebase from one branch to a
different branch, for example, from `beta` to `stable`. The appid
used in `end-of-life-rebase` must also be available in the same Flatpak
remote.

In case you want to step down as a maintainer but wish someone to take
over maintenance, you can ask in the [tracker issue](https://github.com/flathub/flathub/issues/3693).

## EOL policy

### EOL criteria

An application on Flathub can be marked as End-of-Life under the
following conditions:

1. **Upstream development has formally ceased**: This is valid when
  upstream has formally announced EOL, archived their git repository
  or removed upstream sources etc.

2. **Upstream development appears abandoned**: This is valid when
  upstream has not formally announced EOL, but there has been no signs
  of activity or development for at least 2 years.

3. **Flatpak is unmaintained or abandoned**: This is valid when the
   Flatpak on Flathub has no maintainers at all or there has been
   no signs of maintenance activity for at least 2 years.

4. **Persistently behind runtime updates**: This is valid when the
   Flatpak on Flathub is persistently behind at least 3 runtime
   updates without no explanation being provided by the maintainers.

   If a proper explanation is provided and there is an interest to
   migrate to newer runtimes in the future, this crtieria will not be
   applicable.

5. **Persistent critical functionality issues**: This is valid when the
   Flatpak on Flathub has major functionality or usability issues that
   render it unusable or significantly impairs its basic
   functionality, or when it generates a large number of user
   complaints and there is no maintainer available to respond to or
   resolve these issues within a reasonable timeframe.

6. **Failure to comply with Flathub ToS or inclusion policy**: This is
   valid when the Flatpak on Flathub through an update or change after
   acceptance is found to be violating [Flathub ToS](https://flathub.org/terms-and-conditions)
   or [inclusion policy](/docs/for-app-authors/requirements#inclusion-policy)
   which was present at the time it was accepted.

### EOL process

Except the first and the last case above, before marking a Flatpak as
EOL, the following process should be followed:

* Reasonable attempts should be made to contact the current Flatpak
  maintainers and, where possible or applicable, the upstream project.

  This process may be used to confirm the upstream EOL status,
  determine whether either the upstream project or Flatpak package is
  still actively maintained, offer assistance to maintainers, or remind
  them about unresolved critical issues and pending runtime updates.

* A notice period of one month should be provided to allow upstream
  maintainers or Flatpak maintainers or contributors to respond. This
  should preferably be done through issues to keep a record but if it is not
  possible any other contact methods can be
  used.

* If no response is received within the notice period or there is no one
  to maintain or solve the issues, the application can be
  [marked as EOL](/docs/for-app-authors/maintenance#end-of-life).

  After the Flatpak is EOL the corresponding GitHub repository
  will be archived. In case of BaseApps, extensions or runtimes, the
  repo can be directly marked as archived and there is no need to mark
  it as EOL.

In case a Flatpak on Flathub was found to be in violation of
Flathub ToS or the inclusion policy that were present at the time it
was accepted, a similar notice as above will be served to the
maintainers asking them to resolve the issue within the stipulated
time. If the issue is not resolved within that time, it will be
marked as EOL and the repository archived to delist it.

If the violation is of high severity such as legal issues or malicious
activities, the Flatpak can be immediately EOL-ed and the notice may be
served later.

If the issues are fixed later, the EOL will be removed
[on request](https://github.com/flathub/flathub/issues) from the
maintainer.

### Preventing EOL

The Flatpak should not be marked as EOL if an individual volunteers to
assume maintenance responsibilities and commits to performing the
necessary updates. If they do not have access to the repo, they can
be [given maintainer access](/docs/for-app-authors/maintenance#maintainer-access-to-flathub-application-repository)
after verification.

### Reversing EOL status

EOL status can be reversed if:

* A new maintainer volunteers to take over maintenance of the Flatpak

* Upstream development and Flatpak maintainance resumes.

### EOL policy notes

* If the Flatpak appears unmaintained and is generating a large number
  of PRs with no human activity on them, certain workflows can be
  disabled.

* If a Flatpak is eligible to be marked as EOL but there is interest in
  continuing to maintain it, it should not be marked as EOL or have its
  GitHub repository archived. Instead, an appropriate indication of its
  maintenance status may be displayed on the Flathub website to
  inform users of the situation.

## Download statistics

Flathub publishes download statistics for every app and runtime. The raw
JSON files are available at [flathub.org/stats](https://flathub.org/stats/).
This is also the basis for the data shown on flathub.org.

A new app needs to collect data for a certain period before the
'Statistics' tab becomes available on the app details page. These stats
are merged when an app is [EOL rebased](#end-of-life-rebase).

Additionally there are some community members that generously provide
frontends to interpret the data and make it more useful for app developers
at [https://ahayzen.com/direct/flathub.html](https://ahayzen.com/direct/flathub.html)
and [https://klausenbusk.github.io/flathub-stats/](https://klausenbusk.github.io/flathub-stats/).

## Maintainer access to Flathub application repository

This section applies to application repositories hosted in the
[Flathub](https://github.com/flathub) organisation on GitHub.

### Default access

The GitHub account [submitting](/docs/for-app-authors/submission#submission-pr)
the application to Flathub along with any upstream developers of the
application (if mentioned by the submitter or at reviewer's discretion)
will be given access to the application repository once created. In case
the application belongs to a well-known vendor like KDE or GNOME or
Endless, their respective [GitHub team on Flathub](https://github.com/orgs/flathub/teams/)
will also be given access.

### Requesting access

If an existing maintainer of the Flatpak, a trusted member/contributor,
or an upstream developer/author of the application wants to request
access for themselves or others, they should [open an issue on GitHub](https://github.com/flathub/flathub/issues/new).

In case an application becomes unmaintained (and/or the current
maintainer(s) unreachable) for a prolonged period of time and someone
wants to volunteer to start maintaining it, they should also
[open an issue on GitHub](https://github.com/flathub/flathub/issues/new).
In this case having some prior contributions either to the upstream
application in question or to Flatpak/Flathub ecosystem is necessary.

### Removing access

If an existing maintainer wishes to step down, adjust access
(for themselves or others), or if the upstream project wants to take
over as the sole maintainer(s), they should also
[open an issue on GitHub](https://github.com/flathub/flathub/issues/new).

### Note

A visible history of contribution or other proof of affiliation may be
requested in order to verify the access request.

Any such requests will be judged on a case-by-case basis and requests
from upstream authors/developers to the application in question will
generally be preferred.

Requests can be granted or denied at the discretion of the Flathub
admins.

## Renaming the Flatpak ID

If at any point, the ID needs to be renamed, the application first needs
to be [resubmitted](/docs/for-app-authors/submission) with the new ID.

The old ID must be added to the `provides` and `replaces` tags of the new
[Metainfo file](/docs/for-app-authors/metainfo-guidelines/#renaming-id-tag).

After the submission is merged and the application is _published_ under
the new ID, the old application should be [EOL rebased](#end-of-life-rebase)
to the new ID so that users can transition smoothly.

Note that, such a transition might be confusing to users. So the decision
to change IDs must be carefully planned and done in moderation.

## Non-maintainer actions

The primary collaborators on repositories in the Flathub GitHub
organisation are the maintainers of the corresponding Flatpak.
However, Flathub administrators may occasionally perform repository
maintenance on their behalf, including merging pull requests,
applying routine changes, or carrying out administrative tasks such
as appointing new maintainers upon request. Admins will attempt to
contact the primary maintainers before performing such actions in most
cases.

## Getting Help

If anything is not working or there is some behaviour you don’t
understand, come to the [Matrix channel](https://matrix.to/#/#flatpak:matrix.org).
