# wxhl-gallery-assets · 无限回廊角色图鉴图床仓库

本仓库托管无限回廊小手机「角色图鉴」app 的角色立绘。

- `images/`：立绘大图（文件名即标题，格式：`角色名-数字.jpg` / `.png` / `.webp`，例：`雪莉-1.jpg`）
- `thumbs/`：同文件名缩略图（可选；没有缩略图时 Worker 自动回退用 `images/` 大图）

## 以后怎么加图 / 换图

两种方式任选：

1. **最省事（网页拖拽）**：直接在 GitHub 网页点进 `images/` → `Add file` → `Upload files`，把新图（按 `角色名-数字.png` 或 `.jpg` 命名）拖进去点 Commit。Worker 最迟 10 分钟自动拉到（不传缩略图也能正常显示）。
2. **用同步脚本（推荐，自动压图 + 生成缩略图）**：把新图放进本地 `D:\zhuomian\无限回廊\封面图\无限回廊封面图`，在主仓库运行：
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts/sync-gallery.ps1
   ```
   会自动把新图转高清 JPG + 生成缩略图并 `git push` 上来。
