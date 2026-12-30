<p align="center">
  <a href="https://examslice.cc/">
    <img src="https://raw.githubusercontent.com/examslice/examslice/main/docs/assets/banner.svg" alt="ExamSlice — Local-first WebGPU & CPU (WASM) exam splitting and nesting engine" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://examslice.cc/"><strong>Live Studio (EN)</strong></a> ·
  <a href="https://examslice.cc/zh-CN/"><strong>在线演示站 (中文)</strong></a> ·
  <a href="https://examslice.cc/zh-CN/playground"><strong>在线工作台</strong></a> ·
  <a href="https://examslice.cc/docs"><strong>SDK Docs</strong></a> ·
  <a href="https://examslice.cc/compare"><strong>Open Source vs. Pro</strong></a> ·
  <a href="https://huggingface.co/examslice/examslice-models"><strong>Hugging Face</strong></a> ·
  <a href="https://www.modelscope.cn/models/neatfold/examslice-models"><strong>ModelScope</strong></a>
</p>

---

### What We Build

**ExamSlice** builds local-first, privacy-preserving exam paper layout analysis, question splitting, and multi-level hierarchy extraction (`Section → Question → Sub-Question → Figure`) — running 100% client-side in **WebGPU** and **CPU (WASM)** with zero server uploads.

<p align="center">
  <a href="https://examslice.cc/playground">
    <img src="https://raw.githubusercontent.com/examslice/examslice/main/docs/assets/demo.gif" alt="ExamSlice live WebGPU splitting and nesting studio demo" width="88%" />
  </a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/examslice/examslice/main/docs/assets/layouts-showcase.svg" alt="Supported multi-column and mixed exam layouts" width="96%" />
</p>

---

### Ecosystem & Repositories

| Resource | Description | Links |
| --- | --- | --- |
| **[`examslice/examslice`](https://github.com/examslice/examslice)** | Core TypeScript SDK (`@examslice/core`, `@examslice/webgpu`, `examslice`), 3.35 MB Pure-2D Layout-Graph Transformer, recursive XY-Cut, and interactive Studio app. | [npm (`examslice`)](https://www.npmjs.com/package/examslice) · [Live Studio](https://examslice.cc/) · [Docs](https://examslice.cc/docs) · [Apache-2.0](https://github.com/examslice/examslice/blob/main/LICENSE) |
| **[`examslice/examslice-models`](https://huggingface.co/examslice/examslice-models)** | FP16 ONNX weights (PP-DocLayout-Plus-L, OCR line cue detector, 3.35 MB Pure-2D Grouper) with SHA-256 `manifest.json` on Hugging Face. | [Hugging Face](https://huggingface.co/examslice/examslice-models) |
| **[`neatfold/examslice-models`](https://www.modelscope.cn/models/neatfold/examslice-models)** | Official China CDN mirror for all 7 FP16 ONNX weights & manifest with CORS headers for fast in-browser loading. | [ModelScope](https://www.modelscope.cn/models/neatfold/examslice-models) |

---

### Quick Install

```bash
npm install examslice
# or
pnpm add examslice
```

```ts
import { createExamSlicer } from "examslice";

const slicer = createExamSlicer({
  mode: "local",          // 100% in-browser WebGPU / CPU (WASM)
  mirror: "huggingface",  // or "modelscope" for China CDN
});

const result = await slicer.sliceImage(imageData);
console.log(result.nodes); // Section → Question → Sub-Question → Figure
```

---

### Open Source vs. Commercial Pro

- **ExamSlice (Apache-2.0)**: Zero-backend WebGPU & CPU (WASM) splitting, multi-level nesting, 1/2/3-column & 65/35 workbooks, PNG/JSON export.
- **Spilt Commercial Pro**: 97.7% F1@50 production accuracy, handwriting removal, LaTeX / Table / Word transcription, cross-page stitching & 200+ page book queue — see [Feature Comparison](https://examslice.cc/compare).
