# Herdr fork CI

## Legacy fork packages

- The fork's source-packaging mode keeps upstream usage reporting off. Give the app its own GitHub Releases address because `HERDR_RELEASES_URL` also redirects Core requests.
- The update version includes the CI run number. A Cargo version alone misses feature merges between upstream releases. Keep workflow run numbers increasing and use `fork-N` tags for this fork.
- Publish from the fork's default branch after both native builds pass. Upload and verify the two archives, the disk image, and their metadata while the Release is a draft. An older run or a commit the branch has passed must not replace Latest.
- Build `Herdr.dmg` from the same Mac app bundle as the update archive. Fork CI uses `scripts/mac-dmg --local` for drag-and-drop installation. Developer ID signing and Apple notarization are the separate steps that let Gatekeeper verify a downloaded copy.
- Fork App builds use the separate Core fork's Releases and its `+fork.xuhuanhello.N` build identity. Verify the archived executable and the connected daemon. A Core from another channel may already own the session even when the correct executable is installed.

## Standard versions and installation

- App and Core checks use their configured GitHub Release manifests and the upstream version comparison. Build numbers remain in App release tags. A newer Cargo version is what triggers an update.
- The App uses Core's standard installer. Check the installed CLI and the running Core when migrating the legacy packages. The standard SSH entry on macOS is `~/.local/bin/herdr-core`.
- Install both replacement packages once to migrate versions that carried the legacy build suffix. The standard Core restart keeps running terminals.

## Mac release signing

- Set the same Actions secrets in each fork's `release` environment, restricted to the default branch. Use `APPLE_CERTIFICATE_P12` for the base64-encoded Developer ID Application export including the private key, and `APPLE_CERTIFICATE_PASSWORD` for its password. Use `APPLE_API_KEY` for the App Store Connect team key's .p8 contents, plus `APPLE_API_KEY_ID` and `APPLE_API_ISSUER`.
- The Mac release signs and notarizes the DMG, then staples the matching app ticket before repacking the update archive. Keep the signing team and bundle identity `dev.herdr.app` across releases so macOS can recognize updates.
- Use the same `APPLE_TEAM_ID` in both release environments. The DMG and updater archive contain `Herdr.app` with its existing executable and bundle identifier. The first signed DMG replaces the app at its existing path.

## Terminal backports in 0.1.20

- For `terminal.send_key`, verify that a named Alt stroke reaches the terminal as Alt on macOS and that physical Option still follows the user's setting. Keep the commands, mod declarations and agent help together.
- The terminal search layout tests need GPUI debug selectors. Use the normal test profile, or set `profile.release.package.gpui-pre.debug-assertions=true` for focused release-profile tests.
- Two 0.1.20 pushes reached `master` without generating an Actions run. If the release run is missing for the exact default-branch commit, use `gh workflow run fork-build.yml --ref master -f publish_release=true`. This uses the same signing environment and asset checks as a release push.
