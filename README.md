<p align="center"><img src="assets/icon.png" width="120" alt="Tools Studio icon"></p>

# Tools Studio

**Mobile studio for video and motion-asset editing on Android.** One app with AI helpers, motion tools and exports for popular motion editors.

`Android` · `single APK` · `package: com.generated.toolsstudio`

[**Download the latest APK →**](../../releases/latest)

> **Status:** early stage. Features may change between versions. Report problems in the **Issues** tab.

---

## What is Tools Studio?

Tools Studio is a toolbox for creators who edit video and motion graphics on their phone. Tools are grouped into categories, the interface follows the language you pick, and projects can be exported to **Keyflow** (`.kf` / `.kfplug`) and **Alight Motion** workflows. It continues the earlier *KF Studio* project.

## Highlights

- **AI background remover** for video and images.
- **Auto-edit to the beat**: cuts that follow the music.
- **Easing curves and speed ramps** for smooth motion.
- **Transition and camera-shake packs**.
- **Audio cleaner** to reduce noise.
- **Lottie export** for animated assets.
- **Color grading and LUT** support.
- **Keyflow and Alight Motion export**.
- **Category-based interface** and **multi-language UI** (not only Indonesian and English).

> Feature list follows the Tools Studio project roadmap. Check it against the version you ship and edit this section if something differs.

## Download and install

1. Open [**Releases**](../../releases/latest) and download `Tools_Studio.apk`.
2. On your phone, allow **Install unknown apps** for your browser or file manager.
3. Open the APK and tap **Install**.

APK size: **3.4M**

### Verify the download

```
SHA-256: f8c3fd54859e27bed462c7df98e02e54ab69b7f6a00517592f42c4d5dcc9c458
```

```bash
sha256sum Tools_Studio.apk
```

## Permissions

| Permission | Why |
| --- | --- |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Network features and downloads |
| `POST_NOTIFICATIONS` | Progress and status notifications |
| `VIBRATE` | Haptic feedback |
| `WRITE_EXTERNAL_STORAGE` (old Android only) | Saving exports |
| `REQUEST_INSTALL_PACKAGES` | Installing updates |

## Repository layout

| Path | Purpose |
| --- | --- |
| `apk/` | The built APK |
| `assets/` | App icon |
| `docs/` | Install guide and release guide |
| `.github/workflows/release.yml` | Publishes a GitHub Release when you push a version tag |
| `CHANGELOG.md` | Version history |
| `README.id.md` | Indonesian README |

## Release a new version

```bash
git add apk/Tools_Studio.apk CHANGELOG.md
git commit -m "Release v1.0.1"
git tag v1.0.1
git push origin main --tags
```

The workflow attaches `apk/Tools_Studio.apk` to a new GitHub Release. See [docs/RELEASING.md](docs/RELEASING.md).

## Privacy

No account and no ads are described in this repository. Check the app itself for network behavior before you claim anything stronger.

## License

[MIT](LICENSE) © 2026 Xell.  "Keyflow" and "Alight Motion" belong to their respective owners; Tools Studio is an independent tool and is not affiliated with them.

Indonesian version: [README.id.md](README.id.md)
