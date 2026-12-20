# OpenGL in Rattle

OpenGL 3.3 Core support for the [Rattle](https://github.com/anthropics/rattle) programming language: raw FFI declarations, OpenGL constants, RAII-safe wrappers, a GLFW windowing/context layer, and runnable examples.

Rattle currently targets x86-64 Linux only, so this project targets Linux desktops (X11/Wayland with GLFW and Mesa or a vendor driver).

## Highlights

- **`opengl` crate**
  - `ffi`: raw `unsafe extern "C"` declarations and GL primitive types mirroring `glcorearb.h`;
  - `consts`: OpenGL 3.3 Core constants (primitives, state, buffers, shaders, textures, framebuffers, queries, sync);
  - safe wrappers:
    - `Shader` / `ShaderKind`: compiles GLSL, returns the driver info log on failure, calls `glDeleteShader` on drop;
    - `Program` / `Uniform`: links vertex/fragment (or any number of) shaders and exposes typed uniform setters (scalars, vectors, arrays, `mat2/3/4`);
    - `Buffer`: VBO/EBO/UBO creation, uploads, sub-region updates, and size queries;
    - `VertexArray`: VAO management, floating-point and integer attribute formats, instancing divisors, and draw helpers;
    - `Texture`: texture parameters, RGBA8 uploads/updates, and mipmap generation;
    - `Framebuffer` / `Renderbuffer`: offscreen attachments, completeness checks, and blits;
    - `state`: `viewport`, `clear_color`, `clear`, `enable/disable`, `depth_test`, `cull_face`, `blend`, `draw_arrays`, `draw_elements`, `read_pixels`, `get_string`, and more;
    - `error`: `get_error()` / `check_error()` and the `GlError` enum.
- **`glfw` crate**
  - `init()` (calls `glfwTerminate` on drop) and `Glfw::create_window()` (requests an OpenGL 3.3 Core Profile context automatically);
  - `Window`: `make_context_current`, `swap_buffers`, `should_close`, `set_vsync`, `framebuffer_size`, `key_pressed`, `cursor_pos`, `get_proc_address`, and more; calls `glfwDestroyWindow` on drop;
  - constants for common keys, window hints, and error codes, plus global helpers such as `poll_events`, `time`, and `swap_interval`.
- **Examples**
  - `examples/triangle`: a rotating colored triangle (shaders, VAO/VBO, a uniform, and an animation loop);
  - `examples/cube`: a rotating cube (index buffer, depth testing, face culling, and an orthographic projection matrix uniform).

## Repository Layout

```
.
├── MODULE.bazel            # Bazel module (depends on Rattle at ../rattle/rattle)
├── .bazelrc / .bazelversion
├── opengl/
│   ├── BUILD.bazel         # rattle_library + system -lGL
│   └── src/
│       ├── lib.rt          # crate root (#![dialect(Rust)])
│       ├── ffi.rt          # raw FFI
│       ├── consts.rt       # OpenGL constants
│       ├── error.rt
│       ├── state.rt
│       ├── shader.rt
│       ├── program.rt
│       ├── buffer.rt
│       ├── vertex_array.rt
│       ├── texture.rt
│       └── framebuffer.rt
├── glfw/
│   ├── BUILD.bazel         # rattle_library + system -lglfw
│   └── src/lib.rt
└── examples/
    ├── triangle/
    │   ├── BUILD.bazel
    │   └── src/main.rt
    └── cube/
        ├── BUILD.bazel
        └── src/main.rt
```

## Requirements

1. **A bootstrapped Rattle compiler**

   This project expects the Rattle clone to live next to this repository at `../rattle` (the Rattle module root is `../rattle/rattle`, matching Rattle's own `rattle/tests/outside` convention):

   ```sh
   git clone https://github.com/anthropics/rattle ../rattle
   cd ../rattle/rattle
   (cd ../antt && rustup target add x86_64-unknown-linux-musl)
   ./bootstrap.sh
   ```

   Bootstrapping takes a while (Rattle's README estimates four to six hours on a 12-core machine); see the Rattle README and `rattle/docs/BY_HAND.md` for details. Make sure `bazel` (9.3.1, available through Bazelisk) and the bfd linker are available (Rattle's build configuration uses `-fuse-ld=bfd`, provided by `binutils` on Debian/Ubuntu).

   If your Rattle clone lives elsewhere, update:

   - `local_path_override(module_name = "rattle", path = "...")` in `MODULE.bazel`;
   - the `try-import %workspace%/../rattle/rattle/user.bazelrc` path in `.bazelrc` (optional).

2. **GLFW 3 and OpenGL development libraries**

   Debian/Ubuntu:

   ```sh
   sudo apt-get install -y libglfw3-dev libgl1-mesa-dev libgl1-mesa-dri \
       libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxi-dev
   ```

   Fedora:

   ```sh
   sudo dnf install -y glfw-devel mesa-libGL-devel mesa-dri-drivers
   ```

   This project links directly against the system `libglfw.so` (`-lglfw`) and `libGL.so` (`-lGL`).

## Build and Run

From the repository root:

```sh
# Optional: verify the two libraries compile first
bazel build //opengl //glfw

# Run the examples
bazel run //examples/triangle
bazel run //examples/cube
```

Both examples open a 900x600 window; press `Esc` or close the window to exit. On a headless machine you can run them with Xvfb and Mesa llvmpipe:

```sh
xvfb-run -a -s "-screen 0 1024x768x24" bazel run //examples/triangle
```

## Quick Start

```rust
#![dialect(Rust)]

use glfw;
use opengl::{Buffer, Program, Shader, ShaderKind, VertexArray, ARRAY_BUFFER, STATIC_DRAW};

const VERTEX_SHADER: &str = "\
#version 330 core
layout (location = 0) in vec2 a_pos;
void main() {
    gl_Position = vec4(a_pos, 0.0, 1.0);
}
";

const FRAGMENT_SHADER: &str = "\
#version 330 core
out vec4 frag_color;
void main() {
    frag_color = vec4(1.0, 0.5, 0.2, 1.0);
}
";

fn main() {
    let library = glfw::init().expect("failed to initialize GLFW");
    let window = library
        .create_window(800, 600, "OpenGL in Rattle")
        .expect("failed to create window");
    window.make_context_current();

    let vs = Shader::compile(ShaderKind::Vertex, VERTEX_SHADER).expect("vertex shader failed");
    let fs = Shader::compile(ShaderKind::Fragment, FRAGMENT_SHADER).expect("fragment shader failed");
    let program = Program::link(&vs, &fs).expect("program link failed");

    let vao = VertexArray::new();
    vao.bind();
    let vbo = Buffer::new(ARRAY_BUFFER);
    vbo.set_data_f32(&[-0.5, -0.5, 0.5, -0.5, 0.0, 0.5], STATIC_DRAW);
    vao.set_attribute_f32(0, 2, 2 * 4, 0, false);

    while !window.should_close() {
        opengl::clear_color(0.07, 0.08, 0.11, 1.0);
        opengl::clear(opengl::COLOR_BUFFER_BIT);
        program.use_program();
        vao.draw_arrays(opengl::TRIANGLES, 0, 3);
        window.swap_buffers();
        glfw::poll_events();
    }
}
```

See `examples/triangle/src/main.rt` and `examples/cube/src/main.rt` for complete programs.

### Error Handling

- Shader compilation and program linking return `Result<T, String>` containing the driver info log;
- `Program::uniform("name")` returns an inactive handle (`is_active() == false`) when the name does not exist or was optimized out; subsequent setters are silently skipped;
- Runtime OpenGL errors are available through `opengl::get_error()` (reads and clears one error flag) or `opengl::check_error()`;
- Failed GLFW calls return `GlfwError { code, message }`; use `description()` for a complete message.

## Design Notes

### Why Rattle's Rust Dialect

Rattle supports `#![dialect(Rust)]`: code is written with Rust 2024 syntax and the Rust type system, automatically gets memory-safety guarantees, and does not need handwritten AnTT contracts and proofs for every function. The core of an OpenGL wrapper is FFI, resource lifetime management, and a few pointer conversions, so the Rust dialect lets us stay inside the Rattle toolchain (Bazel rules, `std`, compiler) while focusing on API design.

Because there are `extern "C"` calls, Rattle treats foreign contracts as axioms, and the graphics driver itself is outside the verified boundary. Therefore the Bazel rules for `opengl`, `glfw`, and the examples set `proved = False` and do not generate formal proofs (type checking and compilation still run in full). If you later want to verify pure computational parts (for example matrix math or a resource state machine), you can move them into a separate pure-Rattle module and prove that module on its own.

### Resource Lifetimes

- `Shader`, `Program`, `Buffer`, `VertexArray`, `Texture`, `Framebuffer`, and `Renderbuffer` release their underlying OpenGL objects in `Drop`;
- Creating and destroying these objects requires the corresponding OpenGL context to be current. Declare `Glfw` first, then `Window`, then GL resource objects; Rust's reverse drop order guarantees that GL resources are released before the window and the window before GLFW terminates;
- The wrappers assume the caller has made a context current with `window.make_context_current()` and do not check which context owns an object.

### Linking

`opengl` links directly against the system `libGL` (`cc_deps = [":gl"]`, `linkopts = ["-lGL"]`), and `glfw` links `libglfw` (`-lglfw`). Each example binary sets `cc_deps = []`, which Rattle requires for programs that depend on crates calling foreign code (link flags are forwarded through the dependency shims).

The wrappers only use OpenGL 3.3 Core entry points, which are exported by `libGL.so` on Linux, so no runtime loading is needed. To load extension functions, use `glfw::proc_address("glSomeExtension")` or `window.get_proc_address(...)` to get an `Option<extern "C" fn()>`; Rattle does not support `#[link_name]`, so combine it with `std::mem::transmute` to obtain a typed function pointer, or add glad/GLEW as a C dependency via `cc_deps`.

### Scope and Limitations

- The wrappers target OpenGL 3.3 Core Profile; `ffi` also declares some 4.x entry points (such as `glTexStorage2D`, query objects, and sync objects), but they have no high-level wrappers and require driver support;
- Not yet provided: an extension loader, high-level UBO/SSBO wrappers, compute shader dispatch, debug output callbacks (`KHR_debug`), and shared multi-context resource management;
- The GLFW wrapper covers windows, contexts, common input, and timing; callbacks (`glfwSetKeyCallback`, etc.) and monitor enumeration are not yet wrapped;
- Threading: as with OpenGL/GLFW itself, a context can be current on only one thread at a time; wrapper objects are not `Send`/`Sync` (Rattle is non-`Sync` by default), so sharing across threads requires caller-side synchronization.

## Verification Status

This repository was written in a Windows development environment. The Rattle compiler only supports x86-64 Linux, and the first bootstrap takes a long time, so **`bazel run` has not yet been executed in a real Rattle + Bazel environment**.

Verification performed:

- `opengl/src/*.rt`, `glfw/src/lib.rt`, and both examples were copied into equivalent Rust 2024 sources (only removing `#![dialect(Rust)]`) and checked in a temporary Cargo workspace with `cargo check --workspace --all-targets`: all passed with no errors (only style warnings such as `non_upper_case_globals` for GL constant names like `FLOAT_MAT2x3`);
- The Rattle repository sources were consulted to confirm the `std` APIs used (`CString`/`CStr`, `std::ptr::without_provenance`, `std::mem::size_of`, `Vec::as_mut_slice`, `slice::as_ptr/as_mut_ptr`, `String::from_utf8_lossy`, etc.), Bazel rule attributes (`proved = False`, `cc_deps`, `root = src/lib.rt`, etc.), and the external-module setup used by `tests/outside`.

The first build on Linux may require small adjustments if Rattle's dialect differs from standard Rust in any detail or if Bazel rules have changed.
