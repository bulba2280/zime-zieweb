# ZieWeb

ZieWeb is a small WebKitGTK wrapper library for Zime. It embeds a GTK3 window
with a WebKit2GTK WebView and exposes navigation, JavaScript evaluation,
script injection and JavaScript-to-Zime message callbacks.

Target platform: Linux with GTK3 and WebKit2GTK 4.1. The library is written in
Zime and uses `import c` for GTK/WebKit/JSC APIs.

## Requirements

- Zime 0.7.2 or newer (dependency `pkg` entries are propagated by `zime build`)
- `pkg-config`
- development packages for `webkit2gtk-4.1` and GTK3

On Debian/Ubuntu:

```bash
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev pkg-config
```

## Install

From the Zime package index:

```bash
zime pkg add zieweb
```

Or from a local checkout:

```bash
zime pkg add /path/to/zimetest --name zieweb
```

The package manifest declares `pkg "webkit2gtk-4.1"`; `zime build` merges that
pkg-config dependency into the consuming project automatically.

## Usage

```zime
package main

import "std/io"
import "zieweb/zieweb"

func on_message(ucm *WebKitUserContentManager, result *WebKitJavascriptResult, data gpointer) {
    var msg str = zieweb_get_message(result)
    io_print("JS -> Zime: ")
    io_println(msg)
    zieweb_free_message(msg)
}

func on_load(view *WebKitWebView, event i32, data gpointer) {
    if event == zieweb_load_event_finished() {
        // page finished loading
    }
}

func main(argc i32, argv *str) i32 {
    var app ZieWeb = zieweb_new("My app", 900, 600)
    zieweb_set_devtools(&app, true)
    zieweb_on_message(&app, (GCallback)on_message, nil)
    zieweb_on_load_changed(&app, (GCallback)on_load, nil)

    var html str = "<h1>Hello</h1><script>window.webkit.messageHandlers.zieweb.postMessage('ready')</script>"
    zieweb_load_html(&app, html)
    zieweb_run(&app)
    return 0
}
```

JavaScript sends messages with:

```javascript
window.webkit.messageHandlers.zieweb.postMessage("hello");
```

Custom handler names are registered with `zieweb_on_message_named`. Message
strings returned by `zieweb_get_message` are allocated and must be released
with `zieweb_free_message`.

## API

Window and lifecycle:

- `zieweb_new(title str, width i32, height i32) ZieWeb`
- `zieweb_set_title(zw *ZieWeb, title str)`
- `zieweb_set_size(zw *ZieWeb, width i32, height i32)`
- `zieweb_set_decorated(zw *ZieWeb, decorated bool)`
- `zieweb_set_resizable(zw *ZieWeb, resizable bool)`
- `zieweb_show(zw *ZieWeb)`, `zieweb_hide(zw *ZieWeb)`, `zieweb_close(zw *ZieWeb)`
- `zieweb_run(zw *ZieWeb)`, `zieweb_quit()`

Content and navigation:

- `zieweb_load_html(zw *ZieWeb, html str)`
- `zieweb_load_html_base(zw *ZieWeb, html str, base_uri str)`
- `zieweb_load_url(zw *ZieWeb, url str)`
- `zieweb_load_file(zw *ZieWeb, path str)` (absolute local path)
- `zieweb_reload`, `zieweb_reload_ignore_cache`, `zieweb_stop`
- `zieweb_go_back`, `zieweb_go_forward`, `zieweb_can_go_back`,
  `zieweb_can_go_forward`
- `zieweb_get_uri(zw *ZieWeb) str`, `zieweb_get_title(zw *ZieWeb) str`
  (borrowed strings, do not free)

JavaScript and settings:

- `zieweb_eval_js(zw *ZieWeb, js str)`
- `zieweb_set_zoom(zw *ZieWeb, level f64)`
- `zieweb_set_user_agent(zw *ZieWeb, ua str)`
- `zieweb_set_devtools(zw *ZieWeb, enabled bool)`
- `zieweb_open_devtools(zw *ZieWeb)`
- `zieweb_add_script(zw *ZieWeb, source str)` (document start)
- `zieweb_add_script_end(zw *ZieWeb, source str)` (document end)

Events and messages:

- `zieweb_on_message(zw *ZieWeb, handler GCallback, user_data gpointer) bool`
- `zieweb_on_message_named(zw *ZieWeb, name str, handler GCallback, user_data gpointer) bool`
- `zieweb_off_message(zw *ZieWeb, name str)`
- `zieweb_get_message(result *WebKitJavascriptResult) str`
- `zieweb_free_message(msg str)`
- `zieweb_on_load_changed(zw *ZieWeb, handler GCallback, user_data gpointer)`
- load event constants: `zieweb_load_event_started()`,
  `zieweb_load_event_redirected()`, `zieweb_load_event_committed()`,
  `zieweb_load_event_finished()`
- `zieweb_version() str`

## Local example

```bash
cd examples/basic
zime build
```

Use Zime 0.7.2 or newer on `PATH`.

The example imports `../../zieweb` directly so it works from a checkout. An
installed package is imported as `zieweb/zieweb`.

## License

MIT
