---
name: run-clip-cutter
description: 讀取 output/ 的 CSV 時間戳，用 ffmpeg 剪出短片段並燒錄對應字幕，輸出至 output/clips/。Run, cut, clip, ffmpeg, subtitle, 剪輯, 字幕, 短片段
---

# 精華短片剪輯器

讀取 `output/*_viral_segments.csv` 的時間戳與建議標題，為每個片段：

1. **剪輯原始片段**（含降噪，無疊字）
2. 燒錄對應字幕，輸出至 `output/clips/`

Driver：`.claude/skills/run-clip-cutter/driver.py`  
Input：`output/*_viral_segments.csv` + `output/<video>.*`（若 output/ 無影片則自動從 upload/ 複製）  
Output：`output/clips/clip_<序號>_<起始時間>.mp4`

## Prerequisites

```bash
brew install ffmpeg
```

## Run

```bash
python3 .claude/skills/run-clip-cutter/driver.py
```

若 `output/` 有多個 CSV，互動選擇。單一 CSV 自動執行。

## Gotchas

- **時間精度**：`-ss` 在 B-frame 影片上可能有 ±1 秒誤差。
- **`-t` vs `-to`**：使用 `-t duration` 而非 `-to end`，避免 input-seek 模式下 `-to` 從輸出起算造成片段過長。
- **無音訊片段**：若原始影片無音訊軌，driver 自動補靜音軌以維持相容性。

## Troubleshooting

| 問題 | 解法 |
|---|---|
| `ffmpeg: command not found` | `brew install ffmpeg` |
| `output/ 中沒有找到 *_viral_segments.csv` | 先執行 `/run-viral-analyzer` |
| 找不到原始影片 | 確認 `output/` 或 `upload/` 內有與 CSV 同名的影片檔 |
