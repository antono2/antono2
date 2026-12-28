# Anton Oreskin

I’m a software engineer and open-source maintainer. I’ve led a team of four developers and helped clients connect their systems. Today I build games, video software and developer tools in [V](https://vlang.io).

**[Explore the projects and how they work](https://oreskin.de/projects_en.php)** · [Experience and CV](https://oreskin.de/index_en.php) · [Deutsch](https://oreskin.de/index.php)

## What I build

- **[Torus Trooper](https://github.com/antono2/torus_trooper)** is an arcade game for Windows and Linux. Players race through tunnels, customize the controls and share replays.
- **[Vulkan Video player](https://github.com/antono2/v_vulkan_video)** uses the graphics card to play H.264 video. In tests on NVIDIA graphics cards under Linux and Windows, the decoded frames matched FFmpeg’s output exactly.
- **[V tools for Kakoune](https://github.com/antono2/vlang.kak)** let developers navigate code, run tests and debug programs without leaving the editor.
- **[ImGui examples](https://github.com/antono2/v_imgui_examples)** show how to build interactive interfaces, from a plotting dashboard to an audio playground.

## How the pieces fit together

**Video playback.** [minimp4](https://github.com/antono2/minimp4) reads the MP4 file, [h264](https://github.com/antono2/h264) identifies how the frames are encoded, and [Vulkan](https://github.com/antono2/vulkan) gives the player access to the graphics card’s video decoder.

**Interactive applications.** [GLFW](https://github.com/antono2/glfw) handles windows and input, [ImGui](https://github.com/antono2/imgui) provides controls and charts, and [Audio](https://github.com/antono2/audio) plays and positions sounds in 3D.

**Computing and memory.** [OpenCL](https://github.com/antono2/opencl) runs calculations in parallel. [Memory](https://github.com/antono2/memory) helps applications reuse blocks of memory, and the [Vulkan memory allocator](https://github.com/antono2/vulkan_memory_allocator) manages memory on the graphics card.

**Developer tools.** The [Vulkan generator](https://github.com/antono2/v_vulkan_bindings) and [OpenCL generator](https://github.com/antono2/v_opencl_bindings) turn official specifications into code that V developers can use.

[Support the projects](https://oreskin.de/dono_en.php)
