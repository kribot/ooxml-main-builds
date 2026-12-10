# ooxml main builds

Unofficial npm tarballs of `ooxml-core` and `ooxml-ui` built from the `main` branch of
[ChristopherVR/ooxml](https://github.com/ChristopherVR/ooxml), to try fixes before they reach npm.

Every six hours, [the workflow](.github/workflows/build.yml) builds the latest `main` commit that has
no release yet and publishes it as the release `main-<commit>`, whose notes give the `overrides` to
paste into a `package.json`. The version reads `<next patch>-main.<date>.g<commit>`. Releases older
than 30 days are deleted, except the latest. Run the workflow by hand to build another ref.

ooxml is licensed under Apache-2.0 by its authors; each tarball carries its license.
