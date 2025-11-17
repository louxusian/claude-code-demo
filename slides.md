---
marp: true
theme: gaia
paginate: true
backgroundColor: #fff
style: |
  section {
    font-size: 24px;
  }
  h1 {
    font-size: 48px;
  }
  h2 {
    font-size: 36px;
  }
  h3 {
    font-size: 24px;
    margin-top: 1.2rem;
  }
  table {
    font-size: 20px;
  }
  code {
    font-size: 18px;
  }
  section.lead {
    display: flex !important;
    flex-direction: column !important;
    justify-content: center !important;
    text-align: left !important;
    align-items: flex-start !important;
  }
  section.lead h1,
  section.lead h2,
  section.lead p {
    text-align: left !important;
    margin-left: 0 !important;
    align-self: flex-start !important;
  }
---

<!--
_class: lead
_paginate: false
-->

# Claude Code 開發經驗分享

```zsh

   ▐▛███▜▌   Claude Code v2.0.37   
  ▝▜█████▛▘  Sonnet 4.5 · Claude Pro  
    ▘▘ ▝▝    /Users/diana/php/flyingv   
  
```

diana @ flyingV

---

## 簡介
### 自我介紹
- flyingV 系統工程師 2018~
- 使用 claude 1y+
- 使用 claude code 3m+

### 系統環境介紹
- laravel, php, mysql
- mvc 架構 laravel blade, js, scss
- 部分使用 vue2 
- 開發環境使用 docker

---

## Claude Code 基本用法

### 安裝 [文件](https://code.claude.com/docs/en/overview)
  
啟動互動模式
```
cd ~/php/flyingv/
claude
```

登入
```
/login
```

初始化 `CLAUDE.md` 
```
/init
```

---

## Claude Code 基本用法

### 常用功能
- `@` 引用特定檔案 or 拖曳檔案到 terminal 
-  `/resume` `/continue` 恢復之前的對話
- `/export` 匯出對話紀錄
- `/compact` 壓縮對話
- `/clear` 清除對話
- `/ide` vscode 整合
- `shift + tab` plan mode 切換模式 （計畫模式）
  &nbsp;
  ```bash
  ! for bash mode       double tap esc to clear input      ctrl + _ to undo
  / for commands        shift + tab to auto-accept edits   ctrl + z to suspend
  @ for file paths      ctrl + o for verbose output        ctrl + v to paste images
  # to memorize         ctrl + t to show todos
                        tab to toggle thinking
                        shift + ⏎ for newline
  ```

---

## Claude Code 基本用法

### 實用工具
- ccusage 查看 token 用量 `npx ccusage@latest` 

### Tips
- 先使用 plan mode 規劃再執行
- 小步前進，要求小範圍，而非大規模重寫
- 有 5-hour-limit 限制，儘早開啟對話
- 直接對話讓 claude 記錄進度，取代 `/compact`
- 善用 Subagents `/agents` 將任務分派給專門的 AI agent 處理（聽說好用）[文件](https://code.claude.com/docs/en/sub-agents)

---

## 其他工具比較

### vs claude desktop
- 對話紀錄管理方便
- 整合較差，讀取/執行/寫入步驟繁瑣 ex: `read_file 'xxx'`

### vs gemini cli
- 體驗不順暢，工具較不完善
- 回應速度慢

---

## 開發流程

### 傳統流程
```
確認需求 ➜ research ➜ coding ➜ test ➜ 手動記錄 ➜ debug
```

### Claude Code 流程
```
確認需求 ➜ 寫 spec ➜ plan mode ➜ coding ➜ review ➜ test ➜ 記錄 ➜ debug
            ↓                              ↓
           重要                           重要                        
```

- 寫 spec 上下文、需求文件時間增加
- research 時間減少 ➜ plan mode 優秀的實作分析、決策輔助
- coding 時間減少 code 品質提升
- code review 時間增加
- test 測試時間減少

---

## 開發流程

### 後端
- plan mode 模式下先進行規劃，多方案比較，產生 todo
- claude 讀取現有相關檔案及結構，加上 `CLAUDE.md` 及互動的對話就可更加理解
- 限制一次的開發範圍，提高精準度避免發散，比如：
  - 這次只做資料庫結構的討論
  - 設定命名規則
  - 在新增頁面時自行設定 route
  - 指定特定檔案或路徑下做更改
- plan mode 下可讓 claude 展示每個步驟大概的作法，都有達成再執行
- 每個階段完成後自己 review 一次，也請 claude review 他寫的 code，再測試
- 記錄開發進度，調整  `CLAUDE.md` 再進入 plan mode


---
## 開發流程

### 前端
- 一樣也是要 plan mode，跟後端是差不多的步驟

### 切版
- claude 根據截圖畫面切版能力差，根據文字描述則效果不錯

---

## 撰寫 Spec - CLAUDE.md

### 讓 claude 了解現況：系統環境、開發工具、規則、需求
- 在專案中建立 CLAUDE.md 檔案
- 重複使用：系統環境描述、開發工具、資料庫結構、coding style guide 等
- 帶入 gitlab issue
- 針對特定 feature 做具體需求描述
- 開發進度紀錄

---

## CLAUDE.md 結構

- 專案概述
- Technology Stack
- Environment Setup
- Docker Commands
- 程式碼規範
- CSS Coding Style Guide
- Database Migration
- GitLab Issue Feature
- 正在開發功能描述
- 開發進度
- 其他

---

## CLAUDE.md 結構

### 專案概述
```markdown
我們維護一個群眾募資平台。提案者在平台上提案專案，贊助者可以贊助個別專案的回饋。
目前在購買過程中也可以調整同個回饋的數量，也可以在回饋底下購買加購。

我們使用 Laravel 6, PHP 7.3, MariaDB, js, vue2, scss 等做開發。
目前要開發的功能以「GitLab Issue Feature」「正在開發功能描述」為主，
但因描述是從 gitlab issue 複製過來，有一些圖片會看不到。我們新的設計圖在 figma。
```

### Technology Stack
```markdown
- **Backend**: PHP, Laravel, MariaDB
- **Frontend**: Vue.js, React, jQuery, ES6
- **Build Tools**: Webpack, Gulp, Laravel Elixir
- **Styling**: SASS/SCSS
- **Testing**: PHPUnit
- **Services**: AWS S3/SES, Google Analytics, Facebook API, Various payment gateways
```

---

## CLAUDE.md 結構

### Environment Setup
```bash
# Initial setup
composer install
yarn install  # or npm install
bower install
gem install   # For SASS compass support

# Docker setup (alternative)
make init              # Complete Docker setup
make install-dependencies
make build-assets
```

---

## CLAUDE.md 結構

### Docker Commands
```bash
make start            # Start containers
make stop             # Stop containers
make shell            # Access container shell
make logs             # View logs
```

### 程式碼規範
```markdown
- 程式碼註解語言：程式碼中的 `//` 和 `/* */` 註解統一使用英文
- PHPDoc 註解：類別、方法、屬性的 PHPDoc 註解使用英文
- 資料庫 comment：資料庫欄位的 comment() 可以使用中文
- 中文註解轉換：開發過程中遇到舊的中文程式碼註解會統一改為英文
```

---

## CLAUDE.md 結構

### CSS Coding Style Guide
```markdown
If not mentioned, follow https://google.github.io/styleguide/htmlcssguide.html#CSS

### Naming Conventions

#### Class Names
- Separate words in class names by hyphens (kebab-case)
- Use lowercase letters only
- Use descriptive, purpose-focused names
- Use namespacing for components

### Formatting and Syntax

#### General Rules
- Use soft tabs with 2 spaces
- Include one space before the opening brace
- Place the closing brace on a new line
- Include one space after each colon
...
```

---
## CLAUDE.md 結構
### Database Migration
```markdown
### Migration 檔案位置
- 所有 migration 檔案存放在 `database/migrations/`
- 檔案命名格式：`YYYY_MM_DD_HHMMSS_description.php`
```

### 部署流程
```bash
# Staging/Production 環境
php artisan migrate

# 如需要資料轉移，搭配使用 Commands
php artisan some:transfer-command
```

---

## CLAUDE.md 結構

### GitLab Issue Feature
```markdown
## 三、功能描述

### 1. 提案者工具

#### 1.1 贊助名單列表（更名為訂單列表）

##### 1.1.1 訂單列表無資料狀態

* 設計參考：Desktop/2.1.1 提案者-贊助名單＿無資料.pdf
* 當無贊助資料時，顯示空狀態提示
* 提供引導性文字和按鈕引導提案者

##### 1.1.2 訂單列表下載 / 上傳 / 篩選功能區塊

* 設計參考：Desktop/2.1.2 提案者-贊助名單＿有資料.pdf

###### 1.1.2.1 ~~下載所有訂單~~ 下載已付款訂單

* 按鈕功能：取代目前報表下載功能，輸出付款成功訂單 csv 檔至提案信箱。
* 訂單範圍：該專案所有的 success 訂單
* **介面調整：將原本下載所有訂單，改為下載已付款訂單。**
```

---

## CLAUDE.md 結構

### 正在開發的功能
```markdown
- 已完成 1.1 訂單列表功能
- 正在開發 1.2 批次出貨功能（後端重點）
- 需要解決現有 logistics table 與新需求的架構衝突

### 現有架構
- logistics table：一對一關係，專門處理贊助者選擇超商取貨
- user recipients table：設計複雜，更新可能影響其他訂單

### 新需求
- 提案者批次上傳物流追蹤資訊
- 支援部分出貨（一對多關係）
- 需要支援多種物流業者

### 問題
現有的命名結構存在明顯的混淆點。LogisticController 可能與未來的 ShipmentController 產生衝突，
LogisticRepository 雖然目前處理超商取貨，但名稱過於廣泛。updateWithLogistic 方法名稱也缺乏精確性，實際上是在更新超商取貨資訊。
```

---
## CLAUDE.md 結構

### 開發進度 （供 claude 寫入）
```markdown
### 開發進度 2025-9-30: ShipmentUpdated Event/Listener 系統架構優化完成
#### 統一架構模式：採用與 `RewardUpdated` 一致的同步處理模式
- 移除多餘的 `app/Jobs/SendShipmentUpdatedMail.php` Job 檔案
- 修改 `SendShipmentUpdatedMail` Listener 為直接 Mail 發送模式
- 確保與其他更新通知（RewardUpdated、AddOnUpdated）架構一致
#### 修正批次處理變更檢測邏輯：
- 發現並修正 `shipped_at` 日期比較邏輯不一致問題
- 問題根因：比較時使用完整時間戳，但資料庫 `shipped_at` 欄位為 `date` 類型
- 修正方案：統一只比較日期部分 (`Y-m-d`)，避免相同日期被誤判為變更
- 測試驗證：相同 CSV 重複上傳不再產生無效的 activity log 和郵件通知
#### Event/Listener 系統整合：
- 在 `EventServiceProvider` 中正確註冊 ShipmentUpdated Event 和 Listener 綁定
- ProjectDashboardController 和 ShipmentBatchProcessorService 統一使用 Event 觸發
- 優化 import 語句：使用 `use` 語句和 `::class` 替代完整類名路徑
#### 最終架構確立：
- Event → LogShipmentUpdatedActivity (同步記錄) → SendShipmentUpdatedMail (同步通知)
- 決定暫不使用隊列，保持與專案其他更新通知的一致性和簡潔性
- 系統支援手動出貨和批次出貨的統一 Event 處理流程
```
---
## CLAUDE.md 結構

### Tinker 測試指令範例
```bash
# 測試 LogisticsCarrier getTrackingUrl 方法
docker compose run --rm app bash -c "php artisan tinker --execute=\"
echo 'Testing enhanced LogisticsCarrier getTrackingUrl method...' . PHP_EOL;
echo '=== 測試1: 有 placeholder 的 template ===' . PHP_EOL;
\\\$carrier1 = new Ontoo\\\Models\\\LogisticsCarrier();
\\\$carrier1->tracking_url_template = 'https://www.post.gov.tw/track?id={tracking_number}';
echo '有追蹤號: ' . \\\$carrier1->getTrackingUrl('123456') . PHP_EOL;
echo '無追蹤號: ' . \\\$carrier1->getTrackingUrl() . PHP_EOL;

echo '=== 測試2: 無 placeholder 的 template ===' . PHP_EOL;
\\\$carrier2 = new Ontoo\\\Models\\\LogisticsCarrier();
\\\$carrier2->tracking_url_template = 'https://www.example-logistics.com/tracking-page';
echo '有追蹤號: ' . \\\$carrier2->getTrackingUrl('123456') . PHP_EOL;
echo '無追蹤號: ' . \\\$carrier2->getTrackingUrl() . PHP_EOL;

echo '=== 測試3: 無 template ===' . PHP_EOL;
\\\$carrier3 = new Ontoo\\\Models\\\LogisticsCarrier();
\\\$carrier3->tracking_url_template = null;
echo '有追蹤號: ' . \\\$carrier3->getTrackingUrl('123456') . PHP_EOL;
echo '無追蹤號: ' . \\\$carrier3->getTrackingUrl() . PHP_EOL;
\""
```

---

## plan mode 規劃模式
```bash
 ⏸ plan mode on (shift+tab to cycle)
```

<style scoped>
img {
  vertical-align: top;
}
</style>

![w:580](plan1.png) ![w:550](plan2.png)

---

## plan mode 規劃模式
```bash
 ⏸ plan mode on (shift+tab to cycle)
```
```markdown
### 總結
1. 資料庫架構
  - 重命名現有 table（避免職責混淆）
    RENAME TABLE logistics TO pickup_stores;
2. 檔案儲存策略
  - 方案1，簡單且不產生費用
3. 靜態資料管理：
  - 物流業者清單存 DB（支援搜尋）而非 config 檔案  
4. 未來擴展設計
  - 支援物流 API 串接（logistics_carriers.api_supported）
  - 超商物流串接時保留現有 pickup_stores
  - 段階式升級：手動上傳 → API 串接 → 全自動追蹤

### 下一步行動
1. 建立 migration 檔案
2. 建立對應的 Model 檔案
3. 實作 ShipmentUploadService
4. 建立批次出貨的 Controller 和 View
 ```

---

## 測試功能

### 生成測試資料
```
我：找出專案 187, 189 已付款訂單並生成 csv 檔以更新出貨資訊。
   需要不同的資料及格式，考慮極端情況。
   如果沒有足夠測試的訂單，請幫我寫一個 seeder 新增測試訂單。
Claude：好！我來產生各種情況的測試資料...
```

```
📋 系統測試 (9個)
├── error_empty_file.csv
├── error_invalid_header.csv
└── error_over_limit.csv

🎯 專案 p187 (16個)
├── success_whole_orders.csv
├── error_cross_project.csv
└── mixed_success.csv

🎯 專案 p186 (13個)
├── mixed_reward_addon.csv
├── error_invalid_tracking.csv
└── success_addon_shipment.csv
```

---


## 使用 Claude Code 的改變

### 效率提升
- 決策時間
- 開發時間
- 測試時間

### 整體架構完整性
- 可以專注於需求本身，實作有更多方案比較
- 延伸問題思考，發現潛在問題
- 提升程式品質


---

<!--
_class: lead
_paginate: false
-->

# 謝謝聆聽
