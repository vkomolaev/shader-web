# Shader Web for WebStorm

GLSL editor with one-click ▶ live preview for WebStorm and three.js, with the uniform values from your material.

Works in `.glsl` files and inline JS, TS, JSX, TSX, Vue, and HTML shaders, and checks them against your project's three.js version with real Chromium WebGL.

GLSL editing is free. Shader checks and live preview require a trial or a paid license.

**[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/37828-shader-web)**

[![The run icon next to main and the live preview beside TypeScript code](screenshots/1-live-preview.png)](https://youtu.be/wEu_tB1iXi8)

*Click ▶ next to `main`, then move the sliders: the picture changes next to your code. [Watch the 25-second video](https://youtu.be/wEu_tB1iXi8) (recorded in 1.0).*

**What's new in 1.1:** ▶ next to your shader, values from the material, the IDE color picker, your own images for `sampler2D`, and pause and reset. [See what's new with screenshots](WHATS_NEW.md).

> [!NOTE]
> This repository is for documentation and bug reports. It does not contain the plugin's source code. Found a bug or have an idea? [Open an issue](https://github.com/vkomolaev/shader-web/issues/new/choose).

## Features

- **Live preview:** click ▶ next to `main` to see the fragment shader next to your code, with sliders, checkboxes, a color picker and your own textures. The controls start from the values in your material. Previews Shadertoy-style `mainImage` shaders too. See [what the preview shows](#why-does-the-preview-look-different-from-my-scene).
- **WebGL errors in the editor:** vertex and fragment shaders are compiled and linked in the IDE's built-in Chromium browser, in shader files and inside JavaScript, TypeScript, JSX, TSX, Vue and HTML.
- **three.js and React Three Fiber:** `ShaderMaterial` is checked with the `three` version from your `node_modules`, including `defines` and `glslVersion`.
- **`#include`:** three.js chunks, project files and packages such as `lygia`, with navigation and the included code on hover.
- **Uniform links:** go between a GLSL `uniform` and `uniforms: { … }` in JS/TS, and see a warning when the material does not set it.

![A warning about a uniform that the material does not set](screenshots/4-uniform-typo.png)

*A typo: the material sets `uSpeed`, the shader reads `uSped`.*

![A WebGL error underlined inside a glsl string](screenshots/2-webgl-error.png)

*A WebGL error inside a `/* glsl */` string.*

<details>
<summary>See more screenshots</summary>

![The IDE color picker opened from a color swatch](screenshots/7-color-picker.png)

*The IDE color picker for a color uniform.*

![An image from disk used as a texture in the preview](screenshots/6-own-image.png)

*Your own image for a `sampler2D`.*

![Completion of three.js chunk names and the code of a chunk](screenshots/3-three-chunks.png)

*Names of three.js chunks after `#include <` and the code of a chunk.*

![A Shadertoy-style shader with its preview](screenshots/5-shadertoy.png)

*A Shadertoy-style `mainImage` shader that follows the mouse.*

</details>

## Requirements

- WebStorm 2026.3, or another JetBrains IDE 2026.3+ with the JavaScript plugin (except Rider).
- For checks and preview: the **Web Browser (JCEF)** plugin enabled and a GPU with WebGL.
- Tested on macOS and Windows. Not yet tested on Linux.

> [!IMPORTANT]
> Disable other GLSL plugins first: they cannot run together with Shader Web.

## Getting started

1. In **Settings | Plugins**, disable other GLSL plugins if you have them.
2. Install [Shader Web](https://plugins.jetbrains.com/plugin/37828-shader-web) from the **Marketplace** tab and restart the IDE.
3. Run **Tools | Check WebGL Support**. The report should start with `OK`. This works without a license.
4. Open a shader file or a three.js material, for example this one:

   ```ts
   import { Color, ShaderMaterial } from 'three';

   const material = new ShaderMaterial({
     uniforms: {
       uTime: { value: 0 },
       uSpeed: { value: 1.5 },
       uColor: { value: new Color('#ff8a3d') },
     },
     vertexShader: /* glsl */ `
       varying vec2 vUv;
       void main() {
         vUv = uv;
         gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
       }
     `,
     fragmentShader: /* glsl */ `
       uniform float uTime;
       uniform float uSpeed;
       uniform vec3 uColor;
       varying vec2 vUv;
       void main() {
         float wave = 0.5 + 0.5 * sin(vUv.x * 12.0 + uTime * uSpeed);
         gl_FragColor = vec4(uColor * wave, 1.0);
       }
     `,
   });
   ```

   The preview takes `uSpeed` and `uColor` from the material and runs `uTime` by itself.

5. To enable shader checks and live preview, click **Start trial or activate…** in the notification that appears, then start a free trial or activate your license.
6. Click ▶ next to `main` in a fragment shader, or right-click inside it and choose **Preview Shader**.

**Already have another GLSL plugin and see a conflict?** Disable the other one, make sure Shader Web is enabled, and restart the IDE.

## FAQ

### My shader is not highlighted

Mark the string in any of these ways:

```ts
const a = /* glsl */ `void main() {}`;

const b = glsl`void main() {}`;

// language=GLSL
const c = `void main() {}`;
```

Shaders in three.js and React Three Fiber materials are found without a mark.

### There are no errors in a broken shader

Hover the start of the shader or the `${…}` expression. If it says **Not checked**, the reason is there: for example, the value of a `define` or of `${…}` is unknown, or the code depends on the three.js scene.

Checks need a license or an active trial.

### "Shader checking is unavailable"

The IDE browser did not start or WebGL does not work in it. Run **Tools | Check WebGL Support** and attach the report to your issue.

If there is no such command in **Tools**, enable **Web Browser (JCEF)** in **Settings | Plugins** and restart the IDE.

### Why does the preview look different from my scene?

The preview draws only the fragment shader on a flat rectangle, not your three.js scene:

- Your vertex shader, geometry, lights and camera are not used. `vUv` goes from 0 to 1 across the picture.
- Every `sampler2D`, including Shadertoy channels, shows a checkerboard until you click **Choose image…** and pick a file.
- Uniform values are read from the material only when they are written there directly: numbers, booleans, arrays, vectors and `Color`. Values computed at runtime start from defaults. Change them with the controls under the picture.
- Time, resolution and mouse are [filled in by name](#which-uniforms-does-the-preview-fill-in).
- Shadertoy buffers and multipass shaders are not supported.

### Which uniforms does the preview fill in?

Both the name and the type must match:

| Value | Names | Types |
| --- | --- | --- |
| Time in seconds | `time`, `uTime`, `u_time`, `iTime` | `float` |
| Picture size in pixels | `resolution`, `uResolution`, `u_resolution`, `iResolution` | `vec2`, `vec3` |
| Mouse position in pixels | `mouse`, `uMouse`, `u_mouse`, `iMouse` | `vec2`, `vec4` (as in Shadertoy) |

The Shadertoy uniforms `iTimeDelta`, `iFrame`, `iFrameRate`, `iDate`, `iSampleRate`, `iChannelTime` and `iChannelResolution` are filled in too.

### An `#include` is not found

Three.js chunks are read from `node_modules/three`, so install your packages first. Paths are searched next to the shader and then in `node_modules`. Path aliases from `tsconfig.json` or Vite are not read.

## Privacy

Shaders are compiled and drawn on your computer. The plugin itself makes no network requests and sends no telemetry.

If the plugin crashes or freezes the IDE, the IDE can send an error report (stack trace or thread dumps, OS, IDE and plugin versions) to JetBrains Marketplace, where the plugin's author can read it. It is sent automatically only if you enabled automatic error reports in the IDE; otherwise the IDE asks you first.

## License

Shader Web is free to install. Some features need a paid license:

| Feature | Free | Paid |
| --- | :-: | :-: |
| Highlighting, comments and bracket matching | ✓ | ✓ |
| Completion of built-in and local names, documentation, go to declaration | ✓ | ✓ |
| Live templates | ✓ | ✓ |
| **Check WebGL Support** | ✓ | ✓ |
| WebGL errors and quick fixes | – | ✓ |
| three.js checks and names, `#include` | – | ✓ |
| Uniform links | – | ✓ |
| Live preview and Shadertoy support | – | ✓ |

The plugin is covered by its [End User License Agreement](EULA.md).

## Report a problem or suggest an idea

[Open an issue](https://github.com/vkomolaev/shader-web/issues/new/choose). For a bug, include:

- your IDE and plugin versions
- the report from **Tools | Check WebGL Support**
- your three.js version, if you use it
- a small shader that shows the problem

Issues are public, so please remove private code.

## More shader plugins

Working with other shaders too? See the other plugins by the same author:

- **[WGSL Lab](https://github.com/vkomolaev/wgsl-lab)**: WGSL fragment and compute shaders for WebGPU
- **[SkSL Lab](https://github.com/vkomolaev/sksl-lab)**: AGSL and SkSL for Jetpack Compose and React Native Skia

For MDX files, there is also [MDX Editor for WebStorm](https://github.com/vkomolaev/mdx-editor).
