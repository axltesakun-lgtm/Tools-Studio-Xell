# Releasing

1. Replace `apk/Tools_Studio.apk` with the new build.
2. Add a section to `CHANGELOG.md`.
3. Update the SHA-256 in both READMEs: `sha256sum apk/Tools_Studio.apk`.
4. Commit, tag and push:

```bash
git add -A
git commit -m "Release vX.Y.Z"
git tag vX.Y.Z
git push origin main --tags
```

The `Release` workflow creates a GitHub Release for the tag and attaches the APK.
You can also run it by hand: **Actions → Release → Run workflow**.
