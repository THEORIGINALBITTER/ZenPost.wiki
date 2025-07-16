# 🔗 Die Bridge – SwiftUI trifft Editor.js

Ziel dieser Bridge:  
Eine saubere Verbindung zwischen dem nativen SwiftUI-Teil (ZenPost)  
und dem Web-basierten Editor (Editor.js im WKWebView).

---

## 📐 Architekturübersicht

- **Frontend**: Editor.js (eingebettet in `index.html`)
- **Native**: SwiftUI mit `WKWebView`
- **Bridge**: Kommunikation über `window.webkit.messageHandlers.<name>.postMessage(...)`

---

## 📥 Von JS → Swift: Nachrichten senden

### 1. JavaScript: Nachricht senden

```js
window.webkit.messageHandlers.editorHandler.postMessage({
  type: "contentChange",
  content: "Neuer Textinhalt aus dem Editor"
})
