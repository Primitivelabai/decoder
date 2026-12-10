# Changelog

## Unreleased

- README: a December experiments section with pictures of all five Christmas pieces, links to play them, and an invitation to make your own and send it in.
- New exhibit: a vintage valve-era television with a rabbit-ear antenna and the deep back that holds its picture tube. Spread the ears to change the signal, turn the channel knob, and follow the electron beam from the gun to the screen.
- Removed the bloom pass. It was catching bright reflections on metal and glass, so parts glowed with a white haze in Select mode, and the look jumped when switching to Move, Rotate or Scale (those modes skip post-processing).

## 0.2.0 — Rendering upgrade

A big step up in how exhibits look, in the live viewer, in Studio and in standalone HTML exports. No changes to the `.decoder.json` format: existing exhibits render with the new engine as they are.

### Materials

- Richer physical materials across the library: brushed and anisotropic metals, clear-coated paint and plastics, sapphire glass with a thin anti-reflective film, and wet-looking tissue.
- Iridescence uses Three.js's supported thickness range, so the effect is consistent across browsers.
- Organ tissue stays opaque by default on software WebGL, so the heart reads correctly on machines without a GPU. Material overrides in an exhibit still win.

### Lighting and the viewer

- AgX tone mapping, a studio environment for reflections, soft key-light shadows and a contact shadow fitted to each model.
- A subtle bloom pass for emissive parts.
- Section views now draw a machined cap over the cut face instead of showing hollow geometry.
- Disassembly guides are drawn as real 3D rods with seated rings, so they stay visible on high-density screens and in small thumbnails.

### Effects and geometry

- Flow, flame and particle effects have new procedural textures and follow their paths more smoothly.
- More detailed procedural geometry for several part types, and matching updates to the vector illustrations.

### Path tracing (Studio)

- Deeper light bounces for metal and glass, fewer fireflies, sharper output on high-density screens and no tile seams on the first frame. Studio now converges to 128 samples.

### Tooling

- `scripts/capture-gpu-showcase.ts` captures matched stills and a disassembly video from the standalone viewer. It checks the browser's actual WebGL renderer and refuses to save anything unless it is running on a physical GPU, so captures are never mistaken for software renders.
- The export checks now wait for playback to start rather than sampling once, which keeps them reliable on software WebGL.

### Photos

Rendered with software WebGL (SwiftShader). Hardware GPU shots are still to come.

<img src="docs/media/v0.2.0-espresso.webp" alt="The espresso machine in cutaway view, with a brass boiler, glossy black group head and see-through shell" width="100%">

<img src="docs/media/v0.2.0-engine.webp" alt="The four-stroke engine pulled apart, with 3D guide rods showing where each part seats" width="49%"> <img src="docs/media/v0.2.0-watch.webp" alt="The mechanical watch pulled apart, with gold and blue gears and guide rods back to the case" width="49%">

### Known limits

- Side-by-side comparisons so far were rendered with software WebGL (SwiftShader). A comparison on physical GPU hardware is still to come.

## 0.1.0

First public release.
