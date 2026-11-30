# 115_1_REPORT

# 系統分析與設計專題：冰箱效期管家

## 1. 組員名單與任務分工（作業 1 & 2）
*(若組長另有指定，請自行調整職位欄位)*

| 職位 | 學號 | 姓名 | 負責任務 |
| :-: | :-: | :-: | :-- |
| 組長 | C113118132 | 林紹評 | 專案統籌、GitHub 維護、需求分析與系統整合 |
| 組員 | C113118117 | 黃智偉 | UML 系統分析圖表繪製（使用案例、類別、循序、活動圖） |
| 組員 | C113118119 | 劉雨承 | UI/UX 介面設計、簡報製作、資料庫與功能測試 |

## 2. 專題題目與內容簡介
* **專題題目**：冰箱效期管家（Fridge Expiration Manager）
* **專題內容**：針對現代家庭與租屋族常因忘記冰箱食材存放時間而造成食物過期浪費的問題，本系統提供食材登錄、分類管理、保存期限追蹤、即期自動推播提醒，以及消耗／丟棄紀錄統計等功能，協助使用者有效管理冰箱庫存、減少食材浪費。

---

## 3. 專題甘特圖（10/1 ～ 12/21）
```mermaid
gantt
    title 冰箱效期管家 專題時程規劃
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%d

    section 規劃與分析
    專題定案與組員分工       :crit, a1, 2026-10-01, 10d
    需求訪談與使用案例分析   :crit, a2, after a1, 15d

    section 系統設計
    UML 類別、循序與活動圖   :crit, a3, after a2, 16d
    UI 分鏡板與介面設計      :a4, after a2, 18d
    資料庫 ERD 設計          :a5, after a3, 10d

    section 實作與結案
    核心功能原型實作與測試   :crit, a6, after a4 a5, 20d
    期末簡報製作與總彩排     :crit, a7, after a6, 11d
```

---

## 4. 專題 PERT/CPM 圖

```mermaid
%%{init: {'flowchart': {'htmlLabels': false}}}%%
graph TD
    A[任務1：定案與分工 - 10天] --> B[任務2：需求與使用案例 - 15天]
    B --> C[任務3：UML系統設計 - 16天]
    B --> D[任務4：UI分鏡板設計 - 18天]
    C --> E[任務5：資料庫ERD設計 - 10天]
    D --> F[任務6：原型實作與測試 - 20天]
    E --> F
    F --> G[任務7：期末報告準備 - 11天]

    style A fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style B fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style C fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style E fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style F fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style G fill:#3d1a1a,stroke:#ff4d4d,stroke-width:2px,color:#ffffff
    style D fill:#1f2937,stroke:#6b7280,stroke-width:1px,color:#ffffff
```

* **關鍵路徑**：`1 → 2 → 3 → 5 → 6 → 7`（總計 82 天，涵蓋 10/1 ～ 12/21）
