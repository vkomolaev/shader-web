# What's new in Shader Web

## 1.1.0: click ▶ next to `main()` to preview your shader live

*December 29, 2026*

### One-click preview

Click ▶ in the gutter next to `main` or `mainImage`. The fragment shader is drawn right beside your code, without starting your dev server.

It works in GLSL files and in shaders inside JS, TS, JSX, TSX, Vue and HTML.

![The run icon next to main and the live preview beside the code](screenshots/1-live-preview.png)

### Starts from your material

The controls load the values written in your material: numbers, booleans, arrays, `Vector2`, `Vector3`, `Vector4` and `Color`. In the picture above, `uGravity`, `uTilt` and `uDiskSize` come straight from the code. Edit them there and the preview follows.

Values computed at runtime, such as `getSize()`, start from defaults.

### Your own textures

Click **Choose image…** next to a `sampler2D` and pick a PNG, JPEG or WebP of up to 20 MB. You can switch back to the checkerboard anytime.

![An image from disk used as a texture in the preview](screenshots/6-own-image.png)

### IDE color picker

Click a color swatch to pick a color visually. A `vec3` set to a `Color` in the material gets a swatch whatever its name.

![The IDE color picker opened from a color swatch](screenshots/7-color-picker.png)

### Freeze a frame and reset

- **Pause** stops time, so you can tweak the sliders on a still frame.
- **Restart time** starts the animation from zero.
- **Reset values** returns the controls to their initial values.

**Try it now:** update the plugin, open a fragment shader and click ▶ next to `main`. Live preview and WebGL checks are included in the free 7-day trial. Basic GLSL editing stays free.

## 1.0.1

*December 27, 2026*

- Enter in the middle of a `//` comment continues the comment instead of turning the rest into code.
- Enter after an open `{`, `(` or `[` indents the new line, and a typed closing bracket aligns with the line that opened it.

## 1.0.0

*December 26, 2026*

First release: GLSL ES 1.00 and 3.00 editing, Chromium WebGL errors in the editor, three.js `ShaderMaterial` and `#include` support, `uniform` navigation between GLSL and JS/TS, Shadertoy mode and live preview.

---

[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37828-shader-web) · [Watch the 25-second video](https://youtu.be/wEu_tB1iXi8) · [Report a problem or suggest an idea](https://github.com/vkomolaev/shader-web/issues/new/choose)
