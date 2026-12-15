# VisionForge

### Training-Free Industrial Visual Inspection System

![C++23](https://img.shields.io/badge/C%2B%2B-23-00599C)
![Python](https://img.shields.io/badge/Python-3.13-3776AB)
![PyTorch](https://img.shields.io/badge/PyTorch-2.7.1-EE4C2C)
![Qt](https://img.shields.io/badge/Qt-6-41CD52)
![Platform](https://img.shields.io/badge/Platform-Debian%2013-A81D33)
![Status](https://img.shields.io/badge/Status-Verified%20Prototype-blue)

VisionForge is a local industrial visual quality inspection prototype that combines pretrained vision foundation models with deterministic computer vision and a native C++ inspection engine.

The system detects surface anomalies by comparing dense visual features against a product-specific bank of normal examples. It also supports configurable geometric inspection, object segmentation, image quality assessment, and explainable inspection decisions.

No model training or fine-tuning is required. Product onboarding consists of reference-bank construction and independent threshold calibration.

## Highlights

- **1.000 image-level AUROC** on the 83-image MVTec AD bottle test split in both evaluated modes.
- **96.83% automatic defect rejection** in full-image mode, with uncertain cases routed to REVIEW.
- **35.65 ms median surface inspection latency** in full-image mode on an RTX 3050 Laptop GPU and CPU-based similarity search.
- **25/25 prototype acceptance criteria passed** within the documented test scope.
- Local CPU and CUDA inference, with sequential model loading suitable for the tested 4 GiB GPU.

These are recorded experimental results, not production-line performance guarantees. Latency excludes image decoding, evidence writing and other operations described in the evaluation section.

## Key Features

| Component | Implementation |
| --- | --- |
| Surface anomaly detection | Frozen DINOv3 ViT-S/16, dense patch embeddings, exact cosine nearest-neighbor search |
| Reference management | Static banks of 5–50 normal images, versioned metadata and compatibility checks |
| Defect localization | Full-image and overlapping tiled inference, weighted heatmap reconstruction |
| Object segmentation | SAM 2.1 Hiera Tiny point/box prompts and classical OpenCV segmentation |
| Image quality | Laplacian variance, histogram, exposure and contrast checks |
| Registration | Optional feature-based affine/homography registration and contour-based translation |
| Geometric inspection | Contours, holes, shape descriptors, line/circle detection and configurable tolerances |
| Decision engine | Deterministic PASS / FAIL / REVIEW with explicit reason codes |
| Native integration | C++23 engine, supervised Python worker and length-prefixed Unix domain socket IPC |
| Desktop application | Qt6 Widgets, background inspection thread, product and reference management |
| Persistence | SQLite inspection history and local evidence files |

## System Architecture

```mermaid
flowchart TD
    UI["Qt6 Widgets - Operator Interface"] --> E["C++23 Inspection Engine"]
    S["Image / Folder / Video / Camera Source"] --> E
    E --> Q["OpenCV Quality Assessment"]
    Q --> R["Optional Registration"]
    R --> M["Optional Object Segmentation"]
    M --> A["Surface Inspection"]
    M --> G["Geometric Inspection"]
    subgraph AI["Separate Python AI Worker"]
        W["Model Manager"]
        D["DINOv3 ViT-S/16"]
        SAM["SAM 2.1 Hiera Tiny"]
        B["Static Normal Reference Bank"]
        N["Exact Cosine Matching"]
        W --> D
        W --> SAM
        D --> N
        B --> N
    end
    M <-->|Local IPC for SAM| W
    A <-->|Local IPC for surface inference| W
    A --> F["Deterministic Decision Fusion"]
    G --> F
    Q -->|Invalid required quality| F
    F --> P["PASS / FAIL / REVIEW"]
    P --> DB["SQLite History and Local Evidence"]
    DB --> UI
```

### Native engine and AI worker

The C++ engine owns the inspection workflow, product-profile validation, image acquisition, classical vision operations and decision logic. A separate Python process owns model inference and reference matching. The engine supervises the worker and communicates through a private Unix domain socket.

The protocol validates message lengths, request identifiers, protocol metadata and binary payload sizes. Partial reads share a single request deadline. On communication failure, the engine invalidates the affected operation and can restart the worker on a subsequent request.

Qt keeps its main event loop separate from inspection work through a QThread. SQLite stores decisions, reason codes, configuration snapshots and evidence paths.

## Surface Anomaly Detection

DINOv3 is used as a frozen feature extractor rather than a trained defect classifier.

1. Select normal product images and construct a compatible reference bank.
2. Extract dense patch embeddings from each reference image.
3. L2-normalize the feature vectors and store them with versioned metadata.
4. Extract query embeddings and compare each patch with all compatible reference vectors.
5. Aggregate patch scores into an image-level score and a spatial anomaly map.
6. Apply independently calibrated product thresholds.

For a normalized query vector q and normalized reference vectors r:

```
patch_score(q) = 1 - max(dot(q, r))
image_score   = mean(top_k(valid_patch_scores))
```

The evaluated configuration uses 224 × 224 model inputs, 16 × 16 patches, 196 patch tokens, 384-dimensional embeddings and top-k = 5. Class and register tokens are excluded.

Exact similarity search is performed in bounded blocks (up to 128 query vectors × 2048 reference vectors), limiting the FP32 similarity buffer to 1 MiB. This is the comparison-buffer size, not total application memory.

### Full-image vs. tiled inference

Full-image mode processes the complete image as one model input. Tiled mode processes overlapping source-image regions and merges their scores into the original coordinate system using positive spatial weights.

The bottle evaluation uses 512-pixel tiles with a nominal overlap of 128 pixels. Each mode has a separate compatible reference bank and independently calibrated thresholds.

Tiled inference improves spatial localization in the recorded experiment at the cost of higher latency and reference-bank storage. Interpolation does not increase the number of independent patch measurements.

## Geometric Inspection

The OpenCV pipeline supports classical segmentation, morphology, contour analysis, hole counting, shape comparison, circularity, and optional Hough line/circle detection.

Optional registration and camera calibration preserve the distinction between source-image coordinates and measurement coordinates. Without validated physical scale information, measurements remain in pixels or dimensionless ratios.

Geometric functionality was verified with controlled synthetic shapes and known transformations.

## Decision Logic

| Condition | Decision |
| --- | --- |
| Required evidence is missing or invalid | REVIEW |
| Valid required evidence violates a configured rule | FAIL |
| Surface score is within the configured uncertainty interval | REVIEW |
| All required checks are valid and satisfy their rules | PASS |

Invalid required evidence takes precedence over a valid defect score. The system does not substitute a fabricated score for a failed inference operation.

The decision record includes reasons, relevant measurements, profile/model/bank identity, timing and available evidence paths.

## Experimental Evaluation

### Test environment

| Component | Configuration |
| --- | --- |
| OS | Debian 13.7, x86-64 |
| CPU | AMD Ryzen 5 5600H |
| GPU | NVIDIA GeForce RTX 3050 Laptop, 4 GiB VRAM |
| Python | 3.13.5 |
| PyTorch | 2.7.1 + CUDA 11.8 |
| Transformers | 4.56.2 |
| Validated inference precision | FP32 |
| Native stack | C++23, OpenCV, Qt6, SQLite, CMake, Ninja |

### Dataset and evaluation protocol

The experiment uses the **bottle** category of [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad).

| Split | Images | Purpose |
| --- | ---: | --- |
| Normal reference bank | 20 | Feature extraction and bank construction |
| Independent normal validation | 189 | Threshold calibration |
| Official test | 83 | Final evaluation: 20 normal and 63 defective images |

The normal training pool was split with seed 42. The official test split was preserved. Decoded RGB content was checked for duplicates. Thresholds were frozen before final test inference; neither test images nor test masks were used for calibration.

PASS and FAIL thresholds were derived from the 95th and 99th percentiles of independent normal validation scores. The interval between thresholds produces REVIEW. Pixel-level thresholds were also derived from normal validation maps.

### Image-level results

| Metric | Full image | Tiled |
| --- | ---: | ---: |
| Image AUROC | 1.000 | 1.000 |
| Normal PASS / FAIL / REVIEW | 20 / 0 / 0 | 20 / 0 / 0 |
| Defective PASS / FAIL / REVIEW | 0 / 61 / 2 | 0 / 60 / 3 |
| Automatic defect rejection | 96.83% | 95.24% |
| REVIEW rate (all test images) | 2.41% | 3.61% |
| Automated decision coverage | 97.59% | 96.39% |
| F1 on definitive decisions only | 1.000 | 1.000 |

AUROC measures score ranking, not the accuracy of a fixed operating threshold. REVIEW cases are excluded from definitive-decision F1 but included in coverage and automatic defect rejection statistics. Neither mode automatically rejected every defective image.

### Defect localization and runtime

| Metric | Full image | Tiled |
| --- | ---: | ---: |
| Pixel micro IoU | 0.1032 | 0.1553 |
| Pixel micro Dice | 0.1870 | 0.2688 |
| Small-break IoU | 0.0553 | 0.1065 |
| Median surface query latency | 35.65 ms | 707.28 ms |
| P95 surface query latency | 40.26 ms | 823.65 ms |
| Peak process RAM | 853.90 MiB | 875.58 MiB |
| Peak PyTorch GPU allocation | 96.94 MiB | 96.94 MiB |
| Reference-bank vectors | 3,920 | 35,280 |

DINOv3 feature extraction ran on the GPU; NumPy exact similarity search ran on the CPU using one OpenBLAS thread. Query timings include preprocessing, feature extraction, CPU transfer, similarity search and map reconstruction. They exclude disk decoding, calibration, mask reading and evidence writing.

GPU allocation is measured by PyTorch and excludes some driver/context overhead. The results are not end-to-end GUI latency or production throughput.

Although defect ranking was strong, pixel-level IoU remained low because predicted masks marked substantially more area than the ground truth. Tiling improved localization but incurred a significant latency cost.

### Foundation model smoke tests

Separate FP32 processes, one 512 × 512 RGB input, median of three warm repetitions:

| Model | CPU latency | GPU latency | Peak GPU allocation / reservation |
| --- | ---: | ---: | ---: |
| DINOv3 ViT-S/16 | 45.97 ms | 9.29 ms | 96.94 / 114 MiB |
| SAM 2.1 Hiera Tiny | 2,213 ms | 196.86 ms | 596.84 / 836 MiB |

SAM timing includes image encoding, separate point and box predictions and transfer of results to CPU memory. These smoke tests establish execution and output validity, not segmentation accuracy on industrial ground truth.

Full evaluation: [Bottle verification](docs/BOTTLE_VERIFICATION.md) and [Test results](docs/TEST_RESULTS.md).

## Engineering Verification

- 25 Python tests passed.
- Three CTest groups passed, covering six engine/IPC tests, twelve classical vision tests and a Qt startup test.
- Eight injected communication-failure cases produced REVIEW records without fabricated surface scores.
- Worker termination, timeout, malformed messages and subsequent recovery were tested.
- Real bottle inspection completed through the Qt/C++/Python/SQLite path, with stored evidence reopened in an offscreen GUI test.
- All 25 documented prototype acceptance criteria passed within their stated scope.

See [Acceptance criteria](docs/ACCEPTANCE_CRITERIA.md), [IPC verification](docs/IPC_VERIFICATION.md) and [Test plan](docs/TEST_PLAN.md).

## Getting Started

The documented environment is Debian 13 on x86-64. A compatible NVIDIA GPU is optional for CPU execution. Run commands from the repository root.

### 1. Prepare dependencies

Review the local setup instructions and third-party terms before running dependency installation scripts.

```bash
bash scripts/setup_environment.sh
bash scripts/setup_native.sh
```

See [Model setup](docs/MODEL_SETUP.md), [Native dependencies](docs/NATIVE_DEPENDENCIES.md) and the pinned dependency files under `docs/`.

### 2. Obtain model weights

Download the checkpoints directly from their official sources after accepting any applicable access and license conditions:

- [DINOv3 ViT-S/16](https://huggingface.co/facebook/dinov3-vits16-pretrain-lvd1689m)
- [SAM 2.1 Hiera Tiny](https://huggingface.co/facebook/sam2.1-hiera-tiny)

Place the files in the following local paths:

```text
weights/
├── dinov3/
│   ├── model.safetensors
│   ├── config.json
│   └── preprocessor_config.json
└── sam2/
    └── sam2.1_hiera_tiny.pt
```

The checkpoints are not included in the source repository.

### 3. Build and launch

```bash
bash scripts/verify_environment.sh
bash scripts/build.sh
bash scripts/run.sh
```

Run the test suite:

```bash
bash scripts/test.sh
```

### 4. Inspect a product

1. Select or configure a product profile.
2. Select 5–50 normal reference images and build a reference bank.
3. Calibrate the profile using independent normal validation images.
4. Select an image, folder or video as the inspection source.
5. Inspect the decision, score, reason codes, geometry and available anomaly overlays.
6. Reopen saved results from the history view.

A new reference bank or incompatible preprocessing configuration requires renewed calibration.

For a window smoke test after building:

```bash
QT_QPA_PLATFORM=offscreen bash scripts/run.sh --smoke
```

For the documented bottle integration smoke test, first obtain MVTec AD and prepare the matching calibrated reference bank and product profile:

```bash
QT_QPA_PLATFORM=offscreen bash scripts/run.sh --smoke-inspect \
  configs/products/bottle-tiled.json \
  datasets/mvtec_ad/bottle/test/broken_large/000.png
```

See [Operator guide](docs/OPERATOR_GUIDE.md). Fresh-system setup has not been independently repeated on a clean Debian installation.

### 5. Reproduce the bottle evaluation

With the local model weights, Python environment and official MVTec AD bottle dataset prepared at `datasets/mvtec_ad/bottle/`, run:

```bash
.venv/bin/python scripts/prepare_bottle.py
.venv/bin/python scripts/verify_bottle.py --device cuda --mode full
.venv/bin/python scripts/verify_bottle.py --device cuda --mode tiled
```

Reports are written locally to `artifacts/reports/bottle-phase2/`. Each mode stores its calibration thresholds, individual test decisions and aggregate results. Re-running a mode updates its report.

## Repository Structure

```text
VisionForge/
├── ai_runtime/       # Model inference, reference banks, anomaly scoring, IPC worker
├── app/              # Native inspection orchestration and persistence
├── native/           # Classical computer vision and native tests
├── gui/              # Qt6 operator application
├── configs/          # Product profiles and runtime configuration
├── scripts/          # Setup, build, execution and verification
├── docs/             # Architecture, technical guides and evaluation reports
├── weights/          # Local checkpoints (excluded from Git)
├── datasets/         # Local datasets (excluded from Git)
├── artifacts/        # Local generated evidence and resources
├── CMakeLists.txt
└── THIRD_PARTY_LICENSES.md
```

## Design Rationale

| Decision | Rationale |
| --- | --- |
| Frozen pretrained encoder | Avoids model training and reduces new-product onboarding to reference collection and calibration |
| Exact nearest-neighbor search | Provides a transparent baseline without approximation or external vector services |
| Sequential model lifecycle | Avoids requiring simultaneous model residency on a 4 GiB GPU |
| C++/Python process separation | Combines native application control with the pretrained Python model ecosystem |
| Local Unix domain socket | Enables structured, local communication and independent worker recovery |
| Explicit REVIEW state | Prevents missing evidence and uncertainty from silently becoming PASS |
| SQLite + local evidence files | Provides traceable inspection records without external infrastructure |

## Known Limitations

- Real-product evaluation covers only the MVTec AD bottle category and its official test split.
- The reported MVTec AD bottle results evaluate surface inspection.
- Anomaly masks overestimate defect regions; patch scores are not calibrated defect probabilities.
- Edge-anchored tiling can generate nearly duplicate regions.
- FP32 is the validated model precision; FP16 has not been validated.
- Production cycle times and robustness across different lighting conditions remain outside the reported evaluation.
- A fresh Debian installation and remote CI have not been independently validated.
- This is a research and educational prototype, not a certified production inspection system.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [Technical guide](docs/TECHNICAL_GUIDE.md)
- [Design decisions](docs/DESIGN_DECISIONS.md)
- [Interface contracts](docs/INTERFACES.md)
- [Surface inspection](docs/SURFACE_INSPECTION.md)
- [Known limitations](docs/KNOWN_LIMITATIONS.md)
- [Risk register](docs/RISK_REGISTER.md)

## Third-Party Resources and Licensing

VisionForge is a personal educational engineering project. Its original integration code and inspection logic are distinct from third-party pretrained models and datasets.

- **DINOv3** — Meta AI, [official repository and license](https://github.com/facebookresearch/dinov3).
- **SAM 2.1** — Meta AI, [official repository](https://github.com/facebookresearch/sam2), Apache 2.0 license.
- **MVTec AD** — MVTec Software GmbH, [official dataset and publication](https://www.mvtec.com/research-teaching/datasets/mvtec-ad), CC BY-NC-SA 4.0.

Model weights, datasets, generated reference embeddings and inspection evidence are maintained locally and are not distributed by this repository. Obtain third-party assets independently and comply with their applicable terms. Consult [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) before redistribution or packaging.

No independent license is asserted for the original VisionForge source code in this README; the repository owner must establish the intended source-code license separately.
