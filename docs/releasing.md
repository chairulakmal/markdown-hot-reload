# Releasing

This document is the procedure for cutting an `mhr` release. The point that matters most: the snap is tested on a real desktop before the git tag is created, not after, because a snap can pass every automated check and still fail to open a window. Below: the channel and tag ladder, the order of operations from version bump through the crates.io and Snap Store publishes, why that order is a real fix for a real failure, the shortcut allowed for a patch release, and how to rebuild the snap when the Snap Store reports outdated Ubuntu packages.

- [Channel and tag ladder](#channel-and-tag-ladder)
- [Order of operations](#order-of-operations)
- [Why the snap is tested before the tag exists](#why-the-snap-is-tested-before-the-tag-exists)
- [Patch releases](#patch-releases)
- [Security rebuilds](#security-rebuilds)

## Channel and tag ladder

| Stage | Meaning | Snap channel | Git tag |
| --- | --- | --- | --- |
| alpha | Feature-incomplete or freshly landed, bugs expected | `edge` | `vX.Y.Z-alpha` |
| beta | Feature-complete, hunting bugs rather than missing features | `beta` (or `candidate`, for something this small) | `vX.Y.Z-beta` |
| stable | Safe to give to a user who knows nothing about the project | `stable` | `vX.Y.Z`, no suffix |

Always change the tag suffix and the snap channel together. The value of this ladder on a one-maintainer project is that a reader can predict one from the other without asking: a `-beta` tag sitting on `stable`, or a bare tag sitting on `edge`, breaks that.

`grade: stable` in `snap/snapcraft.yaml` is a hard requirement for the `candidate` and `stable` channels, not just a label; the Snap Store backend refuses a `devel`-graded snap on either one. With the grade already set to `stable`, promoting a channel is a plain `snapcraft release` call.

## Order of operations

**Prepare**

1. Bump the version in `Cargo.toml`, `Cargo.lock` and `snap/snapcraft.yaml` together, on a branch. The `release` workflow's tag-check step fails closed if `Cargo.toml` or `snap/snapcraft.yaml` disagrees with the tag, and the `cargo build --locked` step later in the same workflow fails if `Cargo.lock` was not bumped with them.
2. Bump `docs/index.html` on the same branch: the JSON-LD `softwareVersion`, the "is the current release" banner and its link to the release tag, and every `TAG=vX.Y.Z` example in the code blocks. Grep the file for the old version string and replace every hit. This page went stale twice while nothing checked it, so the same tag-check step now reads it too, and the rule it applies is that every version number on the page equals the tag. Two consequences: a partial bump fails the release instead of shipping, and a version number that names something other than `mhr` cannot be added to this page. A tag that carries a prerelease suffix skips the check, because the page describes the current stable release; `v0.1.0-alpha` and `v0.1.0-beta` are quoted on the page for that reason and are exempt.
3. Open a pull request, let CI pass, merge. Note the merge commit and its CI run.

**Get a snap onto `edge`**

snapcraft keeps the Store login in the desktop keyring. A session with no desktop login, such as SSH or a text console, has no unlocked keyring, so every Store command fails with "Failed to unlock the keyring". Log in to the desktop, which steps 8 to 11 need anyway. Or sign in without the keyring: run `snapcraft export-login <file>`, then `export SNAPCRAFT_STORE_CREDENTIALS=$(cat <file>)`, and check with `snapcraft whoami`. The file is a Store credential, and snapcraft writes it read-only, so delete it after step 16 with `chmod u+w <file> && shred -u <file>`, and unset the variable.

4. Check the Store queue is empty first, with `snapcraft revisions <snap>`. A revision held for manual review stops every later upload from finishing, so clear it before uploading rather than after.
5. Download the merge commit's snap artifact: `gh run download <run-id> -R chairulakmal/markdown-hot-reload -n markdown-hot-reload-snap`. Do not build it locally; the artifact is what CI actually produced, and that is the thing about to be tested and released.
6. Verify the artifact before uploading it, by unpacking it with `unsquashfs` and checking `meta/`: `version` and `grade` in `snap.yaml`, `confinement: strict`, no unexpected `slots:` block, and `Exec` plus `StartupWMClass` set correctly in `meta/gui/*.desktop`. This check is cheap, and it catches a stale or wrong build before it reaches the Store, where revisions are permanent.
7. `snapcraft upload --release=edge <file>.snap`. This step is deliberately manual: CI proves the snap builds, and a human decides when the Store's users see it. Do not wire `snapcraft upload` into CI.

**Test on a real desktop, one package at a time**

The snap and the deb install the same two desktop entries, and they are indistinguishable to the shell, so testing both packages installed at once proves nothing about either one.

8. Remove the deb if it is installed, with `sudo apt remove mhr`. Install or refresh the snap from `edge`. If the installed snap was sideloaded with `--dangerous`, run `sudo snap refresh --edge --amend <snap>` instead, because a sideloaded install carries no assertion the Store can match against a normal refresh.
9. Run `hash -r`, then open a file. A shell caches the path of a command it has already run, and installing or replacing a package does not clear that cache, so confirm which binary is actually running with `pgrep -af bin/mhr` before trusting anything on screen.
10. Look at three things: the window opens at all, the taskbar shows `mhr`'s own icon, and right-clicking a markdown file then choosing "Open With" launches it. This has to be a human looking at a screen; on Wayland, GNOME refuses to let any tool read back which window the shell matched to which icon.
11. Repeat for the deb, with the snap disabled: `sudo snap disable <snap>`, install the deb from `target/debian/`, `hash -r`, and check the same three things. Then `sudo snap enable <snap>`.

**Publish**

12. Tag `vX.Y.Z` (or `vX.Y.Z-alpha` / `-beta`), signed, and push it. This triggers the `release` workflow, which drafts a GitHub Release with the deb, the tarball and `SHA256SUMS` attached, and marks it a prerelease automatically for a hyphenated tag.
13. Check out a worktree at the tag, not the branch that produced it: `git worktree add --detach <path> vX.Y.Z`. A branch can carry commits the tag does not, and the next two steps have to be against exactly what the tag names. From `<path>`, run `.claude/skills/test-install/scripts/test-install.sh --cargo-install-path <path>`. This packages the worktree the way `cargo publish` would, applying `Cargo.toml`'s `exclude` list, and confirms the resulting binary actually opens a window under Xvfb before crates.io ever sees it. Do this before the next step, not after: a crates.io version can be yanked but never replaced or deleted, so a build that only fails for someone running `cargo install mhr` has to be caught here.
14. Publish to crates.io from the same worktree: `cargo publish --locked` from `<path>`, then `git worktree remove <path>`. The token needs the `publish-update` scope; the `publish-new` scope was only for creating the crate, at 0.1.0, and is not needed again. The crates.io listing page, README included, is a snapshot taken at publish time; nothing there updates again until the next `cargo publish`.
15. Review the GitHub Release draft, replace the generated notes with real ones, publish.
16. Promote the revision already sitting on `edge`, rather than uploading again: `snapcraft release <snap> <revision> stable`. This way the bits verified in step 10 are exactly the bits that get released.

## Why the snap is tested before the tag exists

A tag is a promise, and it should not be made until the thing it names has been seen working. Two failures shaped this project's checklist into that order.

**A green `snap` build job says the snap builds, not that it runs.** A confinement bug once passed CI, unpacked correctly, and carried the right version and grade, and still aborted before opening a window, because strict confinement refused a session-bus name the toolkit asked for. Nothing in the repository could have caught it: the deb, `cargo run`, `cargo test` and even `snapcraft expand-extensions` all run unconfined, so this whole class of bug stays invisible until the snap is actually installed on a desktop with a real session. So step 10 is not optional and not automatable.

**The deb and the snap need re-verifying together, whenever a change touches a string they both rely on.** `StartupWMClass`, the icon name and the binary name are matched by the desktop shell, not by the compiler, so changing any of them in one package silently invalidates the last verification of the other. Treat a change to a shared string as a reason to run steps 9 and 10 both, even if only one package's files changed.

## Patch releases

For a patch whose only user-visible change is a bug fix, it is reasonable to go straight from alpha to stable; reserve beta and `candidate` for a release that changes visible behavior enough to be worth field-testing first.

A patch may also sit on `edge` untagged while it is being verified. The rule above, that the tag suffix and the channel change together, is about published state, and a strict reading of it would mean tagging `vX.Y.Z-alpha`, bumping the version in three files for that tag, then bumping them again for the real one, which is extra work that helps no reader. So for a patch: upload the CI-built snap to `edge`, run the checks that need running, then tag and promote that same revision. `edge` is the channel that carries unfinished work by definition. Do not stretch this shortcut to a release that changes visible behavior.

## Security rebuilds

The Snap Store emails a notice when a published revision contains Ubuntu packages that have a newer security update. The snap bundles these packages at build time, and `snap/snapcraft.yaml` pins no versions, so the fix is a new build of the same code, not a code change.

1. Run CI by hand on `main`: `gh workflow run ci.yml --ref main`. A manual run has no base commit, so the `changes` job always lets `snap` build.
2. Download the artifact as in step 5, and check `primed-stage-packages` in `snap/manifest.yaml` inside it: each package the notice names must be at the fixed version or newer.
3. Follow steps 6 to 10 and step 16: verify, upload to `edge`, test on a desktop, promote to `stable`.

Keep the version and do not tag. The new revision carries the same version as the one it replaces, and the existing tag still describes the code. This holds only while `main` has no user-visible change since the last tag. If it has one, cut a normal release instead.
