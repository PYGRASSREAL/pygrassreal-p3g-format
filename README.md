<div align="center">

<a href="https://pygrassreal.ai">
  <img src="assets/logo.png" alt="PyGrassReal Logo" width="220" />
</a>

# PyGrassReal Spatial Script (`.p3g`)
### Declarative, Zero-DOM Plain-Text Multimedia & Spatial DSL (Image, Video, Audio, Vector, HUD)

[![Specification](https://img.shields.io/badge/Specification-v1.5-blue.svg)](SPECIFICATION.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MIME Type](https://img.shields.io/badge/MIME%20(Pending)-text%2Fvnd.pygrassreal.p3g-yellow.svg)](SPECIFICATION.md)
[![NVIDIA Inception](https://img.shields.io/badge/NVIDIA%20Inception-Program%20Member-76B900?logo=nvidia&logoColor=white)](https://www.nvidia.com/en-us/startups/)
[![NASA Space Apps 2026](https://img.shields.io/badge/NASA%20Space%20Apps-2026%20Global%20Participant-0B3D91?logo=nasa&logoColor=white)](https://www.spaceappschallenge.org/)

**A safe, non-Turing-complete UTF-8 declarative scripting format that controls images, video, audio, native vector overlays (`line`/`rect`/`path`), native HUD controls, and scroll timelines — and references `.py3s` / `.py4s` for 3D/4D models with zero HTML, CSS, DOM, JavaScript, XML/SVG, PDF, or embedded 3D binary data.**

[📖 Read Specification](SPECIFICATION.md) • [🧪 Examples](examples/) • [🏛️ Official Platform](https://pygrassreal.ai)

</div>

---

## Ecosystem Role

`.p3g` complements the existing IANA-registered PyGrassReal binary asset standards rather than replacing them:

| Standard | MIME / Scheme | Purpose |
| :--- | :--- | :--- |
| **`.p3g`** | `text/vnd.pygrassreal.p3g` *(IANA Pending)* | **Declarative plain-text script** (UTF-8) controlling images, video, audio, HUD controls, scroll storytelling, and native vector overlays (`line`/`rect`/`path`) — referencing external `.py3s`/`.py4s` 3D/4D models (no 3D binary data or XML/SVG inside `.p3g`). |
| **`.p3gz`** | `application/vnd.pygrassreal.p3gz+zip` *(IANA Pending)* | **Self-contained offline ZIP bundle** packing `mimetype`, `index.p3g`, optional `manifest.json`, `.py3s`/`.py4s` models, passive media, and optional depth-1 `STORED` `.p3z` packs. |
| **`.p3z`** | `application/vnd.pygrassreal.p3z+zip` *(IANA Pending)* | **Zero-script passive media pack** organizing `images/`, `video/`, `audio/`, and `text/` with SHA-256 manifest verification (no `.svg`, `.pdf`, `.p3g`, or 3D). |
| **`.py3s`** | `model/vnd.pygrassreal.py3s` *(IANA Registered)* | **Binary 3D asset container** combining compressed `.spz` 3DGS, 1:1 physics collision mesh, metadata, thumbnail, and optional 3D print package. |
| **`.py4s`** | `model/vnd.pygrassreal.py4s` *(IANA Registered)* | **Binary 4D dynamic asset container** with temporal motion fields and deformable physics collision. |
| **`py3s://`** | Provisional URI Scheme (RFC 7595, IANA Pending) | **OS deep-link scheme** launching native spatial browsers directly without an HTML browser. |

---

## Quick Example

```text
# PyGrassReal .p3g Plain-Text Multimedia & Spatial Page Script
load sample_model.py3s
img "assets/logo.qoi" at (16, 16) size (120, 36)
video "media/intro.mp4" at (0, 0) size (0, 0) behind -> time
audio "media/ambient.ogg" loop volume 0.6 -> time
panel "Bridge Structural Inspection"
stress > 0.75 : #ff3300
slider "Load" 0..100 -> load
btn "Reset View" -> reset
scroll 0..1 -> time step 0.05
cam_kf 0.0 (3.5, 1.8, 3.5) -> (0.0, 0.2, 0.0)
cam_kf 1.0 (0.0, 4.0, 2.2) -> (0.0, 0.2, 0.0)
when 0.0..0.5 text "Phase 1: Baseline load ({load}%)"
when 0.5..1.0 text "Phase 2: Peak inspection | Stress > {stress_threshold}"
text "Active splats: {splats}"
cam orbit
```

Compact pipe-delimited notation is also supported for concise links and local tooling:

```text
@beam|?s>.8:f00|~Load:0..100->load|>o
```

---

## Key Safety Properties

- **Zero HTML / CSS / DOM / JavaScript / XML / SVG / PDF** — strict whitelist parser using native vector commands (`line`/`rect`/`path`) with no `eval`, loops, arbitrary file I/O, networking, or OS command execution.
- **Strict Byte Validation** — valid UTF-8, max `64 KiB`, max `128` commands, rejects NUL/control characters and binary container magics (`"P3G1"`, `"PY3S"`, `"PY4S"`).
- **Safe Asset & Media Paths** — blocks `..`, backslashes, colons, and absolute roots; enforces explicit extension whitelists per directive.
- **Remote Compiler Isolation** — remote `.p3g` inputs never trigger local parametric compilation.

---

## Repository Layout

- [`SPECIFICATION.md`](SPECIFICATION.md) — Full `text/vnd.pygrassreal.p3g` v1.5 specification (English).
- [`examples/sample_blueprint.p3g`](examples/sample_blueprint.p3g) — Blueprint overlay & native vector graphics example.
- [`examples/sample_scene_wrapper.p3g`](examples/sample_scene_wrapper.p3g) — Scene wrapper, HUD, and scroll-timeline example referencing `.py3s`.
- [`LICENSE`](LICENSE) — MIT License.

---

## License & Contact

Released under the [MIT License](LICENSE).  
**PyGrassReal AI** — Prachaya Buapad (`admin@pygrassreal.ai`) · https://pygrassreal.ai
