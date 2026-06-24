# yzu_project
# 滅火器即時偵測系統
YZU Campus Smart Object Detection - Fire Extinguisher Real-time Detection System

本專案為定位滅火的智慧偵測系統。

## 專題目標
* **應用環境**：元智大學校園環境。
* **偵測目標**：滅火器
* **核心功能**：透過筆電或 USB 攝影機進行即時影像串流輸入，並在畫面上精準繪製綠色偵測框（Bounding Box）與標籤。

---

##  環境安裝與需求
本專案開發環境使用 **Anaconda** 進行管理，Python 版本為 `3.10.20`。

### 1. 建立並啟動虛擬環境
打開 Anaconda Prompt 並執行以下指令建立專屬環境（若已建立則直接啟動）：
```bash
conda create -n yzu_final python=3.10.20 -y
conda activate yzu_final
