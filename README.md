# Presenter

![Presenter Liquid Glass mockup showing Yuji Itadori in Circle, Rounded, and Cutout camera overlays](assets/presenter-cover.webp)

[Watch the Presenter demo](https://x.com/notrikinero/status/2113347100000068052)

A small macOS menu-bar utility for recording your screen with a live camera overlay and microphone speech in one local movie. Choose **Cutout** to remove your camera background, or use a Circle or Rounded preview. A solution I created that uses only utilities and tools that are ALREADY available on your machine.

Presenter uses Apple's Screenshot recorder, AVFoundation, Vision, and Core Image. Camera processing stays on your Mac. 

There are no external packages, subscriptions, or runtime network services.

The packaged app enables App Sandbox and Hardened Runtime. Its only access entitlements are camera capture and read-only access to folders explicitly selected by the user. 

It has no network, microphone, automation, or broad file-access entitlement. Screenshot and System Settings are opened only from their protected system locations after checking Apple's signature and signing identifier.

## Install from source

Requires **macOS 14 or later**, a camera, and **Swift 6 or later** from Apple's Command Line Tools or Xcode. The installer builds for your Mac's processor; it needs no developer account or admin access to install Presenter.

1. Install Apple's Command Line Tools if needed:

   ```sh
   xcode-select --install
   ```

2. Check that your selected tools provide Swift 6 or later:

   ```sh
   swift --version
   ```

   If the tools are older, update Command Line Tools or Xcode. See [Apple's installation guide](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools).

3. Clone the repository:

   ```sh
   git clone https://github.com/isaachuahy/presenter-macos.git
   ```

4. Enter the checkout:

   ```sh
   cd presenter-macos
   ```

5. Build, install, and open Presenter:

   ```sh
   zsh install.sh
   ```

6. Click the video icon in the macOS menu bar. Presenter opens no main window.

You can also download the source using GitHub's **Code → Download ZIP**, extract it, open Terminal in the extracted folder, and run `zsh install.sh`.

The installer creates `~/Applications/Presenter.app`. It refuses to replace an unrelated app or update Presenter while it is running. By default, installation uses a temporary build directory and removes it afterward. The build removes debug and local symbols, then signs the sandboxed app locally with an ad-hoc signature and Hardened Runtime. This setup is for building on your own Mac; it does not provide a notarized binary download or a verified publisher identity. Do not disable Gatekeeper or remove quarantine protections to install it. If macOS requests camera permission again after rebuilding, allow it in System Settings → Privacy & Security → Camera.

## Record

Open Presenter from the menu bar and turn on **Show Camera**. Choose **Circle** or **Rounded** to frame your camera, or **Cutout** to remove the background. Drag the preview where you want it and adjust **Size**.

1. Click **Open Screen Recorder** to open macOS Screenshot.
2. Choose **Record Entire Screen** or **Record Selected Portion**. Keep the camera preview inside the area you're recording.
3. Under **Options**, choose your microphone and where to save the video.
4. Click **Record**.
5. When you're done, click **Stop** in the menu bar.

Turn off **Show Camera** when you're done with the preview. In **More Controls**, you can mirror the camera, let clicks pass through the preview, or set a **Recordings** shortcut to open your video folder in Finder.

## Update or uninstall

1. Quit Presenter from its menu-bar panel before updating.
2. Run `git pull --ff-only` in your checkout, or download and extract the updated source ZIP.
3. Run `zsh install.sh` again.

To uninstall, quit Presenter and move `~/Applications/Presenter.app` to Trash. Removing the checkout deletes its source and build files. Recordings remain in the folder you selected in Screenshot. Presenter settings remain in its `local.presenter.utility` app container.

## Build and test

Build without installing:

```sh
zsh build.sh
```

Run placement, person-mask, folder-validation, and Apple-signature tests:

```sh
zsh build.sh test
```

The generated app is `Presenter.app` in the checkout. Quit Presenter before replacing a running copy. Installer options:

```sh
zsh install.sh --no-open
PRESENTER_INSTALL_DIR="$PWD/local-apps" zsh install.sh --no-open
```

Direct `build.sh` commands retain build files in the ignored `.build/` directory for faster development. `PRESENTER_BUILD_ROOT` selects a different build/cache directory; setting it also tells the installer to retain that directory. Neither script uploads files or changes macOS security settings.

Turn off **Show Camera** when finished to stop capture and release Cutout rendering resources. Cutout connects only its processed image pipeline; Circle and Rounded use the native camera preview. Camera resolution and segmentation quality are unchanged.

## Recovery

- **Camera permission denied:** Enable Presenter in System Settings → Privacy & Security → Camera, then choose Retry Camera.
- **No camera, camera busy, or disconnection:** Connect/select a camera or close another camera app, then retry. A missing saved camera falls back to an available one. You can also open the recorder without a camera.
- **Cutout unavailable:** Choose Retry Cutout or switch to Circle/Rounded. Vision's segmentation quality depends on lighting, motion, and the scene.
- **Overlay off-screen:** Choose Reset Camera Position. This also disables click-through so you can drag again.
- **Camera missing from a movie:** Record a whole display or a region containing the overlay. Capturing one app window can omit the separate camera panel.
- **Speech missing or distorted:** Check the selected microphone in Screenshot Options and its level in System Settings → Sound. Presenter cannot monitor the recorder's audio.
- **Full-screen apps/Spaces:** The panel joins Spaces and eligible full-screen apps. Test your specific app; protected surfaces and full-screen video may cover it.

## Source layout

- `Sources/Presenter/PresenterApp.swift`: native menu-bar controls and recording guide.
- `AppModel.swift`: preferences, recorder launcher, folders, and lifecycle.
- `CameraController.swift`: camera authorization, device/session management, and cleanup.
- `CutoutProcessor.swift`: local Vision person segmentation and transparent Core Image compositing.
- `OverlayController.swift`: floating panel, mirroring, style, dragging, and click-through.
- `OverlayPlacement.swift`: placement and display-boundary rules.
- `RecordingFolder.swift`: validated folder selection and read-only security-scoped bookmarks.
- `TrustedSystemApplication.swift`: Apple signature checks and protected system-app launches.
- `Presenter.entitlements`: App Sandbox, camera, and user-selected read-only access.
- `Tests/PresenterTests/`: placement, person-mask, folder-validation, and Apple-signature tests.
- `RESEARCH.md`, `PRODUCT.md`, and `DESIGN.md`: API evidence, scope, and native interface decisions.

`QuickTimePreview.applescript` is an optional baseline: open it in Script Editor, run it, enable QuickTime's View → Float on Top manually, then continue to screen recording. Presenter does not require it.
