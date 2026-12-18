# 数独扫雷 · Sudoku Minesweeper

在线免费小游戏：标准 9×9 数独 + 扫雷式隐藏地雷。四种难度：经典（0 雷）、简单（5 雷）、困难（10 雷）、17 数（12 雷），外加每日挑战。

站点地址：https://vocabfan.online/

## 截图

桌面端首页（游戏 + 内容）：

![桌面端首页](https://cdn.jsdelivr.net/gh/yangfanwudi/vocabfan-root@6e8353fab61b905036a8c2725e6638484b38513c/assets/screenshots/home-desktop.jpg)

移动端首页（390×844）：

![移动端首页](https://cdn.jsdelivr.net/gh/yangfanwudi/vocabfan-root@6e8353fab61b905036a8c2725e6638484b38513c/assets/screenshots/home-mobile.jpg)

## 本地运行

```bash
python -m http.server 8080
# 打开 http://localhost:8080/
```

纯静态站点，没有构建步骤，没有后端依赖。自检脚本 `check-site.mjs` 不在本仓库内，位于上层工作流目录（`D:/Projects/AI研究/zcode工作流/scripts/check-site.mjs`），用法 `node <工作流目录>/scripts/check-site.mjs <站点目录>`（检查本地引用、双语标记与基础 SEO）。

## 文件结构

- `index.html` — 游戏 + 首页内容
- `how-to-play.html` — 完整规则
- `strategies.html` — 数独技巧
- `blog.html` / `17-clues.html` / `common-mistakes.html` / `difficulty-guide.html` / `daily-sudoku.html` / `sudoku-minesweeper-difference.html` / `sudoku-terms.html` — 文章页
- `all.html` — 作者全部作品入口
- `terms.html` — 使用条款与内容政策（作者、编辑政策、商标边界）
- `about.html` / `privacy.html` — 关于与隐私政策
- `feedback.html` — 双语反馈页（mailto / Gmail / Issues）
- `style.css` / `sudoku.js` — 样式与游戏逻辑
- `assets/` — favicon、OG 封面与 README 截图
- `sitemap.xml` / `robots.txt` / `ads.txt`

## 部署

推送到 GitHub，仓库 Settings → Pages → Deploy from branch `main` / root。站点地址：https://vocabfan.online/

## 广告（Google AdSense）

- 发布商 ID：`ca-pub-4092161168689297`，`ads.txt` 已配置。
- 当前使用 **AdSense 自动广告**：在首页与文章页的 `<head>` 引入 `adsbygoogle.js` loader，广告出现的位置由 Google 自动决定；`all.html` / `about.html` / `terms.html` / `feedback.html` / `privacy.html` 未包含广告代码，不展示广告。
- 页面里没有预留的手动广告容器（原先的空 `.ad-slot` 占位已移除）。若要投放手动广告单元：先在 AdSense 后台创建展示广告单元拿到数字 `data-ad-slot`，再在目标页面插入 `<ins class="adsbygoogle">` 代码块并调用 `adsbygoogle.push({})`。
- 广告相关的同意说明（含 EEA/英国现状）见 `privacy.html` 第三、四、九节；本站当前未接入 CMP，隐私政策文案与实际实现保持一致。

## 已知限制

- 纯前端单页运行：游戏进度只在当前页面内存里，刷新即重置；最佳成绩存 localStorage。
- `www.vocabfan.online` 解析到另一套应用（AI 背单词，Vercel），主站只在 apex 域 `vocabfan.online` 提供；把 www 301 回 apex 需要 DNS 层操作，本仓库无法处理。
- GitHub Pages 默认响应头 `max-age=600`，无法自定义缓存策略。
- AdSense loader 由 Google 提供，会自带第三方 Cookie（如 test_cookie）与到 `doubleclick.net` 的请求，属 AdSense 服务自身行为。
- `assets/hero-bg.jpg` 是 CSS 背景，无法懒加载（已压缩至 ~61KB）。

## 许可证

MIT，见 [LICENSE](LICENSE)。
