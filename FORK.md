# About this fork

This branch, `shader-effect`, keeps a fixed copy of Slint with the experimental
`ShaderEffect` element from [slint-ui/slint#15451](https://github.com/slint-ui/slint/pull/15451),
taken at commit `8bc79561a992e4c2b52f443d35c1a3257fd011a6`.

The element is the work of the Slint authors and that PR's contributors. This fork adds only this file.
Slint's licence terms apply unchanged; see `LICENSE.md`.

## Use it

```toml
[dependencies]
slint = { git = "https://github.com/jeffreycepillo/slint", rev = "8bc79561a992e4c2b52f443d35c1a3257fd011a6", default-features = false, features = ["compat-1-18", "std", "backend-winit", "renderer-femtovg-wgpu"] }

[build-dependencies]
slint-build = { git = "https://github.com/jeffreycepillo/slint", rev = "8bc79561a992e4c2b52f443d35c1a3257fd011a6" }
```

`build.rs`:

```rust
fn main() {
    slint_build::compile("ui/slint-project.json").unwrap();
}
```

`ui/slint-project.json` turns the experimental element on:

```json
{ "edition": "1.20", "main": "app.slint", "experimental-features": ["shader-effects"] }
```

## Shader

```slint
ShaderEffect {
    fragment-shader: @shader-url("gray.wgsl");
    Text { text: "Hello"; }
}
```

```wgsl
fn effect(pos: vec2<f32>) -> vec4<f32> {
    let c = sample_element(content, pos);
    return vec4(vec3(dot(c.rgb, vec3(0.2126, 0.7152, 0.0722))), c.a);
}
```

Guide: `docs/astro/src/content/docs/guide/experimental/shader-effect.mdx`.

## Drawing from Rust

There is no `Canvas` element. Bind an `Image` to a callback and draw into a pixel buffer:

```slint
pure callback paint(width: int, height: int, time: float) -> image;
Image { source: root.paint(self.width / 1phx, self.height / 1phx, root.time); }
```

This draws on the CPU, so large animated areas are slow.

## Limits

- Shaders run only with FemtoVG or Skia on wgpu. Other renderers show the children unchanged.
- The PR is a draft and its syntax may change. This branch does not follow it.
- Tested on macOS (Apple M1, Metal) with FemtoVG only.

## Updating

To move to a newer state of the PR, fetch `pull/15451/head` from `slint-ui/slint`,
push it to a new branch here, and change `rev` in your `Cargo.toml`.
