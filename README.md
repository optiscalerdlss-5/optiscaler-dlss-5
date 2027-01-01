# optiscaler-dlss-5

Cross-vendor upscaling bridge and configuration suite aligned with **OptiScaler `v0.9.5`** (`Optiscaler_0.9.5-final`), enabling live swapping between **DLSS**, **FSR 3/4**, **XeSS**, and **DLSSG-to-FSR3** frame generation across Direct3D 12 and Vulkan games with an `Insert`-key overlay.
<img width="856" height="358" alt="images1" src="https://github.com/user-attachments/assets/c0b26f62-38c8-4ad4-8001-9a03940e6e9c" />
<img width="739" height="415" alt="images2" src="https://github.com/user-attachments/assets/c8353310-3160-45f9-af0b-8406979a0260" />

## Cross-GPU Upscaler Routing and Frame Generation

- **Unified upscaler swapper**: Accepts native DLSS2+, FSR2+, or XeSS game inputs and routes them to Intel XeSS, AMD FSR 3.1/4, or NVIDIA DLSS backends regardless of GPU vendor.
- **fakenvapi & Reflex translation**: Exposes latency-reduction and frame-pacing signals on AMD and Intel adapters so frame generation remains smooth.
- **Live `Insert` overlay tuning**: Adjust sharpness, RCAS/NIS passes, mipmap LOD bias, and INT8 model presets in real time without restarting the game.
- **Per-title `OptiScaler.ini` profiles**: Clean INI configuration separating upscaler backend, frame-generation mode, and HUD scaling flags.
<img width="739" height="415" alt="images3" src="https://github.com/user-attachments/assets/26e6f196-ee89-40c6-b2d4-c668e380b137" />
<img width="825" height="737" alt="images4" src="https://github.com/user-attachments/assets/4250126c-7d1c-456c-b0b6-a945a8642fc6" />
<img width="1080" height="607" alt="images5" src="https://github.com/user-attachments/assets/6074d367-c25b-44e0-ab76-7cf7ee9d020d" />

## In-Game Overlay Shots and C11 Config Validator


The `files/` folder includes a portable **C11** validator (`src/opti_bridge.h`, `src/opti_bridge.c`, `configs/OptiScaler.ini`) that parses backend enums, verifies Direct3D 12 / Vulkan frame-generation compatibility, and checks sharpness bounds.
<img width="739" height="415" alt="images6" src="https://github.com/user-attachments/assets/12f5dc40-ac12-4a99-bd88-4bd92781417f" />
<img width="739" height="415" alt="images7" src="https://github.com/user-attachments/assets/ee4409be-c4f5-4c76-95d3-b77487838c62" />
<img width="739" height="415" alt="images8" src="https://github.com/user-attachments/assets/e5e86389-0c79-4587-a91b-c410c4c327ae" />
<img width="576" height="324" alt="images9" src="https://github.com/user-attachments/assets/e38a05d9-a1df-49cd-a8bf-bba301d94abd" />
