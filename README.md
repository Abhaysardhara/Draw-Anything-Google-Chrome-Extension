<div align="center">

<img src="logo.png" width="90" height="90" alt="Draw Anything logo" />

# ✏️ Draw Anything

**Draw and write on top of any web page.**

A lightweight Chrome extension for annotating pages: highlight, sketch and explain, without leaving the tab.

[![version](https://img.shields.io/badge/version-1.1-yellow.svg?style=flat-square)](https://github.com/Abhaysardhara/Draw-Anything-Google-Chrome-Extension/releases)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![p5.js](https://img.shields.io/badge/p5.js-ED225D?style=flat-square&logo=p5dotjs&logoColor=white)
![Chrome Extension](https://img.shields.io/badge/Chrome-Extension-4285F4?style=flat-square&logo=googlechrome&logoColor=white)

</div>

---

## ✨ Features

- 🖊️ **Draw and write** directly on any page
- 🔛 **Enable / disable** from the toolbar popup
- ↩️ **Undo, redo and reset**
- 📏 **Adjustable pen width**
- 🎨 **Multiple pen colours**
- 🔗 **Links and buttons still work**, so you can navigate while the extension is on
- ⌨️ **Keyboard shortcut** to open the popup: `Ctrl + Shift + F` (Windows/Linux) · `Cmd/Ctrl + Shift + F` (Mac)
- 🖱️ Text selection is turned off while drawing for smooth strokes and restored when you disable it

## 🧠 How It Works

```
popup.js  ──chrome.runtime messages──►  content.js (injected into the page)
 (toolbar UI: toggle, colours,           p5.js canvas overlay: records strokes,
  width, undo/redo, reset)               undo/redo stacks, redraws on change
        └── chrome.storage.local keeps the enabled state
```

The popup sends messages (`start_draw`, `stop_draw`, `undo`, `redo`, colour and width changes) to a content script. The script runs a transparent p5.js canvas over the page and keeps strokes as paths, with a separate stack for redo.

## 📦 Installation (Developer Mode)

The extension isn't on the Chrome Web Store, so load it manually:

1. Download or clone this repository:
   ```bash
   git clone https://github.com/Abhaysardhara/Draw-Anything-Google-Chrome-Extension.git
   ```
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the project folder.
4. Pin the extension, open any page and click the icon (or press the shortcut) to start drawing.

## 📁 Project Structure

```
├── manifest.json    # Extension config, permissions, shortcut
├── index.html       # Popup UI
├── popup.js         # Popup logic and messaging
├── content.js       # Canvas overlay and drawing logic
├── p5.js · p5.dom.js
└── logo.png
```

## 🧰 Tech Stack

JavaScript · p5.js · Chrome Extensions API (`storage`, `runtime` messaging, `activeTab`)

## 🔭 Roadmap

- Eraser and highlighter tools
- Save the annotated page as an image
- Migrate to Manifest V3

## 👤 Author

**Abhay Sardhara** · [LinkedIn](https://www.linkedin.com/in/abhaysardhara7675/) · [GitHub](https://github.com/Abhaysardhara)

## 📄 License

See [LICENSE](LICENSE).
