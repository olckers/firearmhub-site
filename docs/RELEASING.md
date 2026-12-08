# Releasing an Android build

A short checklist for putting a new APK on the site. Written for the person doing the
release, not for the app repository's build system.

Two places are involved:

- the **private app repo**, where the APK is built and signed;
- **this repo**, where the APK is published as a release and the page links to it.

## Once, before the first release

- [ ] Decide that a build is ready to be seen by testers.
- [ ] **Signing: to be walked through with Karen.** The keystore, its password and the
      key alias are her call, not something to invent here. Do not create keys, and do
      not commit a keystore or a password file to either repository.

## Every release

1. **Build the APK** in the private app repo, signed with the release keystore that
   Karen set up. The file is named `firearmhub.apk` for the upload (the local build
   output may be named differently — rename the copy you upload, not the source).

2. **Record the checksum.** Run this next to the APK and keep the output for the
   release notes:

   ```sh
   shasum -a 256 firearmhub.apk
   ```

3. **Create the release** from this repository:

   ```sh
   gh release create v0.1.0 firearmhub.apk \
     --repo olckers/firearmhub-site \
     --title "FirearmHub 0.1.0" \
     --notes-file notes.md
   ```

   The asset name must be exactly `firearmhub.apk`. A different name gets a different
   download URL and the button on the page will 404.

   `notes.md` should say, in plain language: what changed, which Android versions it
   was tested on, that it is a test build, and:

   ```text
   SHA-256: <the hash printed in step 2>
   ```

   Testers are told on the page to compare the file they downloaded against this line,
   so it has to be in the notes of every release — not only the first.

4. **Flip the button.** In `index.html`, near the bottom:

   ```js
   var DOWNLOAD_RELEASED = false;   -->   var DOWNLOAD_RELEASED = true;
   ```

   The disabled "Coming soon" button then becomes a download link pointing at
   `https://github.com/olckers/firearmhub-site/releases/latest/download/firearmhub.apk`.
   Leave it `true` after the first release; it always follows the newest one.

5. **Commit and push** to `main`:

   ```sh
   git add index.html
   git commit -m "Enable the Android download"
   git push
   ```

6. **Check the real thing.** Open the page on a phone, tap the button, and confirm the
   file that arrives is the same size as the one you uploaded. Compare its SHA-256 if
   you are in any doubt.

## If a release is bad

- Publish a new release with a higher version and upload the corrected
  `firearmhub.apk`. `latest` then points at the good one.
- Do not delete the old release notes if testers may already have the file; mark it as
  bad in the notes and say which version replaces it.

## Before the page goes public

- [ ] Remove `<meta name="robots" content="noindex">` from `index.html`.
- [ ] Replace the `TODO` contact line in the footer with a real address.
- [ ] Re-read the page for claims the app does not yet keep.
