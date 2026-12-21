# PyGrassReal `.p3g` Declarative Spatial Script Specification

- **Media Type:** `text/vnd.pygrassreal.p3g` *(IANA Registration Pending)*
- **Specification Version:** `1.5`
- **File Extension:** `.p3g`
- **Character Encoding:** UTF-8 (strict)
- **Developer / Change Controller:** PyGrassReal AI (`Prachaya Buapad`, `admin@pygrassreal.ai`)
- **License:** MIT (see [`LICENSE`](LICENSE))

---

## 1. Overview & Ecosystem Role

`.p3g` (`text/vnd.pygrassreal.p3g`) is a **plain-text, UTF-8, declarative, non-Turing-complete multimedia and spatial page scripting language** for **Image (`img`, `plane`, `seq`), Video (`video`, `matte`), Audio (`audio`), native vector overlays (`line`, `rect`, `path`), native HUD dashboards, and scroll-driven storytelling** (Zero-XML/SVG). It references external 3D/4D model assets (`model/vnd.pygrassreal.py3s` and `model/vnd.pygrassreal.py4s`) without embedding binary 3D geometry or splat data in `.p3g`.

Unlike HTML/CSS/DOM/JavaScript/XML documents, `.p3g` provides no general-purpose scripting, XML/SVG imports, PDF actions, DOM mutation, arbitrary file I/O, network primitives, or process execution. It separates **declarative multimedia presentation and interaction** from **binary 3D/4D asset containers** and **offline archives**:

| Component | Identifier | Role |
| :--- | :--- | :--- |
| **Multimedia & Spatial Page Script** | `text/vnd.pygrassreal.p3g` (`.p3g`) *(IANA Pending)* | Plain-text UTF-8 declarative DSL controlling images, video, audio, HUD widgets, camera keyframes, scroll timelines, native vector overlays (`line`/`rect`/`path`), and external asset references. |
| **Offline Single-File Bundle** | `application/vnd.pygrassreal.p3gz+zip` (`.p3gz`) *(IANA Pending)* | Self-contained PKZIP 2.0 bundle packaging `index.p3g`, optional `manifest.json`, `.py3s`/`.py4s` models, passive media, and optional depth-1 `STORED` `.p3z` packs. |
| **Passive Media Pack** | `application/vnd.pygrassreal.p3z+zip` (`.p3z`) *(IANA Pending)* | Zero-script passive media pack organizing `images/`, `video/`, `audio/`, and `text/` with SHA-256 manifest verification (no `.svg`, `.pdf`, `.p3g`, or 3D). |
| **3D Asset Container** | `model/vnd.pygrassreal.py3s` (`.py3s`) *(IANA Registered)* | Binary container encapsulating compressed 3DGS (`.spz`), 1:1 physics collision mesh, metadata, thumbnail, and optional 3D print package. |
| **4D Dynamic Asset** | `model/vnd.pygrassreal.py4s` (`.py4s`) *(IANA Registered)* | Binary container encapsulating 4D dynamic Gaussian Splatting motion and deformable collision geometry. |
| **Deep-Link URI Scheme** | `py3s://` *(Provisional, RFC 7595, IANA Pending)* | OS-level deep-link scheme launching native spatial viewers directly without an HTML browser. |

---

## 2. Media Type, Encoding & Lexical Rules

- **Media Type:** `text/vnd.pygrassreal.p3g` *(IANA Registration Pending)*
- **Required Parameters:** None (`N/A`)
- **Optional Parameters:** `charset` — defaults to `utf-8`; when explicitly specified, `utf-8` is the only valid value.
- **Line Endings:** LF (`0x0A`) or CRLF (`0x0D 0x0A`).
- **Statement Separators:** Newline (`\n`) or pipe (`|`) outside double-quoted string literals. Unterminated double-quoted strings and embedded newlines inside double quotes are rejected.
- **Comments:** Statements whose trimmed text begins with `#` or `//` are ignored.
- **Strict Byte & Size Validation:**
  - Payload MUST be valid UTF-8.
  - Maximum script size: **`65,536` bytes (`64 KiB`)**.
  - Maximum runtime commands per script: **`128`**.
  - Parsers MUST reject NUL (`0x00`), C0 control characters (`0x01..0x1F` except HT `0x09`, LF `0x0A`, and CR `0x0D`), and DEL (`0x7F`).
  - Parsers MUST reject binary container magic prefixes at byte offset 0: `"P3G1"` (`0x50 0x33 0x47 0x31`), `"PY3S"` (`0x50 0x59 0x33 0x53`), and `"PY4S"` (`0x50 0x59 0x34 0x53`).

---

## 3. Runtime Declarative Spatial & `@ui` DSL Reference (Strict Whitelist)

Every runtime statement MUST match one of the whitelisted commands below. Unknown commands MUST be rejected immediately with a parse error. Both compact (`|`-friendly) aliases and readable line-oriented syntax are supported.

### 3.1 Scene Loading & Engineering Analysis

| Compact Alias | Readable Syntax | Description |
| :--- | :--- | :--- |
| `@<asset>` | `load <asset>` | Loads a referenced spatial asset (e.g., `sample_model.py3s`, `sample_wave.py4s`). Asset names: 1–128 chars, `[a-zA-Z0-9_.-/]`, no `..`, no leading `/` or `\`. |
| `?s><threshold>:<hex>` | `stress > <threshold> : <hex>` | Sets the engineering stress highlight threshold (finite float) and RGB hex color (`#RGB` or `#RRGGBB`). |
| `/x<v>`, `/y<v>`, `/z<v>` | `clip x\|y\|z <value>` | Sets cross-section clipping plane coordinate along axis `x`, `y`, or `z`. |

### 3.2 Camera, Environment & Rendering Controls

| Compact Alias | Readable Syntax | Description |
| :--- | :--- | :--- |
| `>o`, `>top`, `>front` | `cam orbit\|top\|front` | Selects camera preset (`o` aliases `orbit`). |
| — | `sky daylight\|sunset\|studio\|night` | Selects background/sky environment preset. |
| — | `light (<dx>,<dy>,<dz>) [#hex] [<intensity>]` | Sets directional light vector (non-zero), optional RGB hex color, and optional intensity in `[0.0, 4.0]`. |
| — | `shadow on\|off\|<0.0..1.0>` | Enables, disables, or sets shadow opacity in `[0.0, 1.0]`. |
| — | `depth_write on\|off [<alpha_cutoff>]` | Controls depth buffer writes with optional alpha cutoff in `[0.0, 1.0]`. |
| — | `reflection on\|off\|<preset>\|<strength> [<roughness> <metalness>]` | Configures surface reflection using presets (`matte`, `satin`, `polished`, `wet`, `steel`, `mirror`) or unit floats in `[0.0, 1.0]`. |

### 3.3 Native HUD Widgets

| Compact Alias | Readable Syntax | Description |
| :--- | :--- | :--- |
| `~panel "<title>"` | `panel "<title>"` | Sets native floating HUD panel title. |
| `~<label>:<min>..<max>-><ident>` | `slider "<label>" <min>..<max> -> <ident>` | Declares a slider widget bound to a uniform (e.g., `load`, `scale`, `clip_*`, `time`) or local parametric scalar variable. Requires `<min> < <max>`. |
| `~btn "<label>" -> <action>` | `btn "<label>" -> <action>` | Declares a button triggering a whitelisted action identifier (`orbit`, `top`, `front`, `reset`, `toggle_stress`, `play_4d`, `export_p3g`, `buy`, `ai_summarize`) or `open:py3s://<target>` (max 256 chars, no whitespace/control chars). |
| `~text "<template>"` | `text "<template>"` | Displays text with optional template tokens (`{splats}`, `{load}`, `{scale}`, `{time}`, `{stress_threshold}`, `{price}`, `{currency}`). |
| `~img:<path>[@(x,y)][:wxh]` | `img "<path>" [at (x,y)] [size (w,h)]` | Displays a sandboxed 2D raster image (`.qoi` / `.png`) on the HUD. Defaults: `at (12, 58)`, `size (120, 40)`. Width and height must be `> 0`. |

### 3.4 Spatial Overlays & Native Vector Graphics

| Compact Alias | Readable Syntax | Description |
| :--- | :--- | :--- |
| `!plane:<path>@(x,y,z)[:wxh]` | `plane "<path>" pos (x,y,z) size (w,h)` | Places a textured 3D reference plane in scene coordinates (e.g., floorplan `.qoi`/`.png`). Width and height must be `> 0`. |
| `-l:...` | `line (x1,y1,z1) -> (x2,y2,z2) #hex [width <w>]` | Draws a 3D or 2D annotation line segment (`width > 0`). |
| `-r:...` | `rect (x,y) size (w,h) #hex [width <w>]` | Draws a 2D vector rectangle overlay (`w, h, width > 0`). |
| `-p:...` | `path "<d>" #hex [width <w>]` | Draws native 2D vector path commands (`M`, `L`, `H`, `V`, `C`, `Q`, `Z`) with `width > 0` and zero XML/SVG. |

> **Note:** External `.svg` XML imports are explicitly excluded from `.p3g` v1.5 to preserve a Zero-XML/Zero-SVG attack surface; represent diagrams using native `line`, `rect`, and `path` commands directly.

### 3.5 Multimedia, Audio & Scroll Timeline

Constants: `MAX_SEQ_FRAMES = 2,000`, `MAX_MEDIA_PATH = 160` characters.

| Syntax | Description |
| :--- | :--- |
| `scroll [<min>..<max>] -> <ident> [step <s>]` | Maps mouse-wheel scroll input to a numeric uniform (`default 0..1`, `step 0.04`, `step > 0`). |
| `seq "<prefix>{start..end}.<ext>" [at (x,y)] [size (w,h)] [behind\|front] [-> <ident>]` | Binds an image sequence (`.webp`, `.png`, `.qoi`) to a timeline variable. `size (0,0)` means full-viewport cover; `behind` renders beneath the 3DGS layer. `start <= end`, frame count `<= 2,000`. |
| `video "<path>" [matte "<m>"] [at (x,y)] [size (w,h)] [behind\|front] [-> <ident>]` | Binds a scrubbable video (`.mp4`, `.webm`) with optional alpha matte video (`.mp4`, `.webm`) rendered `behind` or in `front` of 3DGS. |
| `audio "<path>" [loop] [volume <0.0..1.0>] [-> <ident>]` | Binds an audio track (`.ogg`, `.opus`, `.mp3`, `.wav`, `.m4a`) with optional `loop` flag, normalized `volume` in `[0.0, 1.0]` (default `1.0`), and timeline uniform binding (default `time`). |
| `cam_kf <t> (ex,ey,ez) -> (tx,ty,tz)` | Defines a smoothstep-interpolated camera keyframe at normalized time `<t>` with eye and target coordinates. |
| `when <min>..<max> (text\|btn\|load ...)` | Conditionally shows text/button or switches the active scene asset (`.p3g`, `.py3s`, `.py4s`, `.spz`, `.splat`) within `[min, max]`. Overlapping `load` rules resolve to the last matching rule. |

### 3.6 Opt-In Hardware Bridge Signals

| Syntax | Description |
| :--- | :--- |
| `in "<signal>" -> <ident>` | Maps an incoming key=value signal from an explicitly user-enabled local loopback bridge into a runtime variable. |
| `out <ident> -> "<signal>"` | Emits a runtime variable update as `key=value` to an explicitly user-enabled local loopback bridge. |

Signal names MUST match `[a-zA-Z0-9_.-]{1,48}` and MUST NOT contain `..`. Hardware ports (e.g., `COM3`), device paths, and IP addresses MUST NOT be embedded in `.p3g` files.

---

## 4. Optional Local Parametric Source Block (Pre-`@ui`)

In addition to multimedia and UI page orchestration, local authoring tools may place a declarative parametric expression block before an `@ui` delimiter (evaluated only locally ahead of use to emit external `.py3s` / `.py4s` assets). The `.p3g` wire format itself remains strictly UTF-8 plain text with no embedded 3D binary geometry or splat payload.

When `@ui` is omitted, scripts are parsed directly as runtime declarative commands (Section 3). **Remote `.p3g` files fetched over the network MUST NOT invoke a local compiler.**

---

## 5. Security & Sandbox Requirements

Conformant parsers and viewers MUST enforce the following invariants:

1. **Non-Turing-Complete Whitelist:** No loops, recursion, user-defined functions, dynamic code evaluation (`eval`), HTML/CSS/DOM parsing, XML/SVG, PDF, JavaScript, WebAssembly, or shell/OS process execution.
2. **Strict Byte & Resource Limits:** Enforce valid UTF-8, reject NUL/C0/DEL control characters (except `\t`, `\n`, `\r`), reject binary container magics (`"P3G1"`, `"PY3S"`, `"PY4S"`), cap input at `64 KiB`, cap runtime commands at `128`, cap `seq` frames at `2,000`, and require finite IEEE 754 floats for all numeric parameters.
3. **Path Traversal & Extension Whitelists:** Reject paths containing `..`, `\`, `\0`, `:`, or leading `/` / `\`. Enforce explicit extension whitelists:
   - `seq`: `.webp`, `.png`, `.qoi`
   - `video` / `matte`: `.mp4`, `.webm`
   - `audio`: `.ogg`, `.opus`, `.mp3`, `.wav`, `.m4a`
   - `when ... load`: `.p3g`, `.py3s`, `.py4s`, `.spz`, `.splat`
4. **Remote Isolation:** Remote `.p3g` responses MUST NEVER invoke a local parametric compiler, access local files under the client working directory, or navigate to privileged routes (`py3s://local/...`, `py3s://settings`, or loopback/private IP ranges). Untrusted inline `?dsl=` queries on remote `py3s://` URIs are ignored to prevent UI spoofing.
5. **Opt-In Local Hardware Bridge:** `in` / `out` signal identifiers are validated strictly (`[a-zA-Z0-9_.-]{1,48}`, no `..`) and remain inert unless the user explicitly attaches a loopback-only bridge.

---

## 6. Transport, Protocol Integration & Interoperability

- **HTTP Content-Type:** Plain-text `.p3g` scripts served over HTTPS (e.g., edge search results, RSS digests, blueprint wrappers, or script downloads) use:
  ```http
  Content-Type: text/vnd.pygrassreal.p3g; charset=utf-8
  ```
- **URI Integration:** Clients implementing `py3s://` *(Provisional, IANA Pending)* request `Accept: application/vnd.pygrassreal.p3gz+zip, application/vnd.pygrassreal.p3z+zip, text/vnd.pygrassreal.p3g, model/vnd.pygrassreal.py3s, model/vnd.pygrassreal.py4s, application/octet-stream, application/json;q=0.9, */*;q=0.5`.
- **Line Endings & Identifiers:** Identifiers match `[a-zA-Z_][a-zA-Z0-9_]{0,63}`. Conformant parsers accept both LF and CRLF line endings seamlessly across Windows, macOS, and Linux.
