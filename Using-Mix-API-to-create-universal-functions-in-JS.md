# 📄 Using Mix API to Create Universal Functions in JS

## 🧠 What Is the Mix API?
The **Mix API** is a universal JavaScript API designed to allow web apps, native apps, and browser extensions to request and use powerful features — **safely and cross-platform** — just like Android's permission system.

It works through two pillars:
1. **Permissions** — What your app can ask to do (camera, files, clipboard, etc.)
2. **Functions** — What becomes available after a permission is granted

Note: If you would like to learn more about the Mix permissions check them out [here](https://github.com/WanetsCode/mix/wiki/Mix-permissions)
---

## 📋 Permissions Reference

| Permission ID             | Category         | Description |
|--------------------------|------------------|-------------|
| `media.camera`           | Media            | Access camera stream |
| `media.microphone`       | Media            | Record audio |
| `media.screenshare`      | Media            | Capture screen or tab |
| `fs.read`                | Filesystem       | Read local files |
| `fs.write`               | Filesystem       | Write or modify files |
| `fs.upload`              | Filesystem       | Upload files from user |
| `fs.download`            | Filesystem       | Trigger downloads |
| `net.fetch`              | Network          | Make external requests |
| `net.websockets`         | Network          | Use WebSocket connections |
| `net.location`           | Network          | Access geolocation |
| `device.clipboard.read`  | Device           | Read from clipboard |
| `device.clipboard.write` | Device           | Write to clipboard |
| `device.notifications`   | Device           | Show system notifications |
| `auth.login`             | Authentication   | Trigger login UI |
| `auth.token`             | Authentication   | Access auth tokens |
| `plugin.install`         | Advanced         | Install and load plugins |
| `eval`                   | Dangerous        | Run arbitrary code (⚠️) |

---

## ⚙️ Functions Unlocked by Permission

```js
// Example: media.camera
if (hasPermission("media.camera")) {
  const stream = await openCamera();
  displayStreamInVideoElement(stream);
}
```

| Permission | Unlocked Functions |
|------------|--------------------|
| `media.camera` | `openCamera()`, `capturePhoto()`, `recordVideo()` |
| `media.microphone` | `startRecordingAudio()`, `streamMicrophone()` |
| `fs.read` | `readFile(path)`, `openFilePicker()` |
| `fs.write` | `saveFile(path, data)`, `exportMix()` |
| `net.fetch` | `fetch(url)`, `postData(url, body)` |
| `auth.login` | `startLoginFlow()`, `logout()` |
| `device.notifications` | `showNotification(title, options)` |
| `eval` | `eval(code)` (⚠️ Use with caution) |

---

## 🧩 Example Manifest for a Mix App

```json
{
  "name": "MixCam",
  "version": "1.0.0",
  "permissions": [
    "media.camera",
    "media.microphone",
    "fs.write",
    "device.notifications"
  ]
}
```

---

## 🚀 Requesting Permissions

```js
const perms = await requestPermissions([
  "media.camera",
  "fs.write"
]);

if (perms["media.camera"]) {
  const cam = await openCamera();
  attachToPreview(cam);
}
```

---

## 🔐 Best Practices

- Only request what you need
- Ask for permissions **just-in-time**
- Use `requestPermissions()` before calling sensitive functions
- Provide fallback UI when permission is denied

---

## 🎯 Use Cases

| App Type     | Example Permission |
|--------------|--------------------|
| Video Editor | `media.camera`, `fs.read`, `fs.write` |
| File Sync App | `fs.directory`, `net.fetch`, `auth.login` |
| Music Player | `media.audio.output`, `fs.read` |
| Web Terminal | `eval`, `plugin.install`, `debug.console` |

---

## 📦 Extending the System

Want to define your own custom permissions?

```js
Mix.definePermission("plugin.injectCSS", {
  description: "Inject custom CSS into the current page",
  functions: ["injectStyles(cssText)"]
});
```

---

## 💬 Final Thoughts

The Mix API is your gateway to building universal, permission-aware apps that work anywhere — the browser, mobile, desktop, or embedded. Think **modular**, **secure**, and **powerful**.

> Let your functions fly — responsibly! 🛸