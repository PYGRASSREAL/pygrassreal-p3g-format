# IANA MIME Media Type Registration Template: `text/vnd.pygrassreal.p3g`

This document contains the ready-to-submit application template for registering the `.p3g` plain-text declarative multimedia and spatial page script media type with **IANA (Internet Assigned Numbers Authority)** under the Vendor Tree (`vnd.`) according to **RFC 6838**.

Submit URL: https://www.iana.org/form/media-types

---

```text
Type name: text

Subtype name: vnd.pygrassreal.p3g

Required parameters: N/A

Optional parameters: charset
Defaults to "utf-8"; when specified, "utf-8" is the only valid value.

Encoding considerations: 8bit
UTF-8 encoded plain text (compatible with 7bit when restricted to US-ASCII). Line endings may be LF (0x0A) or CRLF (0x0D 0x0A).

Security considerations:
The text/vnd.pygrassreal.p3g media type carries a declarative, non-Turing-complete multimedia and spatial page scripting language used to coordinate images (img, plane, seq), video (video, matte), audio (audio), safe vector overlays, native HUD controls, cross-section clipping planes, stress thresholds, camera presets/keyframes, and scroll timelines, while referencing external 3D/4D model assets (such as model/vnd.pygrassreal.py3s and model/vnd.pygrassreal.py4s).

It is strictly sandboxed by design and contains no HTML, CSS, DOM, JavaScript, loops, recursion, dynamic code evaluation (eval), arbitrary file system I/O, arbitrary network primitives, OS process execution, or embedded binary 3D/media payloads.

Conformant parsers MUST enforce:
1. Strict UTF-8 validation and rejection of NUL (0x00), C0 control characters (0x01-0x1F except HT 0x09, LF 0x0A, and CR 0x0D), and DEL (0x7F).
2. Rejection of binary container magic prefixes ("P3G1", "PY3S", and "PY4S") at offset 0.
3. Resource bounds: maximum 65,536 bytes (64 KiB), maximum 128 runtime commands, maximum 2,000 image sequence frames, and finite IEEE 754 floating-point values for all numeric arguments (including audio volume in [0.0, 1.0]).
4. Strict command whitelist validation, rejecting unknown commands and malformed/unterminated quoted strings immediately.
5. Relative asset path sanitization (rejecting "..", backslashes, NUL, colons, and leading "/" or "\") and explicit extension whitelists per directive (seq: .webp, .png, .qoi; video/matte: .mp4, .webm; audio: .ogg, .opus, .mp3, .wav, .m4a; when ... load: .p3g, .py3s, .py4s, .spz, .splat).
6. Remote compiler isolation: remote .p3g inputs MUST NEVER invoke a local parametric compiler, and untrusted inline query scripts from remote py3s:// links are ignored to prevent UI spoofing.
7. Opt-in hardware bridge signal identifier whitelisting ([a-zA-Z0-9_.-]{1,48}, no "..", no device ports or IP addresses).

Interoperability considerations:
Designed for cross-platform native WebGPU spatial browsers (Windows, macOS, Linux), edge gateways, and web scroll viewers. Both LF and CRLF line endings are accepted. Statements are delimited by newline or "|" outside double-quoted strings.

This registration covers plain-text UTF-8 .p3g scripts only and excludes all binary 3D/4D model payloads, which are carried by model/vnd.pygrassreal.py3s and model/vnd.pygrassreal.py4s. Binary files of any kind MUST NOT be labeled or transmitted as text/vnd.pygrassreal.p3g.

Published specification:
https://github.com/PYGRASSREAL/pygrassreal-p3g-format/blob/main/SPECIFICATION.md

Applications that use this media type:
PyGrassReal Spatial Browser, PyGrassReal Edge Gateway (Cloudflare Workers), PyGrassReal SplatPipe Studio, and PyGrassReal Web Scroll Showcase.

Fragment identifier considerations: N/A

Additional information:
 Deprecated alias names for this type: N/A
 Magic number(s): N/A (UTF-8 plain text; parsers MUST reject binary headers "P3G1", "PY3S", or "PY4S")
 File extension(s): p3g
 Macintosh file type code(s): TEXT
 Object Identifiers: N/A

Person & email to address for further information:
Name: Prachaya Buapad
Email: admin@pygrassreal.ai
Organization: PyGrassReal AI (https://pygrassreal.ai)

Intended usage: COMMON

Restrictions on usage: None

Author/Change controller:
PyGrassReal AI (Prachaya Buapad, admin@pygrassreal.ai)
```
