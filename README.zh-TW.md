<p align="center">
   <a href="https://ko-fi.com/B0B71HZTAX" target="_blank" rel="noopener noreferrer">
      <img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support on Ko-fi"/>
   </a>
</p>

# Decky DLSS Enabler

[English](README.md) | [繁體中文 (台灣)](README.zh-TW.md)

這是一款用於 Steam Deck 的 Decky 外掛，可針對個別遊戲管理與套用 DLSS Enabler。

針對選定的 Steam 遊戲，本外掛會執行以下動作：

- 自動定位有效的遊戲執行檔目錄
- 將內附的 DLSS Enabler 代理檔案以指定 DLL 名稱複製至遊戲目錄
- 若原本已有原廠 DLL，自動備份為 `<name>.backup`
- 寫入管理標記檔案以便後續準確清理
- 移除補丁（unpatch）時還原原始 DLL
- 套用補丁期間將 Steam 啟動選項替換為：
  - `WINEDLLOVERRIDES=<method>=n,b`
  - `SteamDeck=0 %command%`
- 移除補丁時還原原本的 Steam 啟動選項
- 支援選用安裝實驗性 FSR4 INT8 4.0.2b 輔助檔案（`amd_fidelityfx_dx12.dll`、`amd_fidelityfx_upscaler_dx12.dll` 與 `OptiScaler.ini`）

內附檔案：

- `bin/version.dll`（DLSS Enabler）
- 版本 `4.4.0.2-dev`
- 選用實驗性 FSR4 輔助套件：
  - `bin/amd_fidelityfx_dx12.dll`
  - `bin/amd_fidelityfx_upscaler_dx12.dll`（`4.0.2b`）

## 致謝

Artur Graniszewski - [Dlss Enabler](https://github.com/artur-graniszewski/dlss-enabler-main)

OptiScaler team - [OptiScaler](https://github.com/optiscaler/OptiScaler)

Deck Wizard - 早期測試、社群支援、[教學](https://github.com/artur-graniszewski/dlss-enabler-main)與展示影片
