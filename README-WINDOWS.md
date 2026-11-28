# WaylandCraft — Windows (Win32) port

This is a Windows build of WaylandCraft 2.1.0 for Minecraft **26.1.2 / Fabric / Java 25**.

The original mod embeds a Linux-only native library (`libwaylandcraft-*.so`) built around the
Wayland compositor `smithay`. Windows has no Wayland/DRM/EGL surface model, so a simple
`.so` → `.dll` rename is impossible. This port keeps the upstream 26.1.2 Java code and
replaces the native side with the Win32 backend from the `WindowMod` fork
(JarvisProduction): real HWNDs are captured with GDI/WGC, injected input uses Win32 messages,
and Start Menu entries are exposed through the existing desktop-entry API.

See `CHANGELOG.md` for the full list of port changes.

## What was changed

- `native/` replaced by the WindowMod Win32 backend (Rust).
- `WaylandCraftBridge`:
  - loads `libwaylandcraft.dll` from the JAR on Windows;
  - skips EGL/dmabuf discovery and passes null dmabuf feedback to native code;
  - starts the Win32 backend with `init(0, 0)` and supplies the LWJGL window HWND;
  - maps `dispatchClients()` to native `update()` and makes display-flush/dmabuf hooks no-ops.
- `WLCSurface`: added a compatibility stub for the JNI method table.
- `build.gradle`: packages `waylandcraft.dll` as `/libwaylandcraft.dll` inside the JAR.
- `fabric.mod.json`: version `2.1.0+windows`, Windows backend credit.
- Native window handling fixes:
  - apps are launched on the **visible** desktop, then immediately made layered,
    nearly transparent (`alpha=1`) and click-through. This keeps DWM compositing
    them so Windows Graphics Capture receives live frames — moving them to
    `-32000` or behind Minecraft made DWM stop presenting frames and left a
    frozen `PrintWindow` image (the Geometry Dash freeze).
  - the WGC no-frame fallback threshold is 250 polls, the desktop of each target
    is detected before binding the capture thread, and a null `S_OK` frame is no
    longer logged as an error. The fallback now retries WGC every 5 seconds, and
    Chromium windows are never pushed back to `-32000` by the off-screen scanner
    (that killed WGC frames and left a frozen image).
  - repeated small fixes from a code audit: no activation handshake on keyboard
    input, no UIA `SetFocus` on either input path, horizontal wheel uses
    `WM_MOUSEHWHEEL`, visible-desktop Chromium clicks use the top-level HWND,
    secondary Steam libraries are recognised, reassigning a HWND resizes its
    buffer, and hidden-desktop detection is O(1).
  - Chrome and other browsers are discovered from their standard install paths
    and given a dedicated profile, so launching one creates an instance the mod
    can capture instead of handing off to an existing desktop browser. Chrome
    proxy stubs (`chrome_proxy.exe`, `msedge_proxy.exe`) resolve to the real exe.
  - click delivery reports whether UIA actually acted: real controls use UIA
    `Invoke`/`Select`/`Toggle`/`Expand`/Legacy `DoDefaultAction`, while text,
    canvases, videos and web games fall through to a real mouse message. This
    fixes apps that looked dead (e.g. clicks inside Eaglercraft in Chrome) and
    avoids double-firing on buttons. `SetFocus` remains disabled everywhere.
    The `ControlType` table now uses the real `UIAutomationClient.h` IDs
    (`Button=50000`, `ListItem=50007`, `DataItem=50029`, `Pane=50033`), so taskbar
    buttons and desktop icons are no longer misclassified as non-interactive.
    Non-actionable hosts (Pane/Document/Group) are searched for a real child
    control instead of returning early, and desktop/taskbar `SysListView32`
    hosts now get the UIA path too (the posted click alone was ignored there).
  - Two shell pseudo-apps, **Desktop** and **Taskbar**, appear in the app
    launcher. They adopt the already-running shell windows (`Progman` and the real
    `Shell_TrayWnd`) instead of starting Explorer. Both use primary-monitor WGC: the
    taskbar is cropped to the work-area strip (Windows Graphics Capture refuses
    `Shell_TrayWnd` directly), and the desktop uses the full monitor so apps launched from
    a desktop icon or taskbar button appear **inside the desktop view instead of as
    floating windows**. Input is hit-tested against the real app window under the cursor
    (skipping Minecraft and the shell windows). Clicks on an in-desktop app or on a taskbar
    buttons keep the normal UIA/`PostMessage` path — injecting real mouse input does not work
    because Minecraft holds mouse capture, so it would starve the Java input bridge. Title-bar
    drag, border resize, minimize/maximize/close are handled synthetically with
    `WM_NCHITTEST` + `SetWindowPos`/`ShowWindow`, so those gestures work without ever making
    Minecraft click-through. Minecraft is marked
    `WDA_EXCLUDEFROMCAPTURE` while a monitor-backed shell view is active and that flag is
    restored on shutdown. Opening a shell view while Minecraft is in exclusive F11
    fullscreen first switches the game to a borderless window of the same size;
    DWM then composites the desktop again, so the captured view shows the real
    wallpaper/apps instead of a flat gray frame. The (possibly recreated) HWND is
    re-registered with the native backend after the switch.
  - The app launcher now shows a real icon for every entry. Windows executables,
    `.lnk` shortcuts, registry `DisplayIcon` values and `.exe` files selected in the
    picker are rasterised once through `SHGetFileInfoW`/GDI into cached PNGs under
    `%LOCALAPPDATA%\Temp\waylandcraft-icons`, because the Java icon renderer only
    accepts PNG/SVG. All launcher text is in English.
  - App discovery was widened beyond the Start Menu: it also scans the registry
    Uninstall keys and the common Program Files / WindowsApps roots (with setup,
    redistributable and SDK noise filtered out). Categories **Internet** and **Other**
    collect the extra entries. Paint resolves to the Windows 11 App Paths alias
    (`%LOCALAPPDATA%\Microsoft\WindowsApps\mspaint.exe`) when the old System32
    executable is absent, so it is no longer missing.
  - Two more launcher tools: **Select .exe...** opens an in-game file browser (it does
    not steal Minecraft focus) to pick any executable, and the **Open windows** category
    lists already-running windows. Clicking an open window adopts its existing HWND
    instead of launching a second copy, and parks it with the same layered/transparent
    technique used for mod-launched apps.
  - Executables chosen in **Select .exe...** are saved to
    `waylandcraft/custom_apps.txt` in the profile. They reappear in the launcher's
    **My apps** category after the app or the game is closed. The app list uses larger
    rows and wider gaps so icons are not cramped together. The category selector is
    sized to all of its columns, so category icons never cover app names.
  - A new setting, **Show mouse cursor in capture** (title screen or pause menu →
    *waylandcraft* → Settings), bakes the Windows pointer into WGC frames so you can
    see where you are clicking inside the captured desktop/taskbar/apps. It takes
    effect immediately on running capture sessions and defaults to off.
  - Four optional visual/audio effects were added, each with its own English toggle in
    the same settings screen. All default to off:
    - **Curved ultrawide screens** subdivides each window display into 32 vertical
      slices and bends the outer slices backwards along the display normal. This makes
      a very wide monitor wrapped around the player look natural instead of flat. The
      clickable hitbox raycasts against those same slices, so clicking follows the
      visible curve.
    - **Jelly window effect** adds a spring-like lag to those slices while a window is
      being moved; edge columns trail more than the centre and settle independently.
      It can be used alone or together with the curved-screen option.
    - **Colored window borders** draws an outline around a display using the colour and
      thickness stored on its window item. The outline follows the curved/jelly mesh,
      not the old flat rectangle. Shift + right-click a hovered display to open the
      border editor; colours can be entered as `#RRGGBB` or three RGB bytes. The style
      is saved with the item and survives reloads.
    - **Spatial app audio** captures each app's sound separately with Windows process
      loopback (WASAPI), downmixes it to mono, and plays it through an OpenAL source
      positioned at the app's window in the Minecraft world. Distance, camera orientation
      and simple block occlusion change the gain, so sounds come from where the window is.
      Capture starts only for displays that are actually present and stops when a window
      disappears or the setting is turned off. Process loopback needs Windows 10 version
      2004 or newer and an app that outputs audio. Native capture failures are reported in
      `logs/latest.log` as `Spatial audio status: ...` every few seconds while the option
      is enabled, so a silent or unsupported app can be told apart from a missing window.
  - The experimental floating taskbar and floating Minecraft menu modes were removed;
    Minecraft's own screens stay in their normal 2D layout.
  - **Show mouse cursor in capture** now draws a glowing pointer directly on whichever
    captured window the camera is looking at. It keeps following the camera while an item
    is held or a window is being dragged, so the pointer no longer freezes or disappears
    when moving the view. Windows Graphics Capture still receives the setting too.
  - Two new optional effects, both with English toggles in the same settings screen:
    - **Cursor motion trail** leaves a short fading cyan trail behind the pointer on the
      captured surface, making camera movement easy to read.
    - **Highlight hovered windows** pulses a cyan outline around the window display under
      the camera, on top of any saved coloured border style.

## Build

Prerequisites: JDK 25, Rust (MSVC target), Visual Studio Build Tools with *Desktop development
with C++*, and the Gradle wrapper (downloaded automatically).

```bat
cd native
cargo build --release --target x86_64-pc-windows-msvc
cd ..
gradlew.bat build
```

Output: `build/libs/waylandcraft.jar` (the mod metadata reports version `2.1.0+windows`).

## Install

In your Modrinth profile `wayland windows` (Minecraft 26.1.2, Fabric):

1. Install **Fabric API** for 26.1.2.
2. Copy the built JAR into the profile's `mods` folder.
3. **Iris** is optional but recommended; the original shader compatibility is retained.
4. Use Java 25.

In game: **V** opens the app launcher, **G** captures keyboard input (Esc releases),
**B** opens the window manager, **Alt+Q** toggles hard keyboard/mouse capture.

Native diagnostics are written to `windowmod_native.log` in Minecraft's working directory
(the profile folder when launched from Modrinth).

## Verification

Tested with Minecraft `26.1.2`, Fabric Loader `0.20.1`, Fabric API `0.147.0+26.1.2` and Java 25:

- Fabric detects `waylandcraft 2.1.0+windows`.
- `/libwaylandcraft.dll` is loaded from the JAR.
- Native log reports `Initialized successfully`, the LWJGL HWND is supplied, and the hidden
  `WindowModDesktop` is created.
- Clicking a captured window delivers UIA actions to real controls **without** stealing focus:
  the activation handshake (`WM_ACTIVATE`/`WM_SETFOCUS`) was removed and UIA `SetFocus` is
  disabled. UIA actions are synchronous — the render thread waits for the UIA worker
  to finish — so Minecraft's foreground is re-asserted *after* the app reacted instead of
  racing it; this prevents rapid clicks from dropping the game to the taskbar. If UIA does
  not act (text, canvas, video, web game), the click is delivered as a real mouse message.
- Chrome appears in the launcher and launches into a capturable window. Browser discovery
  and the proxy-stub rewrite were verified in the native log; clicking inside the captured
  Chrome page no longer leaves Minecraft's foreground.
- Steam games appear in the launcher: Windows `.url` (InternetShortcut) entries with a
  `steam://rungameid/<id>` target are resolved through `steamapps/appmanifest_<id>.acf` to
  the real game executable and launched directly. Verified with Geometry Dash (app 322170)
  and Garry's Mod (app 4000).
- Captured app windows stay invisible on the real desktop but keep producing WGC frames:
  the native log contains `Made VISIBLE-desktop HWND ... layered/transparent for WGC` and
  no `WGC returned None 250 times ... falling back to PrintWindow` line for those app
  windows. Verified with Notepad; Geometry Dash's own executable currently exits immediately
  with code 1 on this test machine (it also fails when started from Steam itself), so the
  game-specific visual check could not be repeated here.
- The **Desktop** and **Taskbar** launcher entries were verified in the
  native log: they adopt `Progman` / `Shell_TrayWnd`, open full-monitor / cropped-monitor WGC,
  and publish `first shell frame ... 1920x1080` / `1920x40`. Static shell surfaces never fall
  back to `PrintWindow` on a quiet frame. Apps opened from either shell view stay inside the
  captured desktop instead of becoming separate floating toplevels.
- The game exits cleanly (native shutdown hook runs).

## License

GPL-3.0, same as upstream. The Win32 backend comes from the GPL-3.0 WindowMod fork;
both source trees are credited in `fabric.mod.json`.
