# Building the Vulkan project

## What is CMake?

CMake is a cross-platform build system generator. We describe our source files, dependencies, and build requirements in `CMakeLists.txt`. CMake reads this file and generates build files for a tool such as Make or Ninja.

## Building the project

Install the [build prerequisites](../../README.adoc#building), then run these commands from the repository root.

```sh
cmake -S . -B build
cmake --build build
```

The first command reads `CMakeLists.txt` from the repository root (`-S .`), checks for dependencies, and writes the generated build files to `build/` (`-B build`). The second command runs the selected build tool, which invokes the compiler and linker as needed.

After adding, renaming, or removing source files, rerun both commands so CMake updates the source list.

## Finding dependencies

```cmake
find_package(Vulkan REQUIRED)
find_package(glfw3 REQUIRED)
```

In this project, `find_package` searches for Vulkan and GLFW already installed on your system. The `REQUIRED` keyword tells CMake to stop configuration if it cannot find either package. The project downloads two other dependencies, `ae2f/CoreScript` and `aclspv::essential`, through Git.

Once CMake finds both packages, we can refer to the Vulkan loader as `Vulkan::Vulkan` and GLFW as `glfw`. These names identify CMake targets that tell the build tool where to find the headers and which libraries to link. We can use these targets without hardcoding installation paths in `CMakeLists.txt`.

## Linking libraries

CMake builds `LearnVulkan` from the source files in `lib/`.

```cmake
file(GLOB_RECURSE s ${PROJECT_SOURCE_DIR}/lib/*.c*)
add_library(LearnVulkan ${s})
target_link_libraries(LearnVulkan
    PUBLIC Vulkan::Vulkan
    PUBLIC aclspv::essential
    PUBLIC glfw
)
target_include_directories(LearnVulkan
    PUBLIC ${PROJECT_SOURCE_DIR}/inc
)
```

`PUBLIC` makes the library’s dependencies and include path available to every executable that links to `LearnVulkan`.

CMake creates one executable for each subdirectory of `list/` that contains source files.

```cmake
add_executable(${dir} ${s})
target_link_libraries(${dir} PRIVATE LearnVulkan)
```
