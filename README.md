# 賢者之書

勇者在路上聽到的話，一頁一段打中他的短文配一張版畫。內容全部加密，要密碼才看得到。做法照 `~/Sites/adventure-song/`。

- 內容來源：Obsidian `自我成長/RPG世界/賢者之書/`（`封面.png`、`頁/編號 標題.md` 與同名 png）
- 產生網站：`python3 build.py`。密碼從 macOS 鑰匙圈讀，跟冒險之歌共用密碼（服務名稱 `adventure-song`），salt 也相同，明文中間檔放在 repo 外的 `../.sage-book-cache/`
- 只有內容變了的檔案才重新加密，避免 git 歷史變胖
- 直接開某一頁：`?p=0001`
