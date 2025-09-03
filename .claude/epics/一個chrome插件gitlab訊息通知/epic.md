---
name: 一個chrome插件gitlab訊息通知
status: backlog
created: 2025-09-03T06:29:35Z
progress: 0%
prd: .claude/prds/一個chrome插件gitlab訊息通知.md
github: https://github.com/MarkLiu1205/GitlabNotify/issues/1
---

# Epic: 一個chrome插件gitlab訊息通知

## Overview
實作一個輕量級 Chrome 插件，透過 GitLab API 輪詢機制提供即時通知功能。核心架構採用 Manifest V3 規範，使用 Service Worker 進行背景輪詢，並整合 Chrome Notifications API 提供原生通知體驗。插件將專注於 MR 和 Code Review 評論的即時推送，解決開發者需要手動刷新頁面的痛點。

## Architecture Decisions

### 技術選型
- **Chrome Extension Manifest V3**: 採用最新規範確保長期相容性
- **TypeScript**: 提供型別安全和更好的開發體驗
- **Service Worker**: 背景輪詢和通知處理
- **Chrome Storage API**: 本地資料儲存（加密 Token、設定、通知歷史）
- **GitLab REST API v4**: 穩定且功能完整的 API 介面

### 設計模式
- **輪詢策略**: 智慧輪詢，根據活動頻率動態調整（5-10秒）
- **狀態管理**: 使用 Chrome Storage 進行持久化，避免複雜的狀態管理庫
- **模組化架構**: 將功能拆分為獨立模組（API、通知、儲存、UI）

### 簡化決策
- 使用 Chrome 內建的通知和儲存 API，避免引入額外依賴
- 採用輪詢而非 WebSocket，簡化實作並確保穩定性
- UI 使用原生 HTML/CSS，避免框架帶來的複雜性

## Technical Approach

### Frontend Components
1. **Popup UI (popup.html)**
   - 未讀通知列表顯示
   - 快速操作按鈕（標記已讀、勿擾模式）
   - 使用原生 DOM 操作，保持輕量

2. **Options Page (options.html)**
   - GitLab 連線設定（URL、Token）
   - 通知偏好設定（類型、聲音、過濾）
   - 專案選擇介面

3. **Badge Management**
   - 動態更新插件圖標上的未讀計數
   - 使用 Chrome Action API

### Backend Services
1. **Service Worker (background.js)**
   - 核心輪詢邏輯（每 10 秒）
   - 通知去重和過濾
   - API 請求管理和重試機制

2. **GitLab API Client**
   - 封裝 API 請求（MR、討論、評論）
   - Token 驗證和錯誤處理
   - 請求速率限制管理

3. **Notification Manager**
   - Chrome Notifications API 整合
   - 通知模板和格式化
   - 點擊事件處理（開啟 GitLab 頁面）

### Infrastructure
1. **資料儲存結構**
   ```javascript
   {
     settings: { token, gitlabUrl, projects, filters },
     notifications: { unread: [], history: [] },
     cache: { lastCheck, mrStates }
   }
   ```

2. **安全考量**
   - Token 使用 Chrome Storage 加密 API
   - 內容安全政策（CSP）配置
   - 權限最小化原則

## Implementation Strategy

### 開發階段
1. **Phase 1 - 基礎架構** (1 週)
   - Manifest V3 設定
   - Service Worker 基礎架構
   - GitLab API 客戶端

2. **Phase 2 - 核心功能** (2 週)
   - MR 和評論輪詢邏輯
   - 通知系統實作
   - 基本 UI（Popup + Badge）

3. **Phase 3 - 進階功能** (1 週)
   - 設定頁面和過濾功能
   - 通知歷史和管理
   - 效能優化

### 風險緩解
- API 速率限制：實作智慧輪詢和快取機制
- Token 安全：使用 Chrome 加密儲存
- 效能問題：限制通知歷史大小，優化輪詢邏輯

### 測試策略
- 單元測試：API 客戶端、通知過濾邏輯
- 整合測試：完整通知流程
- 手動測試：不同 GitLab 專案配置

## Task Breakdown Preview

簡化後的任務清單（限制在 10 個以內）：

- [ ] **初始化專案**: 建立 TypeScript 專案結構和 Manifest V3 配置
- [ ] **GitLab API 客戶端**: 實作 API 封裝和認證機制
- [ ] **Service Worker 核心**: 建立背景輪詢和事件處理架構
- [ ] **通知系統**: 整合 Chrome Notifications API 和點擊處理
- [ ] **Popup UI**: 開發通知列表和快速操作介面
- [ ] **設定頁面**: 實作 GitLab 連線和通知偏好設定
- [ ] **資料管理**: 實作儲存邏輯和通知歷史管理
- [ ] **過濾功能**: 加入專案和事件類型過濾
- [ ] **測試和優化**: 完整測試和效能調校
- [ ] **打包發布**: 準備 Chrome Web Store 提交

## Dependencies

### 外部服務
- GitLab.com API (v4)
- Chrome Web Store（發布）
- Chrome Extension APIs（運行環境）

### 開發依賴
- TypeScript 編譯器
- Chrome 瀏覽器（開發測試）
- 基本打包工具（webpack 或 rollup）

### 前置條件
- GitLab Personal Access Token（使用者提供）
- Chrome 瀏覽器（使用者環境）

## Success Criteria (Technical)

### 效能基準
- 輪詢延遲 < 10 秒
- 記憶體使用 < 50MB（優化目標）
- 啟動時間 < 1 秒

### 品質門檻
- 無記憶體洩漏
- API 錯誤處理完整
- 通知去重準確率 100%

### 驗收標準
- 支援多專案同時監控
- 通知點擊正確跳轉
- 設定即時生效

## Estimated Effort

### 總體時程
- **總工期**: 4-5 週
- **開發人力**: 1 名前端工程師
- **測試人力**: 與開發並行

### 資源需求
- Chrome 開發者帳號（一次性 $5）
- GitLab 測試環境
- 基本開發工具

### 關鍵路徑
1. Service Worker 架構（第 1 週）
2. GitLab API 整合（第 2 週）
3. 通知系統完成（第 3 週）
4. 測試和優化（第 4 週）

## Tasks Created
- [ ] 001.md - 初始化專案 (parallel: true)
- [ ] 002.md - GitLab API 客戶端 (parallel: false)
- [ ] 003.md - Service Worker 核心 (parallel: false)
- [ ] 004.md - 通知系統 (parallel: false)
- [ ] 005.md - Popup UI (parallel: true)
- [ ] 006.md - 設定頁面 (parallel: true)
- [ ] 007.md - 資料管理 (parallel: false)
- [ ] 008.md - 過濾功能 (parallel: false)
- [ ] 009.md - 測試和優化 (parallel: false)
- [ ] 010.md - 打包發布 (parallel: false)

Total tasks: 10
Parallel tasks: 3
Sequential tasks: 7
Estimated total effort: 78 hours