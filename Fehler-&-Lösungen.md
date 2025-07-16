# 🐞 Fehler & Lösungen – ZenPost Editor

Hier dokumentiere ich, was nicht funktioniert hat –  
und wie ich’s (vielleicht) doch gelöst habe.

Kein Bug-Shaming. Nur echtes Lernen.  
—

## ❌ Fehler 001 – WKWebView zeigt HTML nicht an

**Problem:**  
Im Release-Build wird die `editor.html` nicht geladen – lokal in `Editor/`.

**Lösung:**  
🔹 Pfad mit `Bundle.main.url(forResource:)` war falsch gesetzt  
🔹 Ich musste den Zugriff auf das ganze Verzeichnis erlauben:

```swift
let url = Bundle.main.url(forResource: "index", withExtension: "html", subdirectory: "Editor")
webView.loadFileURL(url, allowingReadAccessTo: url.deletingLastPathComponent())


## ❌ Fehler 002 – JS sendet, Swift empfängt nicht
**Problem:**  
Editor.js sendet eine Nachricht – aber in Swift kommt nichts an.

**Lösung:** 
🔸 Der WKWebViewConfiguration().userContentController hatte keinen Handler
```swift
config.userContentController.add(context.coordinator, name: "editorHandler")


