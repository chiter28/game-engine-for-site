# Engine from Scratch

A C++23 and OpenGL game engine, written step by step in the course of the same name.

## License

The engine's own code is under the MIT License, see [LICENSE.md](LICENSE.md).

## Third-party libraries

Each library keeps its own license. License notices are kept in the source files.

| Library | Version | Used for | License | Source |
|---|---|---|---|---|
| [GLFW](https://www.glfw.org) | 3.5.1 | window and input | [zlib/libpng](https://github.com/glfw/glfw/blob/3.5.1/LICENSE.md) | downloaded by CMake |
| [GLAD 2](https://github.com/Dav1dde/glad) | 2.0.8 | OpenGL loader | WTFPL or CC0-1.0; [Apache-2.0](external/glad/LICENSE) for the parts generated from the Khronos specification | `external/glad` |
| `KHR/khrplatform.h` | — | types for the OpenGL headers | MIT-style, © The Khronos Group Inc. | `external/glad/include/KHR` |