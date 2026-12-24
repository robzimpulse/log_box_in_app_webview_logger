# Issue #2: keep the app open when the web view renderer ends

Date: 2026-12-24 · Status: approved · Base: `master` 5610b6c (v0.0.1)
Issue: https://github.com/robzimpulse/log_box_in_app_webview_logger/issues/2

## Intent

On Android, all web views of an app share one renderer. When it ends, Android stops the whole app if one web view does not handle the event. `InAppWebviewScreen` does not handle it. After this change the app stays open, the page shows that it was stopped, and the user can load it again. This also unblocks robzimpulse/mangastash#306.

## Behavior

- When the renderer ends: log the event, dispose and clear the controller, remove the web view, and show "This page was stopped" with a **Reload** button.
- **Reload**, and the refresh button while stopped, build a new web view with a new key. It uses the initial URL, headers and HTML again. There is no automatic reload.
- The JavaScript and snapshot buttons are disabled while the page is stopped. If the JavaScript dialog is already open, submit does nothing.
- Startup scripts for the old page stop. They do not continue on the new page; its own `onLoadStop` starts them again.
- Back and the message drawer work as before.
- The log entry gets the event `onRenderProcessGone` with `did_crash`. Its icon color does not change.

## Approaches

1. **State in the screen (selected).** A `_stopped` flag and a replaceable key. Small, and the log stays visible.
2. **Close the page automatically.** Simpler, but the user loses the message and the in-page log.
3. **Separate widget for web view and message.** More code for one use.

User decision: disable the buttons. The alternative, leaving them enabled, sends the text `"null"` as the snapshot URL and logs a JavaScript run that did not occur.

## Constraints from the plugin (flutter_inappwebview 6.1.5)

- `onWebViewCreated` and later callbacks receive different `InAppWebViewController` objects for one web view. Never compare controllers; compare the web view key.
- After a rebuild, the plugin does not dispose its controller. The screen must call `dispose()`. This call is Dart-only and safe when the renderer is gone.

## Known limits, not fixed here

- The plugin destroys the native view only after a page-finished event. A dead renderer may not send it, so the native view can leak. Check on a device.
- If the user closes the page while its renderer is **stuck** (not yet ended), the plugin replaces the client with one that does not handle the event. If the app then ends the renderer, Android can still stop the app. mangastash had this same order problem in its issue 241. It must handle this case before it removes `VisibleWebviewGuard`.
- iOS, and `onRenderProcessUnresponsive`.

## Release

Version `0.0.2`, a `## 0.0.2` section in `CHANGELOG.md`, and the new `ref` in `README.md`.
