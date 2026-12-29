# Anton Myronenko

**Computer Vision · Machine Learning · Robotics**

M.Sc. in Automation, Computer-Integrated Technologies & Robotics (Igor Sikorsky Kyiv Polytechnic Institute). I build computer vision and perception pipelines (`PyTorch`, `YOLO`, `OpenCV`, `ONNX`) grounded in physical sensing, state estimation, and control (`Kalman filtering`, `INS/GNSS`, optical/CCD systems, `CAD/FEA`).

Hands-on industry background: QA Test Engineer at Ajax Systems (security IoT devices), plus EV, UAV and electronics manufacturing.

---

## Featured Project

### [carpartseg-yolo-benchmark](https://github.com/antohaoc/carpartseg-yolo-benchmark) — Automotive Part Instance Segmentation & Statistical Audit

End-to-end training, evaluation, and deployment benchmark across **YOLOv8n**, **YOLO11n**, and **YOLO26n** (`freeze = 0 / 6 / 10`, 9 configurations) on **Carparts-Seg** (3,833 images, 23 classes):

- **Benchmark results:** `YOLO26n (freeze=0)` leads on masks (**mAP50-95(M) = 0.602**, **Micro-F1 = 0.772**, **Macro-F1 = 0.750**); `YOLO11n (freeze=0)` leads on bounding boxes (**mAP50-95(B) = 0.618**).
- **Augmentation bug discovery:** Diagnosed `fliplr = 0.5` without left/right label swapping as a primary driver of side-class confusion (`s_cross` up to **21.9%** on `YOLO26n f10`).
- **Data quality & statistical validation:** Flagged **14 / 276 (5.1%)** test near-duplicates via perceptual hashing (`pHash`, Hamming ≤ 6) and validated freezing effects with paired bootstrap (*B* = 10,000) + Holm multiple-testing correction (9/132 significant degradations, 0 improvements).
- **Deployment tooling:** Interactive Streamlit app, containerized `Dockerfile`, and PyTorch vs. ONNX Runtime latency/FPS benchmark script.

<table>
  <tr>
    <td align="center"><img src="assets/carpartseg_inference.png" width="420" alt="CarPartSeg inference: original photo vs YOLO26n f0 predicted masks"><br><sub>CarPartSeg inference — original photo vs. predicted masks (<code>YOLO26n f0</code>)</sub></td>
    <td align="center"><img src="assets/bootstrap_holm.png" width="420" alt="Paired bootstrap ΔF1 with 95% CI and Holm correction"><br><sub>Paired bootstrap ΔF1 (<code>B = 10,000</code>) with 95% CI &amp; Holm correction</sub></td>
  </tr>
</table>

---

## Engineering & Academic Portfolio

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [Master-s-diploma](https://github.com/antohaoc/Master-s-diploma) | M.Sc. Thesis (95/100, Dec 2026) | Full 154-page thesis, 31-slide defense deck, 9-model class collages &amp; error analysis (`results/`), Colab notebooks, Streamlit app, and code appendices |
| [Master-s-coursework](https://github.com/antohaoc/Master-s-coursework) | M.Sc. Coursework (2025–2026) | [Computer Vision](https://github.com/antohaoc/Master-s-coursework/tree/main/semester-01/01-computer-vision) (OpenCV, [YOLOv3](https://github.com/antohaoc/Master-s-coursework/tree/main/semester-01/01-computer-vision/practicals/pract05_yolov3), CNN), [DSP](https://github.com/antohaoc/Master-s-coursework/tree/main/semester-01/02-dsp-image-processing) (FFT, wavelets, FIR/IIR filters, image restoration), [Modern Control Theory](https://github.com/antohaoc/Master-s-coursework/tree/main/semester-01/03-modern-control-theory) (Kalman filtering), [Navigation Systems](https://github.com/antohaoc/Master-s-coursework/tree/main/semester-02/01-navigation-systems) (BINS/GNSS, Allan variance), Simulink/MATLAB |
| [Bachelor-s-coursework](https://github.com/antohaoc/Bachelor-s-coursework) | B.Sc. Coursework (2021–2025) | Python, C#, C++, MATLAB/Simulink, ANSYS FEA (Workbench projects via Releases), SolidWorks/AutoCAD |
| [Bachelor-s-diploma](https://github.com/antohaoc/Bachelor-s-diploma) | B.Sc. Diploma (89/100, Jun 2025) | 0.4–1.0 µm linear-CCD optical spectrometer (`TH7814A`, `GR25-0305`): aberration analysis (Aber) and 3D mechanical CAD/drawings (SolidWorks) |

---

## Technical Stack

- **Computer Vision & ML:** Python, PyTorch, Ultralytics YOLO, OpenCV, ONNX Runtime, NumPy, SciPy, pandas, Matplotlib
- **Control, Navigation & Sensing:** Kalman Filtering, BINS/GNSS, Allan Variance, Digital Signal Processing, MATLAB / Simulink
- **Engineering & Deployment:** Docker, Streamlit, Git, C#, C++, SolidWorks, ANSYS

## Education

**Igor Sikorsky Kyiv Polytechnic Institute (KPI)**
- **M.Sc.** — Automation, Computer-Integrated Technologies & Robotics (2025–2026) · Thesis: **95/100**
- **B.Sc.** — Automation & Computer-Integrated Technologies (2021–2025) · Diploma: **89/100**

