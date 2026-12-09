# Musi TV

Musi TV is a music app for Amazon Fire TV and Android TV. It has a black and purple
TV interface, a large Now Playing screen, a queue, favorites, playlists, history and a
backup and transfer screen.

This repository holds the app source in `MusiTV.zip`. The GitHub Actions workflow in
`.github/workflows/build.yml` extracts the source, builds the APK and publishes a
GitHub release. You do not need Android Studio.

## Repository files

Keep these three items at the top level of the repository:

```
MusiTV.zip
README.md
.github/workflows/build.yml
```

Upload the contents of the `github-upload` folder. Do not put the `github-upload` folder
itself in the repository.

- `MusiTV.zip` contains the Android project. Do not rename it.
- `.github/workflows/build.yml` builds the APK.
- `README.md` is this file.

## Build the APK on GitHub

1. Create a public GitHub repository.
2. Upload the three items above. Keep the `.github/workflows/build.yml` path.
3. Wait until all three files are in the repository.
4. Open the repository, then **Actions** → **Build Musi TV APK**.
5. Click **Run workflow**, then **Run workflow** again to confirm.
6. Wait for the green check. A push that adds or changes `MusiTV.zip` also starts the build.
7. The workflow publishes a release named **Musi TV 1.0** with the tag `v1`.

The APK is attached to that release as `MusiTV.apk`. The APK uses the Android debug
signature. It is for sideloading, not for Google Play.

If an automatic run starts before `MusiTV.zip` is in the repository, it fails. Ignore
that run and click **Run workflow** after all three files are uploaded.

## Download link for the Fire TV

Use this link in the Downloader app:

```
https://github.com/ValorsHub/MusiTV/releases/download/v1/MusiTV.apk
```

If your repository has a different owner or name, replace `ValorsHub/MusiTV`.

This link stays the same after later builds. A new run replaces the APK on the same
release. The workflow also creates this "latest" link:

```
https://github.com/ValorsHub/MusiTV/releases/latest/download/MusiTV.apk
```

The repository must be public. The release and its APK are public too.

## Install with Downloader

1. On the Fire TV, open **Downloader**.
2. Enter the direct link above.
3. Download the APK.
4. Press **Install**.
5. If Fire TV asks, allow Downloader to install unknown apps.
6. Open Musi TV from **Your Apps & Channels**.

The app needs Fire OS 6 (Android 7.1) or newer.

If Musi TV is already installed, uninstall it first. GitHub builds can use a different
debug signing key, so Android will not update over an older copy. Uninstalling also
removes the app data. In the old app, use **More** → **Backup & Transfer** → **Export
backup file** first if you want to keep your library.

## Add your YouTube API key

The APK does not contain an API key unless you add a repository secret.

1. Go to `https://console.cloud.google.com/apis/credentials`.
2. Create or open a project.
3. Enable **YouTube Data API v3**.
4. Create an **API key** and copy it.
5. On the Fire TV, open **More** → **Settings** → **YouTube API key**.
6. Paste the key and save it.

The Android package name is `tv.musi.app`.

Optional: add a repository secret named `YOUTUBE_API_KEY` before you run the workflow.
The build then puts the key in the APK. Do not use this with a public APK unless you
accept that the key can be extracted.

The app sends the Android package and certificate headers, so a key restricted to
Android apps works. For the GitHub-built APK, the debug signing certificate can change
on each runner. For a personal key, either leave the SHA-1 restriction off or build
with your own keystore.

## If something fails

If GitHub blocks the release, the workflow asks for write access. Open the repository
**Settings** → **Actions** → **General**. Under **Workflow permissions**, select
**Read and write permissions**. Save, then run the workflow again.

The APK is also available under the workflow run as the **MusiTV-APK** artifact.
That download is a ZIP and needs a GitHub login. The release link is better for
Downloader.

If the unzip step says `MusiTV.zip` is missing, check the file name and its place at the
repository root. If a normal GitHub file page opens instead of a download, use the
release link above.

## Update the app

Replace `MusiTV.zip` with the new source ZIP. Keep the same file name. Run the workflow
again. The `v1` release asset is replaced, and the Downloader link stays the same.

## App details

- YouTube Data API v3 search with real results, pagination, caching and error messages
- Official YouTube embedded playback. No downloads, stream extraction or ad blocking
- Favorites, playlists, playlist import, merge, sort, search, local title edits and history
- Queue, repeat, shuffle, seek, speed, sleep timer, lyrics and remote controls
- 24 accent colors plus a full RGB color picker
- Local automatic backup with a backup code, plus JSON export and import
- Equalizer and crossfade screens explain that YouTube does not support those features

The full developer notes, build steps and limitations are in the `README.md` inside
`MusiTV.zip`.

This app is not affiliated with YouTube or Google. YouTube is a trademark of Google LLC.
