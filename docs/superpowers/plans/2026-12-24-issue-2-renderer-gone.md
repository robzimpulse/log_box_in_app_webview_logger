# Renderer Gone Handling Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `viking://~/skills/subagent-driven-development/SKILL.md` or `viking://~/skills/executing-plans/SKILL.md` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** The app stays open when the Android web view renderer ends, and the user can reload the page.

**Architecture:** `InAppWebviewScreen` registers `onRenderProcessGone` and keeps a `_stopped` flag and a replaceable web view key. The observer logs a new `WebviewEvent.onRenderProcessGone`.

**Tech Stack:** Flutter 3.32.8 (FVM), flutter_inappwebview 6.1.5, json_serializable, mocktail.

**Spec:** `docs/superpowers/specs/2026-12-24-issue-2-renderer-gone-design.md`

## Global Constraints

- Work on branch `fix/renderer-process-gone`.
- Add `FLUTTER="fvm flutter" DART="fvm dart"` to each `make` command.
- Flutter 3.32.8 must be installed (`fvm install`); without it, `fvm flutter` waits for an answer. Flutter 3.47.8 changes `analysis_options.yaml` on `pub get`: do not commit that change.
- `make analyze` and `make format-check` must pass; infos are fatal.
- Give each new public function a doc comment. Do not change unrelated code.
- Exact copy: `This page was stopped`, `Reload`.
- Never compare `InAppWebViewController` objects.

## Review Focus

Each line has a test in Task 2.

1. The renderer ends while startup scripts run: no more scripts run on the old page.
2. The JavaScript dialog is open when the renderer ends: submit logs nothing.
3. The renderer ends again after a reload: the message appears again.
4. The renderer ends between the two calls of a snapshot: the host app gets no snapshot.
5. The page opened with HTML and headers: reload sends both again.

---

### Task 1: Log the event

**Files:**
- Modify: `lib/src/enum/enum.dart`, `lib/src/observer/in_app_webview_observer.dart`
- Generate: `lib/src/model/webview_entry_model_log.g.dart`
- Test: `test/in_app_webview_observer_test.dart`, `test/webview_entry_model_test.dart`

**Interfaces:**
- Produces: `WebviewEvent.onRenderProcessGone`; `void InAppWebviewObserver.onRenderProcessGone({bool? didCrash, Map<String, dynamic>? extra})`

- [ ] **Step 1: Write the failing tests**

Observer test `onRenderProcessGone updates storage`, in the style of `onTitleChanged updates storage`: call `observer.onRenderProcessGone(didCrash: true, extra: {'key': 'value'})`, then verify one `add` with `events.first.event == WebviewEvent.onRenderProcessGone` and `events.first.extra == {'did_crash': true, 'key': 'value'}`.

Model test:

```dart
test('onRenderProcessGone survives a JSON round trip', () {
  final log = WebviewEntryModelLog(event: WebviewEvent.onRenderProcessGone);
  expect(
    WebviewEntryModelLog.fromJson(log.toJson()).event,
    WebviewEvent.onRenderProcessGone,
  );
});
```

- [ ] **Step 2: Run `make test`.** Expected: compile error, `onRenderProcessGone` is not defined.
- [ ] **Step 3: Add the enum value** at the end of `WebviewEvent`, and the observer method through `_addEvent`. The key is `did_crash`.
- [ ] **Step 4: Run `make generate`.** Expected: only `webview_entry_model_log.g.dart` changes, with the new enum entry.
- [ ] **Step 5: Run `make test`.** Expected: PASS.
- [ ] **Step 6: Commit** `feat: log onRenderProcessGone events`

### Task 2: Handle the event in the screen

**Files:**
- Modify: `lib/src/screen/in_app_webview_screen.dart`
- Test: `test/in_app_webview_screen_test.dart`

**Interfaces:**
- Consumes: `InAppWebviewObserver.onRenderProcessGone({bool? didCrash, ...})`
- Produces (private): `bool _stopped`; `Key key` (no longer `final`); `void _onRenderProcessGone(RenderProcessGoneDetail detail)`; `void _reload()`; `Widget _stoppedMessage(BuildContext context)`

- [ ] **Step 1: Write the failing tests**

Test helper:

```dart
Future<void> endRenderer(WidgetTester tester) async {
  getParams(tester).onRenderProcessGone!(
    mockController,
    RenderProcessGoneDetail(didCrash: true),
  );
  await tester.pump();
}
```

Unless noted, each test pumps the screen, calls `onWebViewCreated` with `mockController`, then calls `endRenderer`.

| Test | Assertions |
|---|---|
| `renderer gone shows the message and logs the event` | `This page was stopped` and `Reload` found; `InAppWebView` not found; `mockObserver.onRenderProcessGone(didCrash: true)` called once; `mockController.dispose()` called once |
| `Reload builds a new web view` | pump with `html` and `headers`; keep the first `InAppWebView.key`; tap `Reload`; message gone; new key differs; `initialData!.data` and `initialUrlRequest!.headers` equal the first values |
| `refresh builds a new web view while stopped` | tap `Icons.refresh`; new key differs; `loadUrl` never called |
| `stopped page does not reload by itself` | pump 5 seconds; `InAppWebView` not found |
| `renderer gone again after reload shows the message` | tap `Reload`; call `onWebViewCreated`; `endRenderer`; message found; observer called twice in total |
| `JavaScript and snapshot are disabled while stopped` | with `onTapSnapshot`; `onPressed` is null for the `IconButton` of `Icons.javascript` and of `Icons.camera_alt`; both are not null after `Reload` |
| `open JavaScript dialog does nothing after renderer gone` | open the dialog before the renderer ends; get the params before that too; submit `1 + 1`; `evaluateJavascript` and `mockObserver.onRunJavascript` never called |
| `snapshot in progress is dropped after renderer gone` | `getUrl` answers from a `Completer`; tap the camera; `endRenderer`; complete it; pump; `onTapSnapshot` not called; `getHtml` never called |
| `startup scripts stop after renderer gone` | scripts `['a', 'b']`; call `onLoadStop`; `endRenderer`; pump 2 seconds; `a` ran once, `b` never |
| `close after renderer gone does not use the controller` | replace the tree with `SizedBox`; `tester.takeException()` is null; `dispose()` called once in total |

- [ ] **Step 2: Run the screen tests.** Expected: FAIL, `onRenderProcessGone` is null.
- [ ] **Step 3: Implement**
  - `_onRenderProcessGone`: log to the drawer (`onRenderProcessGone: didCrash=<value>`) and the observer; dispose and clear `webViewController`; then in `setState` set `_stopped = true` and `key = UniqueKey()`.
  - `_reload`: in `setState`, set `_stopped = false`.
  - `build`: show `_stoppedMessage` in place of `_webview` while `_stopped`.
  - Refresh button: `_reload` while `_stopped`, else `loadUrl` as today.
  - JavaScript and snapshot buttons: `onPressed: null` while `_stopped`.
  - Dialog submit: return when the text is empty or the controller is null.
  - Snapshot: read the URL, return if `_stopped`, then read the HTML.
  - `_runScripts`: keep the key at the start; return before a script if `key` has changed.
- [ ] **Step 4: Run `make test`, `make analyze`, `make format-check`.** Expected: all PASS.
- [ ] **Step 5: Commit** `fix: keep the app open when the web view renderer ends`

### Task 3: Prepare the release

**Files:** Modify `pubspec.yaml`, `CHANGELOG.md`, `README.md`

- [ ] **Step 1:** Set `version: 0.0.2`. Set the `log_box_in_app_webview_logger` ref in `README.md` to `v0.0.2`; keep `log_box` at `v0.1.0`.
- [ ] **Step 2:** Add at the top of `CHANGELOG.md`:

```markdown
## 0.0.2

* Fixes an Android crash: the app stays open when the renderer of the web page screen ends. The page shows a message with a **Reload** button.
* Adds `WebviewEvent.onRenderProcessGone` and `InAppWebviewObserver.onRenderProcessGone`.
```

- [ ] **Step 3:** Run `.github/scripts/extract_changelog.sh` as `release.yaml` calls it. Expected: the `0.0.2` text only.
- [ ] **Step 4: Commit** `chore: release 0.0.2`

### Task 4: Check on Android

Unit tests cannot prove that Android keeps the app open. Do this before the merge, because the merge creates the tag. Do not commit the test changes.

- [ ] **Step 1:** In the `log_box` example app, override this package with the local path, and add a temporary native button that calls `getWebViewRenderProcess()?.terminate()` on the visible web view (Android 10 or later).
- [ ] **Step 2:** With v0.0.1, open a page with `LogBox.webview(...)` and end the renderer. Expected: the app stops.
- [ ] **Step 3:** With this branch, repeat. Expected: the message appears and the process id does not change. **Reload** loads the page. End the renderer again; the message appears again.
- [ ] **Step 4:** After three stop and reload cycles, close the page. Compare the `WebViews` count of `adb shell dumpsys meminfo <package>` before and after. Record a leak in the pull request.
