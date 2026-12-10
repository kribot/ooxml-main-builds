# ooxml main builds

Unofficial npm tarballs of `ooxml-core`, `ooxml-ui`, `docx-core` and `docx-angular-viewer` built from the `main` branch of
[ChristopherVR/ooxml](https://github.com/ChristopherVR/ooxml), to try fixes before they reach npm.

Every six hours, [the workflow](.github/workflows/build.yml) builds the latest `main` commit that has
no release yet and publishes it as the release `main-<commit>`, whose notes give the `overrides` to
paste into a `package.json`. The version reads `<next patch>-main.<date>.g<commit>`. Releases older
than 30 days are deleted, except the latest. Run the workflow by hand to build another ref, or to try pull requests before they land:

```sh
gh workflow run build.yml -R kribot/ooxml-main-builds -f merge="1096 someone:some-branch"
```

`merge` lists upstream pull request numbers and fork branches (`owner:branch`), merged on top of
`main` in order. Such a build is published as `test-<commit>-<what was merged>-<hash>` and never
marked latest. The notes of every release give the `dependencies` and `overrides` to paste into a
`package.json`.

ooxml is licensed under Apache-2.0 by its authors; each tarball carries its license.
