## 0.0.2

* Fixes an Android crash: the app stays open when the renderer of the web page screen ends. The page shows a message with a **Reload** button.
* Adds `WebviewEvent.onRenderProcessGone` and `InAppWebviewObserver.onRenderProcessGone`.

## 0.0.1

* Initial release as a standalone repository (previously `packages/log_box_in_app_webview_logger` in https://github.com/robzimpulse/log_box).
* Requires `log_box` `v0.1.0` (git dependency pinned by tag).
* Adds a `Makefile` and CI/CD: unit tests with coverage diff, lint (analyze + format check), and tag-on-version-bump releases.
