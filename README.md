# PCSX2 (`v2.8.2`)

Open-source PlayStation 2 emulator build targeting Windows with Vulkan/Direct3D 11 hardware rendering, automated widescreen patches, and per-game controller mappings.

<p align="center">
  <img width="224" height="224" alt="images1" src="https://github.com/user-attachments/assets/fcbebb11-e94e-428e-a37d-017e7b2823d0" />
<img width="1015" height="653" alt="images2" src="https://github.com/user-attachments/assets/81b35fac-1d6a-48d4-8f06-e19bb3924818" />

</p>

## Getting Started

1. Extract `PCSX2v2.8.2.zip` to a writable directory.
2. Copy your own legally dumped PlayStation 2 BIOS ROM (`4 MiB`) into `./bios/`.
3. Mount an owned ISO/CHD disc image and select Vulkan or DX11 in Graphics Settings.
4. Optionally verify local BIOS dump size before launching (`CMakeLists.txt` + `src/bios_probe.cpp`):
<img width="645" height="475" alt="images3" src="https://github.com/user-attachments/assets/d2b5c707-0c87-463f-ab5d-519a6db41293" />
<img width="503" height="610" alt="images4" src="https://github.com/user-attachments/assets/cf2b48d4-d34a-49f5-af82-4fdf7356915b" />

```bash
cmake -B build && cmake --build build
./build/bios_probe ./bios
```

## Renderer & Compatibility Highlights

| Area | Details |
| --- | --- |
| **GS Backends** | Vulkan and Direct3D 11 internal resolution scaling with widescreen hacks |
| **Disc Images** | Supports ISO, CSO, and compressed CHD images with fast boot |
| **Input & Memory** | SDL gamepad auto-mapping and folder-based virtual memory cards |

<table>
  <tr>
   <img width="722" height="425" alt="images5" src="https://github.com/user-attachments/assets/18fd1f1a-55f0-4eda-9e2b-98e012e71b3b" />

</table>

> [!IMPORTANT]
> No PlayStation 2 BIOS files or commercial game ISOs are distributed here. Supply dumps from your own hardware.

<p align="center">
 <img width="676" height="453" alt="images6" src="https://github.com/user-attachments/assets/35e2008a-d597-4770-a9b3-596cf57914c8" />

