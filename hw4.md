# 小組作業 4：UML 系統設計圖（冰箱效期管家）

## 1. UML 類別圖 (Class Diagram)
```mermaid
classDiagram
    class User {
        +int userId
        +String username
        +String email
        +int remindDaysBefore
        +login()
        +updateSettings()
    }

    class FridgeItem {
        +int itemId
        +String itemName
        +int quantity
        +String storageZone
        +Date expiryDate
        +String status
        +addItem()
        +updateQuantity()
        +markAsConsumed()
    }

    class Category {
        +int categoryId
        +String categoryName
        +getItemsByCategory()
    }

    class Notification {
        +int notifyId
        +String message
        +DateTime sendTime
        +boolean isRead
        +sendAlert()
        +markAsRead()
    }

    User "1" --> "0..*" FridgeItem : 管理
    Category "1" --> "0..*" FridgeItem : 分類
    FridgeItem "1" --> "0..*" Notification : 觸發提醒
    User "1" --> "0..*" Notification : 接收
```

---

## 2. 使用案例 1（UC1：新增與管理食材）

### 循序圖 (Sequence Diagram)
```mermaid
sequenceDiagram
    actor User as 一般使用者
    participant UI as 新增食材介面
    participant Ctrl as 食材管理模組
    participant DB as 資料庫

    User->>UI: 輸入食材名稱、數量、效期
    UI->>Ctrl: 送出新增請求
    Ctrl->>Ctrl: 驗證欄位與日期格式
    alt 驗證成功
        Ctrl->>DB: 寫入食材資料 (INSERT)
        DB-->>Ctrl: 回傳新增成功
        Ctrl-->>UI: 顯示成功並更新清單
    else 驗證失敗
        Ctrl-->>UI: 顯示欄位錯誤訊息
    end
```

### 活動圖 (Activity Diagram)
```mermaid
flowchart TD
    Start((開始)) --> Input[輸入食材名稱、數量與效期]
    Input --> Check{資料格式是否正確?}
    Check -- 否 --> Err[顯示錯誤提示]
    Err --> Input
    Check -- 是 --> Save[寫入冰箱資料庫]
    Save --> Refresh[更新主畫面庫存清單]
    Refresh --> End((結束))
```

---

## 3. 使用案例 2（UC2：查詢與篩選庫存）

### 循序圖 (Sequence Diagram)
```mermaid
sequenceDiagram
    actor User as 一般使用者
    participant UI as 庫存清單介面
    participant Ctrl as 查詢模組
    participant DB as 資料庫

    User->>UI: 選擇篩選條件／輸入關鍵字
    UI->>Ctrl: 傳送查詢條件
    Ctrl->>DB: 查詢符合條件的食材 (SELECT)
    DB-->>Ctrl: 回傳食材清單
    Ctrl->>Ctrl: 依效期計算狀態標籤（正常/即期/過期）
    Ctrl-->>UI: 渲染排序後的食材列表
```

### 活動圖 (Activity Diagram)
```mermaid
flowchart TD
    Start((開始)) --> Open[進入我的冰箱清單]
    Open --> Filter[輸入關鍵字或選擇篩選條件]
    Filter --> Query[系統查詢資料庫]
    Query --> HasData{是否有符合資料?}
    HasData -- 是 --> Show[依效期遠近與顏色標籤顯示清單]
    HasData -- 否 --> Empty[顯示「查無符合食材」提示]
    Show --> End((結束))
    Empty --> End
```

---

## 4. 使用案例 3（UC3：效期到期提醒通知）

### 循序圖 (Sequence Diagram)
```mermaid
sequenceDiagram
    participant Cron as 系統排程器
    participant Alert as 提醒服務模組
    participant DB as 資料庫
    actor User as 一般使用者

    Cron->>Alert: 每日定時觸發檢查
    Alert->>DB: 查詢即將到期或已過期食材
    DB-->>Alert: 回傳即期食材清單
    opt 清單不為空
        Alert->>DB: 建立通知紀錄
        Alert->>User: 發送即期提醒推播通知
    end
```

### 活動圖 (Activity Diagram)
```mermaid
flowchart TD
    Start((開始)) --> Trigger[每日定時排程觸發]
    Trigger --> Scan[掃描所有未消耗食材的效期]
    Scan --> Check{是否有即期或過期食材?}
    Check -- 否 --> End((結束))
    Check -- 是 --> Build[整理即將到期清單並產生通知訊息]
    Build --> Push[推播提醒給使用者]
    Push --> End
```
