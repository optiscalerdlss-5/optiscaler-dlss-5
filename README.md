<img width="960" height="564" alt="images4" src="https://github.com/user-attachments/assets/9971ea6e-3407-44d7-aba5-c97630c1e9a6" /># ViceHook-GTA6

Offline story-mode script runtime and `.asi` plugin host (`v0.39.0`) written in **C++20** for *Grand Theft Auto VI* PC compatibility layers (`VIctory`, `VODKA`, `larp`, `Darner`), bundling **ViceMenu** (`F4`), Lua hot-reload via Garage `1.2.0`, and a live native call tracer.
<img width="1280" height="640" alt="images1" src="https://github.com/user-attachments/assets/da03802a-9ecb-45e7-87a4-0314f90cdb30" />
<img width="960" height="564" alt="images2" src="https://github.com/user-attachments/assets/89977e6a-d640-4d23-9016-502863ccb544" />

## Story-Mode Script Host and Native Call Registry

- **Multi-runtime plugin loading**: Discovers C/C++/Rust `.asi` modules alongside hot-reloadable Lua, Luau, and VISE scripts inside the offline story-mode directory.
- **Native hash dispatch table**: Maps thousands of verified game native hashes with type-safe argument marshaling and per-frame tick scheduling.
- **ViceMenu trainer overlay**: Toggleable `F4` / controller menu providing vehicle spawning, weather control, time-scale tuning, and free-camera utilities.
- **Conformance & diagnostics suite**: Ships with `ViceHook-conformance-0.39.0` checks and structured console logging for plugin authors.
<img width="960" height="564" alt="images3" src="https://github.com/user-attachments/assets/6df04c2e-fbec-4bb0-98bf-cfcfe48d9d2c" />
<img width="960" height="564" alt="images4" src="https://github.com/user-attachments/assets/579f50cb-2093-412c-bc22-abc41e00e262" />

## In-Game Overlay Captures and C++20 Bridge Source


The `files/` folder contains the C++20 `vice_bridge` runtime host (`CMakeLists.txt`, `include/vice_bridge.hpp`, `src/vice_bridge.cpp`, `src/main.cpp`) demonstrating hash lookup, plugin lifecycle registration, and hot-reload state transitions.


<img width="960" height="517" alt="images5" src="https://github.com/user-attachments/assets/b7d2fbc7-e600-413f-b813-8a90f6901563" />
