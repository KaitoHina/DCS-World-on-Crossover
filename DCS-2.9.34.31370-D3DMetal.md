# DCS 2.9.34.31370 的 D3DMetal 補丁

這份文件說明本 fork 新增的支援，以及如何在現有 CrossOver bottle 使用。完整的全新安裝流程請參閱 [主指南](DCS-CrossOver-clean-install.md)。

## 這次做了甚麼

- 讓 `setup_dcs_crossover.py` 辨識 DCS `2.9.34.31370` 的 `bin/dx11backend.dll`，同時保留原有 `2.9.30.28738` 支援。
- 沿用原補丁的 13 位元組修改：在檔案偏移 `0x1A83F` 檢查 `QueryInterface` 的結果，失敗時跳過無效指標的使用。
- 寫入前核對整個原始 DLL、目標函式、補丁位置及最終 DLL 的 SHA-256。已打好且雜湊相符的 DLL 會保持原樣；未知 DLL 會被拒絕。
- 讓唯讀 `--check` 辨識新版補丁，並讓 `--undo-compatibility` 驗證備份後還原，包括早期測試安裝所保存的原始 DLL 與收據。
- 更新測試、安裝 ZIP 和主指南。倉庫與 ZIP 都**不包含遊戲 DLL**。

| DCS 版本 | 原始 DLL SHA-256 | 補丁後 DLL SHA-256 |
| --- | --- | --- |
| 2.9.30.28738 | `e66f5b1c8a2f22b909ddeddbd3e12049a58962035aeb544b32e5314509c54ae3` | `389ffe5eb81341092ce3004eb4b86bfbfe3b7cf3dfb143b212223e7e8e968697` |
| 2.9.34.31370 | `0b168b941975d87d27440036fbcb8469e06e31d89f03fee0bd1641cf209b5b49` | `514879d6dc11ce6ef804bfdb864351339bb0e0aa5c0472e86596e927397ad40b` |

版本號只供識別；工具實際依 DLL 的**完整雜湊**決定能否補丁。遊戲更新或修復後若 DLL 不符，請先停止，勿把舊版 DLL 複製到新版遊戲。

## 在現有 bottle 使用

1. 從此 fork 下載 [DCS-CrossOver-Setup.zip](DCS-CrossOver-Setup.zip) 並解壓。保持其中三個檔案在同一資料夾。
2. 關閉 DCS、DCS 更新器及 CrossOver 介面。在終端機進入解壓後的 `DCS-CrossOver-Setup` 資料夾。
3. 將下列 `/path/to/your/DCS-bottle` 換成 bottle 的完整 **Mac 路徑**，先預覽，再執行設定：

```sh
python3 setup_dcs_crossover.py \
  --bottle "/path/to/your/DCS-bottle" \
  --graphics d3dmetal --dry-run

python3 setup_dcs_crossover.py \
  --bottle "/path/to/your/DCS-bottle" \
  --graphics d3dmetal
```

設定會處理此 bottle 的 D3DMetal、MSync、CrossOver DLSS 橋接、DLL overrides、啟動偏好、Apache 字型及多人 VoiceChat guard。若新版 DLL 已在早期測試中打好補丁，工具會驗證它，不會重複改寫。它不會修改 CrossOver 應用程式或其他 bottle。

如果提示缺少 Visual C++、shader compiler 或核心字型，可在設定指令後加 `--dependencies` 安裝缺少的必備元件。Segoe UI Symbol 必須已在 bottle 中，或由本機 Office 安裝提供；必要時用 `--font "/path/to/seguisym.ttf"` 指定有效字型。工具不提供 Microsoft 字型檔案。

完成後執行唯讀檢查：

```sh
python3 setup_dcs_crossover.py \
  --bottle "/path/to/your/DCS-bottle" \
  --graphics d3dmetal --check
```

看到 `PASS (configuration only)` 表示檔案和設定相符；它不保證每個任務都能正常運行。之後從 CrossOver 啟動此安裝的 `C:\Program Files\Eagle Dynamics\DCS World\bin\DCS.exe`。

在測試用的 `2.9.34.31370` 安裝中，`bin/DCS.exe` 與 `bin-mt/DCS.exe` 的 SHA-256 完全相同。實際從 `bin/DCS.exe` 啟動的日誌明確顯示 `DCS/2.9.34.31370 (x86_64; MT; ...)`，並載入 `bin/dx11backend.dll`。因此此版本的 `bin/DCS.exe` **確實以 MT 模式運行**。兩個路徑會載入各自目錄的 renderer；本工具只驗證及補丁 `bin/dx11backend.dll`，`bin-mt/dx11backend.dll` 未打補丁，所以請使用 `bin/DCS.exe`。

## 還原與更新

設定會在 `<bottle>/.dcs-crossover-setup/backups/` 建立備份。若要撤銷，先關閉 DCS 與更新器，再預覽：

```sh
python3 setup_dcs_crossover.py \
  --bottle "/path/to/your/DCS-bottle" \
  --undo-compatibility --dry-run

python3 setup_dcs_crossover.py \
  --bottle "/path/to/your/DCS-bottle" \
  --undo-compatibility
```

`--undo-compatibility` 會一併撤銷工具擁有的多人 guard 和 Apache 字型；還原原始 renderer 時，也會把 D3DMetal backend 改為 DXMT。它只接受與目前補丁及版本相符的原始 DLL 備份。早期 `2.9.34.31370` 測試安裝的備份須有相符的 `receipt.json`。若遊戲更新已換掉 DLL，還原流程會保留更新後的檔案。

DCS 更新後先執行 `--check`。若工具回報 `Unsupported dx11backend.dll`，代表該 DLL 尚未經驗證；不要強行套用這份補丁。`--graphics dxmt` 可以跳過 renderer 補丁，但在先前的 Apache 測試中 DXMT 曾發生 Metal assertion。

## 驗證範圍

35 項隔離測試通過；新版補丁的輸出已與本機實際原始及補丁 DLL 逐位元組比對。使用者確認 Su-25T 訓練可進入座艙，記錄中的該次運行正常結束。新版的其他機型、多人伺服器完整性檢查及長時間穩定性尚未驗證。
