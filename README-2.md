# Aarambh Gaze

**Look beyond limitations.**

Aarambh Gaze is an accessibility-focused browser prototype exploring webcam-based gaze interaction and assistive communication. It uses a standard front-facing camera to estimate eye-relative movement, maps a personal calibration to the webpage, and offers a large on-screen keyboard with optional right-eye wink activation.

> **Prototype notice:** Aarambh Gaze is an experimental student project, not a medical device, assistive technology certification, or substitute for a professionally assessed access method. Webcam gaze estimates vary with camera placement, lighting, browser performance, glasses, facial movement, and individual differences. Do not rely on it for safety-critical tasks.

## Features

- **Local webcam processing:** camera frames are processed in the browser. The app does not record or upload the camera feed.
- **MediaPipe Face Landmarker:** locates facial landmarks and iris centres. The pinned MediaPipe library, WASM files, and model are fetched from their public CDNs when tracking is started.
- **Eye-relative inputs:** uses the iris location relative to each eye's corners and eyelids. Head-pose measurements are used only to reject unstable calibration samples, not as the cursor-driving features.
- **25-point personal calibration:** samples distinct camera frames at 25 screen locations, rejects unstable samples, and fits a regularised radial-basis mapping.
- **Pointer stabilisation:** a short coordinate median and One Euro filters reduce jitter while retaining intentional movement.
- **Optional right-eye wink activation:** a detected right-eye wink can activate supported controls inside the webpage after the feature is explicitly enabled.
- **Communication keyboard:** large keys, text composition, and browser text-to-speech where available.
- **Fallback input:** physical keyboard, mouse, and touch remain available.

## Run locally

No build step or package installation is required.

1. Download or clone this repository.
2. Serve the folder from `localhost` (camera access is normally blocked on insecure non-local origins).
3. Open the local address in a modern browser and choose **Start eye tracking**.
4. Allow camera access, then open **Calibration** and complete all 25 targets.
5. Enable wink clicks only after calibration. Press `Escape` to disable wink clicks or cancel a running calibration.

A simple local server can be started from the project folder with Python:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`.

1. Push the project files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Set the publishing source to **GitHub Actions**.
4. Open the **Actions** tab and wait for **Deploy Aarambh Gaze to GitHub Pages** to complete successfully.
5. The Pages URL will appear in **Settings → Pages**.

The workflow publishes the repository root as a static site. There is no npm build step.

## How to use

1. Start tracking and approve the camera permission prompt.
2. Position the camera close to eye level and use soft, even front lighting.
3. Keep your face comfortably centred. During calibration, look at each target with your eyes and keep your head as still as comfortable.
4. Complete all 25 targets. If calibration cannot collect enough stable frames, improve lighting or camera position and retry.
5. Return to **Live tracking** and look around the page to test the pointer.
6. Enable wink clicks only when ready. A deliberate right-eye wink is recognised only while the other eye remains open. Reopening both eyes rearms the next wink.
7. Use the **Keyboard** screen to compose a message and select **Speak message** if your browser supports speech synthesis.

Recalibrate after changing the camera angle, seating position, lighting, browser window size, or display setup. A calibration saved in local storage is tied to that browser on that device.

## Important limitations

- The hosted webpage can move a pointer and activate supported elements **inside its own browser page only**. A normal website cannot control the macOS desktop or other applications.
- Full desktop control would require a separate native application, appropriate operating-system accessibility permissions, and additional safety testing. That is not included here.
- This prototype does not claim infrared-eye-tracker accuracy. Its signal display is a landmark-visibility heuristic, and the cross-validation fit shown after calibration is an internal model-fit estimate—not a measured real-world accuracy score.
- Eye tracking may be less reliable with low light, strong backlighting, camera movement, partial face visibility, or fast head movement.
- Model loading requires an internet connection. The video stream itself remains in the browser.
- Browser text-to-speech availability and voices vary by device and browser.

## Privacy

The app requests camera permission only when **Start eye tracking** is selected. It processes frames locally in the browser and does not contain code to upload or record camera video. The MediaPipe JavaScript module, WASM runtime, and face-landmark model are downloaded from jsDelivr and Google-hosted model storage. Calibration data is stored in the browser's local storage on the current device and can be removed with **Reset calibration** or by clearing the site's browser data.

## Project structure

```text
Aarambh-Gaze/
├── .github/
│   └── workflows/
│       └── deploy.yml
├── assets/
│   ├── aarambh-gaze-mark.svg
│   └── favicon.svg
├── .gitignore
├── .nojekyll
├── README.md
├── app.js
├── index.html
└── styles.css
```

## Credits

- Face landmarking: [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/face_landmarker).
- Browser runtime and model assets are loaded from [jsDelivr](https://www.jsdelivr.com/) and Google-hosted MediaPipe model storage.

---

**Aarambh 2026 · Festival of Hope**  
A student-built accessibility prototype.
