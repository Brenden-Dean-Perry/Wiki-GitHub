# GitHub Releases

A GitHub Release packages a version of your repository for people to discover and download. A release is associated with a Git tag, which marks a specific commit in your repository's history.

<u>Important takeaway:</u> A release can also include the compiled binaries or other assets you want to distribute. This enables users to download ready-to-use applications or libraries. 

## Before creating a release

1. Make sure the changes you want to publish have been merged into the intended branch.
2. Choose a version number and tag name. A common convention is `vMAJOR.MINOR.PATCH`, such as `v1.4.0`:
   - **Major**: incompatible changes.
   - **Minor**: new, backward-compatible functionality.
   - **Patch**: backward-compatible fixes.
3. Prepare release notes describing the important changes, fixes, and any upgrade considerations.
4. If the release includes downloadable files, build and verify them before uploading.

## Create a release on GitHub

1. Open the repository on GitHub and select **Releases**. If it is not shown in the repository navigation, open **Code** and select **Releases** from the sidebar.
2. Select **Draft a new release**.
3. Choose an existing tag or enter a new tag name, such as `v1.4.0`. If creating a tag, select the target branch or commit.
4. Enter a release title, usually the version number, and add release notes. **Generate release notes** can create a starting point from merged pull requests and contributors; review and edit the result before publishing.
5. Optionally attach build outputs or other files in the release assets area. Do not upload secrets, signing keys, or other private files.
6. Select **Set as a pre-release** for a preview, beta, or release candidate. Keep it unchecked for a general stable release. You can also save the release as a draft if it is not ready to publish.
7. Select **Publish release** when the tag, notes, and assets are ready.

## Create and push a tag with Git

You can create an annotated tag locally and push it before drafting the release on GitHub:

```bash
git switch main
git pull
git tag -a v1.4.0 -m "Release v1.4.0"
git push origin v1.4.0
```

Replace `main` with the branch containing the release, and use your actual version. The tag points to the commit checked out when you run `git tag`. After pushing it, draft a release on GitHub and select the tag. If you prefer, GitHub can create the tag when you draft a release.

Check your tags with `git tag --list` and inspect a tag with `git show v1.4.0`. Published tags are references to specific commits; avoid moving or reusing a published version tag. If you must correct a release, update its notes or assets where possible, or publish a new version.

## Release notes and assets

Keep notes focused on what users need to know. Group changes into headings such as **Features**, **Fixes**, and **Breaking changes**, and link to relevant pull requests or issues when useful. Clearly call out required configuration changes or migration steps.

Release assets are optional downloadable files, such as compiled binaries or packages. Build them from the tagged source, verify that they are the intended files, and use clear filenames. GitHub also provides source archives for the tagged commit automatically; these are not the same as custom build artifacts.

## Updating a release

Open the release and choose **Edit** to correct its title, notes, or assets. An existing tag can be selected for another release, but a version should identify one release and one source commit. For follow-up changes, create a new tag and version rather than silently replacing the content associated with a published version.
