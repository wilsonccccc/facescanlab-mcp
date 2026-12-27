# FaceScan Lab — Remote Streamable-HTTP MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/facescanlab-com-developers-d2156c4b/badge.svg)](https://www.tensorblock.co/mcp/servers/facescanlab-com-developers-d2156c4b)

Stateless, zero-authentication, read-only **Model Context Protocol (MCP)** server for craniofacial anthropometry, face-shape classification, classical 1.618 Golden Ratio (Phi) evaluation, Facial Width-to-Height Ratio (FWHR), roll-compensated canthal tilt degrees, and bilateral facial symmetry math.

- **Remote Streamable-HTTP Endpoint** — https://facescanlab.com/api/mcp
- **Developer & Integration Documentation** — https://facescanlab.com/developers
- **Interactive 478-Landmark Browser Tools** — https://facescanlab.com/tools
- **Protocol Support** — MCP JSON-RPC 2.0 (`2025-06-18`, `2025-03-26`, `2024-11-05`), CORS enabled, zero image uploads, zero API keys required

---

## Quick Connect (Claude Desktop, Cursor, Windsurf, VS Code)

Add the remote Streamable-HTTP endpoint directly to your MCP configuration:

```json
{
  "mcpServers": {
    "facescanlab": {
      "type": "http",
      "url": "https://facescanlab.com/api/mcp"
    }
  }
}
```

For clients using `npx mcp-remote` over `stdio`:

```json
{
  "mcpServers": {
    "facescanlab": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://facescanlab.com/api/mcp"]
    }
  }
}
```

---

## Available Read-Only MCP Tools

1. **`classify_face_shape`** — Classifies human face geometry (`oval`, `round`, `square`, `heart`, `diamond`, or `oblong`) from `face_length`, `cheekbone_width`, `jaw_width`, and `forehead_width`, returning exact ratios plus haircut and fringe guidance.
2. **`calculate_golden_and_facial_ratios`** — Calculates classical `1.618` Phi deviation, `FWHR` (`1.42–1.78` adult band), vertical facial thirds (`1:1:1`), horizontal eye fifths, midface compactness ratio (`IPD / midface_height`), and mouth-to-nose Phi fit.
3. **`evaluate_canthal_tilt_and_symmetry`** — Computes roll-compensated medial-to-lateral palpebral fissure inclination in degrees (`Positive > +2.0°`, `Neutral -1.0° to +2.0°`, `Negative < -1.0°`) and `0–100` bilateral midline symmetry score.
4. **`list_facescanlab_tools`** — Searches all 18 free browser-local 478-landmark WebAssembly facial analysis calculators and anthropometric styling guides.

---

## Live Interactive Browser Calculators (100% On-Device WASM)

- [FaceScan Lab Main 478-Landmark Scanner](https://facescanlab.com) — Full on-device geometric harmony scan
- [AI Face Shape Detector](https://facescanlab.com/tools/face-shape) — Oval, Round, Square, Heart, Diamond & Oblong classifier
- [Facial Symmetry Test](https://facescanlab.com/tools/symmetry) — Bilateral deviation across 12 paired landmarks
- [PSL Score & Scale Calculator](https://facescanlab.com/tools/psl-score) — Structural harmony & angularity calculator
- [AI Attractiveness Test](https://facescanlab.com/tools/attractiveness) — Disclosed 4-pillar geometric harmony score
- [Golden Ratio Face Calculator](https://facescanlab.com/tools/golden-ratio) — Vertical & horizontal 1.618 Phi alignment
- [Facial Proportions & Ratios](https://facescanlab.com/tools/facial-ratios) — FWHR, midface ratio, thirds & fifths
- [Canthal Tilt Test](https://facescanlab.com/tools/canthal-tilt) — Exact medial-to-lateral eye corner angle
- [AI Hairstyle & Haircut Finder](https://facescanlab.com/tools/hairstyle-finder) — Bone-structure matched salon & barber cuts
- [Should I Get Bangs Filter & Forehead Test](https://facescanlab.com/tools/should-i-get-bangs) — Forehead third share & 6 virtual fringe previews
- [AI Seasonal Color Analysis](https://facescanlab.com/tools/color-analysis) — 12-season CIE L*a*b* personal color draping
- [AI Skin Tone & Undertone Analyzer](https://facescanlab.com/tools/skin-tone-analyzer) — ITA° depth, Monk scale & undertone colorimeter
- [AI Lip Shape Detector](https://facescanlab.com/tools/lip-shape) — 1:1.62 lip ratio & 9 lip shapes analyzer
- [AI Eyebrow Mapping Tool](https://facescanlab.com/tools/eyebrow-mapping) — 3-ray golden-ratio brow start, arch & tail mapper
- [AI Nose Shape Detector](https://facescanlab.com/tools/nose-shape) — 12 nose shapes & Farkas Nasal Index
- [AI Eye Shape Detector](https://facescanlab.com/tools/eye-shape) — 4-axis periorbital eye shape classifier
- [AI Side Profile Analyzer](https://facescanlab.com/tools/side-profile) — Legan-Burstone convexity & Ricketts E-line
- [True Mirror Online](https://facescanlab.com/tools/true-mirror) — Non-reversed real-time optical camera
- [AI Face Report Styling Dossier](https://facescanlab.com/face-report) — Optional 12-section report & 6 AI hairstyle try-ons

---

## Open-Source Packages & Open Science Dataset

- **Python Package (PyPI)** — https://pypi.org/project/facial-geometry-math/
- **Go Module (pkg.go.dev)** — https://pkg.go.dev/github.com/ShuanggeAI/facescanlab-478-landmark-formulas
- **Harvard Dataverse Dataset** — https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/K3GLJH

## License

MIT License — Created by Ray Zhang at FaceScan Lab https://facescanlab.com/developers
