# iku 我的题库 · 浙大考研模拟卷与题库合集

一个**纯静态**学习网站（HTML + CSS + JavaScript + 图片），无需服务器、数据库或 Node.js。下载/克隆后双击即可离线使用，也可以直接发布到 GitHub Pages。

- 已发布仓库：<https://github.com/ikun123-M/iku>
- GitHub Pages 地址：<https://ikun123-m.github.io/iku/>
- 备用访问（jsDelivr CDN，实时读取仓库 `gh-pages` 分支，GitHub Pages 未就绪时也可用）：<https://cdn.jsdelivr.net/gh/ikun123-M/iku@gh-pages/index.html>

> 说明：GitHub 仓库名只支持 ASCII 字符，所以中文名 `iku我的题库` 统一记为 `iku`；仓库内标题与说明仍为“iku 我的题库”。

## 网站内容

- **首页** `index.html`：卡片式入口
- **智能题库** `bank.html`：共 623 题
  - 机械设计基础 553 题（单选 / 判断 / 填空（含多空）/ 计算 / 简答）
  - 数学一 22 题、高等数学 12 题
  - 英语三分区：专升本 12 题、四六级 12 题、雅思 12 题
- **整卷模拟**
  - `mechanical.html`：锂电电芯检测分选线 · 浙大难度机械设计基础模拟卷（150 分，内置 180 分钟倒计时）
  - `math.html`：浙江大学考研数学（一）模拟卷（150 分，内置 180 分钟倒计时）

题库功能：分区与标签筛选、搜索、单选/判断/填空（含多空）自动判分、计算证明与简答题在线作答并对照参考自评、练习模式随机组卷与计时、错题本、收藏、导入 HTML / PDF / Word(.docx) 试卷（导入题保存在本机浏览器）。

## 文件说明

```
iku我的题库/
├── index.html              # 首页入口
├── bank.html               # 题库页面
├── 题库.html               # 与 bank.html 相同（方便本地双击）
├── mechanical.html         # 机械设计基础模拟卷
├── math.html               # 数学（一）模拟卷
├── questions.js            # 题库数据（623 题，window.QUESTIONS）
├── img/mech/               # 机械题库 30 张插图
├── pdf.min.js              # PDF 导入解析库（本地）
├── pdf.worker.min.js       # PDF 解析 Worker（本地）
├── mammoth.browser.min.js  # Word(.docx) 导入解析库（本地）
├── .nojekyll               # 告诉 GitHub Pages 不要用 Jekyll 处理
├── .github/workflows/pages.yml  # GitHub Actions 自动部署到 Pages
└── README.md               # 本说明
```

## 本地使用

- 直接双击 `index.html` 或 `题库.html`，用 Edge / Chrome 打开即可，断网也能用。
- 若希望用本地服务器方式打开（可选）：在本文件夹执行 `py -m http.server 8000`，再访问 `http://localhost:8000/`。

## 发布到 GitHub Pages

### 方式一：网页上传（不需要命令行）

1. 登录 GitHub，点右上角 `+` → **New repository**，仓库名填 `iku我的题库`，可见性选 **Public**（免费账号使用 Pages 需要公开仓库）。
2. 创建后点 **uploading an existing file**，把本文件夹**里面的全部内容**（不是外层文件夹）拖进去，注意保留 `img` 文件夹；提交。
3. 进入仓库 **Settings → Pages**，`Build and deployment` 的 `Source` 选 **Deploy from a branch**，分支选 **main / (root)**，保存。
4. 等待 1–2 分钟，页面顶部会出现访问地址：
   `https://<你的用户名>.github.io/iku我的题库/`

### 方式二：命令行推送

```bash
cd iku我的题库
git init -b main
git add .
git commit -m "init: iku 我的题库"
git remote add origin https://github.com/<你的用户名>/iku我的题库.git
git push -u origin main
```

推送后在仓库 **Settings → Pages** 选择 `main` 分支根目录即可。

## 后续更新

- 当前 GitHub Pages 的发布源为 `gh-pages` 分支（纯静态文件）：修改文件后更新到 `gh-pages` 分支即可重新发布。
- 仓库另有 `main` 分支保存完整项目（含 `.github/workflows/pages.yml` 与说明文件）；若 GitHub Actions 恢复正常，也可推送到 `main` 由工作流自动发布。
- 改题库：编辑 `questions.js`（每道题一个对象，注意英文引号与逗号），保存后刷新即可。
- 网页更新：在 GitHub 仓库页面切换到对应分支 → 进入文件 → 右上角铅笔图标编辑 → 提交。
- 命令行更新：克隆仓库后修改提交：
  ```bash
  git clone https://github.com/ikun123-M/iku.git
  cd iku
  # 修改文件后（Pages 用的是 gh-pages 分支）
  git checkout gh-pages
  git add .
  git commit -m "update"
  git push origin gh-pages
  ```
- 新增图片：放到 `img/mech/`，题目里用相对路径 `img/mech/xxx.png` 引用。

## 数据存储说明

- 网站自带的 623 题在 `questions.js` 文件中，跟着仓库走。
- 答题记录、错题本、收藏、导入的试卷、问答题草稿保存在**浏览器 localStorage**，只存在当前设备当前浏览器；清浏览器数据会丢失，错题本可在页面内导出 JSON 备份。
- 这是纯前端网站，没有后端，因此不涉及服务器和费用。

## 常见问题

- **PDF / Word 导入没反应？** 确认 `pdf.min.js`、`pdf.worker.min.js`、`mammoth.browser.min.js` 与 `bank.html` 在同一目录。扫描版 PDF（无文字层）无法识别，需文字版或 Word。
- **页面样式正常但没题目？** 确认 `questions.js` 同目录，并打开浏览器控制台（F12）查看是否文件缺失。
- **手机访问乱码/错位？** 页面已做移动端适配；仍异常可截图反馈。
- **能否设自定义域名/私有仓库？** 可以后续在 Pages 设置里绑定自定义域名；私有仓库启用 Pages 通常需要付费套餐，或改用 Cloudflare Pages / Netlify 免费托管。
