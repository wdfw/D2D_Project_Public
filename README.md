# Die-to-Die RDL Routing Results

## 中文

### 專案問題

本專案研究先進封裝中的 Die-to-Die（D2D）重佈線層（Redistribution Layer, RDL）繞線問題。給定兩個 die 上的 bump 位置、訊號配對與製程設計規則，目標是在有限的 RDL 層數內完成所有訊號連線，同時處理下列限制：

- bump、staggered via 與 escape point 的幾何位置；
- routing channel 與 edge capacity；
- 線寬、線距及 via/pad 間距等設計規則；
- 線路交叉、壅塞與障礙物；
- power/ground bump、power/ground plane 與 ground shielding；
- 多層分配、線長與繞線品質。

本資料夾提供不同規模與 bump 分布下的多層 RDL 繞線結果，方便比較各測試案例的幾何特性與最終繞線情形。此公開資料夾不包含專案原始碼。

### 專案結構

```text
D2D_Project/
├── README.md
├── papers/
│   └── *.pdf
└── results/
    └── <case_name>/
        ├── RDL_1.png
        ├── RDL_2.png
        └── ...
```

- `results/`：各測試案例的繞線結果。每個案例依 RDL 層分別提供一張完整電路圖。
- `papers/`：與本專案方法及研究背景相關的論文 PDF。
- `README.md`：專案問題與資料夾內容說明。

### 圖片說明

每張 `RDL_X.png` 對應第 X 層的完整繞線結果。圖片以多個 GUI 區域分別繪製後合併，以保留大尺寸測試案例的解析度與完整範圍。

---

## English

### Problem Statement

This project studies Die-to-Die (D2D) routing on redistribution layers (RDLs) for advanced packages. Given bump locations on two dies, signal pair assignments, and fabrication design rules, the objective is to complete all signal connections using a limited number of RDLs while considering:

- the geometry of bumps, staggered vias, and escape points;
- routing channels and edge capacities;
- line width, line spacing, and via/pad clearance rules;
- crossings, congestion, and routing obstacles;
- power/ground bumps, power/ground planes, and ground shielding;
- layer assignment, wire length, and overall routing quality.

This directory provides multilayer RDL routing results for test cases with different sizes and bump distributions. The images support visual comparison of testcase geometry and final routing behavior. The project source code is not included in this public directory.

### Repository Structure

```text
D2D_Project/
├── README.md
├── papers/
│   └── *.pdf
└── results/
    └── <case_name>/
        ├── RDL_1.png
        ├── RDL_2.png
        └── ...
```

- `results/`: Routing results grouped by testcase. Each image contains the complete routed layout of one RDL.
- `papers/`: PDF papers related to the routing method and research background.
- `README.md`: A bilingual description of the routing problem and directory contents.

### Result Images

Each `RDL_X.png` represents the complete routing result of layer X. Large layouts are rendered from multiple GUI regions and merged to preserve both image resolution and full-layout coverage.
