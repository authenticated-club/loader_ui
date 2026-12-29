# loader_ui

The authentication UI for an authenticated.club loader. It draws the login,
register, license, and product screens (Dear ImGui on Direct3D 11) and hands
your code the events it needs to act on — a login attempt, a license to redeem,
a product the user wants to run.

**loader_ui only draws and reports.** It never talks to a server, downloads a
file, decrypts anything, or launches a program. You wire those up by setting
callbacks and feeding state back in. That split is the whole idea: the UI is
open, your delivery logic stays yours.

- **Platform:** Windows 10/11, x64
- **Renderer:** Direct3D 11 (bundled [Dear ImGui](https://github.com/ocornut/imgui), no extra downloads)
- **Links against:** `d3d11 dxgi d3dcompiler user32 gdi32 shell32` — all in the Windows SDK
- **Consumed from:** C++ (the entry points are `extern "C"`, but the data structs use `std::string`/`std::vector`)

---

## Build

No vcpkg, no package manager. You need Visual Studio 2022 with the **Desktop
development with C++** workload and a Windows 10/11 SDK.

1. In Visual Studio 2022, *File ▸ Open ▸ Project/Solution* and pick
   `loader_ui/loader_ui.vcxproj` (the repo ships the project, not a `.sln`).
2. Set the configuration to **Release · x64**.
3. Build.

**Release · x64** is the configuration wired up as a static library: it builds
`loader_ui.lib` with `LOADER_UI_STATIC` defined. Then `#include "loader_ui.h"`
in your loader, link that `.lib`, and compile your loader with `LOADER_UI_STATIC`
too so the header matches.

Prefer a DLL? The header supports it — add a *Dynamic Library (.dll)*
configuration, define `LOADER_UI_EXPORTS` on it, and consumers use the header as
is (it falls back to `dllimport`):

| Define (on both the build and the consumer, as noted) | Linkage |
|---|---|
| `LOADER_UI_STATIC` | Static library linked straight into your loader. |
| `LOADER_UI_EXPORTS` *(build only)* | Builds `loader_ui.dll` exporting the C API. |
| *(neither)* | Consumer of that DLL — the API resolves as `dllimport`. |

---

## Quick start

A minimal integration: open the window, handle a login, show the user's
products, and run one when they pick it.

```cpp
#include "loader_ui.h"
#include <vector>

static c_loader_ui* g_ui = nullptr;

// The user pressed "Login". Check the credentials against YOUR backend,
// then tell the UI who they are.
void on_login(const char* username, const char* password) {
    // ... your network call ...
    bool ok = your_backend_login(username, password);
    if (!ok) {
        ui_set_error_message(g_ui, "Invalid username or password.");
        return;
    }

    // Build the profile. These subscription objects must stay alive for as
    // long as the UI shows them (see "Profile lifetime" below), so keep them
    // somewhere that outlives this function — here, a function-local static.
    static user_subscription vip;
    vip.plan            = "VIP";
    vip.status          = "active";
    vip.expires_at      = "2027-01-31 23:59:59";   // "YYYY-MM-DD HH:MM:SS"
    vip.default_file_id = "build-42";              // what on_filestream receives

    static user_profile profile;
    profile.username = username;
    profile.subscriptions = { &vip };

    ui_set_authenticated(g_ui, true, &profile);    // switches to the product screen
}

// The user picked a product and pressed "Load". file_id is that product's
// default_file_id. Fetch, decrypt, and launch it however you like.
void on_filestream(const char* file_id) {
    ui_set_loading(g_ui, true);                    // shows the download bar
    // ... do the work, calling ui_set_loading_progress(g_ui, 0.0f .. 1.0f) ...
    bool ok = your_backend_deliver(file_id);
    ui_set_loading(g_ui, false);
    ui_set_status_message(g_ui, ok ? "Launched." : "");
    if (!ok) ui_set_error_message(g_ui, "Could not load that product.");
}

int main() {
    g_ui = create_loader_ui();
    if (!ui_initialize(g_ui, "My Loader")) return 1;

    ui_set_login_callback(g_ui, on_login);
    ui_set_filestream_callback(g_ui, on_filestream);
    ui_set_exit_callback(g_ui, [] { /* optional cleanup */ });

    while (ui_should_run(g_ui)) {   // false once the window is closed
        ui_update(g_ui);            // pumps input, starts the frame, fires callbacks
        ui_render(g_ui);            // draws the frame
    }

    ui_shutdown(g_ui);
    destroy_loader_ui(g_ui);
    return 0;
}
```

---

## The loop

Four calls, every frame, on one thread:

```
create_loader_ui()  ->  ui_initialize()  ->  [ set callbacks ]
                                                   |
                          +------------------------+
                          v
                 while ui_should_run():
                     ui_update()      // input + your callbacks fire here
                     ui_render()      // draw
                          |
                          v
                 ui_shutdown()  ->  destroy_loader_ui()
```

Everything runs on the thread that calls `ui_update`/`ui_render`. Your callbacks
fire from inside `ui_update`, on that same thread — so if a callback does slow
work (a network request, a download), run it on a worker thread and marshal the
`ui_set_*` calls back to the UI thread. Don't call any `ui_*` function from
another thread.

---

## Callbacks — what the UI asks of you

Set these after `ui_initialize`. Each is a plain C function pointer; pass
`nullptr` to clear one.

| Setter | Fires when | You get | You should |
|---|---|---|---|
| `ui_set_login_callback` | "Login" pressed | `username, password` | Authenticate, then `ui_set_authenticated` or `ui_set_error_message`. |
| `ui_set_register_callback` | "Register" pressed | `username, password, license` | Create the account, then authenticate it. |
| `ui_set_license_callback` | A license is redeemed | `username, license` | Apply the license; `ui_set_status_message` on success. |
| `ui_set_filestream_callback` | A product is loaded | `file_id` | Deliver and launch that file. See below. |
| `ui_set_exit_callback` | The user quits | — | Clean up. |
| `ui_set_auth_mode_callback` | Account ⇄ license-only toggled | `bool license_only` | Reconfigure for the chosen mode if you need to. |

---

## Filestream — running a product

This is the part most people come here for. "Filestream" is just the UI's name
for *the user wants to run this product* — loader_ui hands you an id and gets out
of the way.

**How it flows:**

1. You give each `user_subscription` a `default_file_id` when you build the
   profile. That string is yours to define — a build name, a GUID, a path on
   your CDN, whatever your backend understands.
2. The user selects a product and presses **Load**. If the product has no
   `default_file_id`, the UI shows *"No loader file is configured for this
   product."* and your callback never fires.
3. Otherwise the UI plays a short load animation, then calls your filestream
   callback with that product's `default_file_id`.
4. Your callback turns the id into a running program. **How is entirely up to
   you** — loader_ui does not fetch, decrypt, verify, or execute anything.

**Reporting progress back to the UI** (all from the UI thread):

```cpp
void on_filestream(const char* file_id) {
    // Kick the real work onto a worker thread; marshal UI calls back.
    ui_set_loading(g_ui, true);               // swap the button for a progress bar

    for (float p = 0.0f; p <= 1.0f; p += 0.1f)
        ui_set_loading_progress(g_ui, p);     // clamped to 0.0 .. 1.0

    ui_set_loading(g_ui, false);              // done — hide the bar
    ui_set_status_message(g_ui, "Launched Hyperion.");   // green status line
    // On any failure instead:
    // ui_set_error_message(g_ui, "Download failed. Try again.");
}
```

`ui_set_error_message` also cancels the load animation and clears any pending
download, so it's the right call for every failure path.

---

## Feeding state in

| Function | Effect |
|---|---|
| `ui_set_authenticated(ui, true, &profile)` | Copies the profile in and shows the product screen. |
| `ui_set_authenticated(ui, false, nullptr)` | Signs out; back to the login screen (or the product screen in license-only mode). |
| `ui_set_status_message(ui, text)` | Green status line; clears any error. |
| `ui_set_error_message(ui, text)` | Red error line; clears status and any in-flight load. |
| `ui_set_loading(ui, on)` | Shows/hides the download progress bar. |
| `ui_set_loading_progress(ui, 0..1)` | Moves the bar. |
| `ui_set_license_only_mode(ui, on)` | License-only UI: no login/register, just redeem + products. |
| `ui_set_local_account(ui, username)` | Sets the current username (used in license-only mode). |
| `ui_close(ui)` | Asks the window to close; `ui_should_run` then returns false. |

### The data you pass in

```cpp
struct user_subscription {
    std::string plan;             // "VIP", shown as the product name
    std::string expires_at;       // "YYYY-MM-DD HH:MM:SS", rendered as time-left
    std::string status;           // "active", "expired", ...
    bool        frozen = false;
    std::string plan_id;
    std::string default_file_id;  // handed to your filestream callback on Load
    // Optional product art (raw bytes + MIME); leave empty to use the fallback:
    std::string product_image_mime;
    std::vector<unsigned char> product_image;
    std::string product_video_mime;
    std::vector<unsigned char> product_video;
    std::string product_video_path;
};

struct user_profile {
    std::string username;
    std::string email;
    std::string ip;
    std::vector<user_subscription*> subscriptions;   // pointers — see below
};
```

### Profile lifetime — the one gotcha

`ui_set_authenticated` copies the `user_profile`, but the profile holds
**pointers** to its `user_subscription` objects, and those are *not* copied. The
objects you point at must stay alive until you next call `ui_set_authenticated`
or shut the UI down. A subscription on the stack of your login handler will be
gone by the next frame and the UI will read freed memory. Keep them in storage
that outlives the frame — a member, a `static`, or a container you own.

### License-only mode

For loaders with no accounts — the user just redeems a key:

```cpp
ui_set_license_only_mode(g_ui, true);
ui_set_local_account(g_ui, "guest");
ui_set_license_callback(g_ui, on_license);   // fires on redeem
// Populate products with ui_set_authenticated(g_ui, true, &profile) as usual.
```

---

## C API reference

```c
c_loader_ui* create_loader_ui();
void         destroy_loader_ui(c_loader_ui*);

bool ui_initialize(c_loader_ui*, const char* title);
void ui_shutdown(c_loader_ui*);
bool ui_should_run(c_loader_ui*);
void ui_update(c_loader_ui*);
void ui_render(c_loader_ui*);

void ui_set_authenticated(c_loader_ui*, bool auth, user_profile*);
void ui_set_status_message(c_loader_ui*, const char*);
void ui_set_error_message(c_loader_ui*, const char*);
void ui_set_loading(c_loader_ui*, bool);
void ui_set_loading_progress(c_loader_ui*, float);   // 0.0 .. 1.0
void ui_set_local_account(c_loader_ui*, const char* username);
void ui_set_license_only_mode(c_loader_ui*, bool);
void ui_close(c_loader_ui*);

void ui_set_login_callback(c_loader_ui*,      void(*)(const char* user, const char* pass));
void ui_set_register_callback(c_loader_ui*,   void(*)(const char* user, const char* pass, const char* license));
void ui_set_license_callback(c_loader_ui*,    void(*)(const char* user, const char* license));
void ui_set_filestream_callback(c_loader_ui*, void(*)(const char* file_id));
void ui_set_exit_callback(c_loader_ui*,       void(*)());
void ui_set_auth_mode_callback(c_loader_ui*,  void(*)(bool license_only));
```

---

## License

Dear ImGui, bundled under `core/dep/imgui`, is MIT licensed — see its
`LICENSE.txt`. loader_ui itself is © authenticated.club.
