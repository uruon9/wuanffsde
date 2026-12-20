# 《无岸》GitHub 上架指南

> 结论先说：**不用装 Node，不用 VS Code，不用敲命令，不用 GitHub Actions。**
> GitHub 的服务器负责提供网页，你本地只是上传一个文件。

---

## 一、最短路径（网页上点几下，约 3 分钟）

准备好 `无岸_GitHub上架包.zip`，里面只有两个文件：`index.html`、`README.md`。

1. 登录 GitHub → 右上角 **+** → **New repository**
   - Repository name：填 `wuan`（或你喜欢的名字，访问地址会跟着变）
   - 选 **Public**（Pages 免费版需要公开仓库；Private 也能用但要付费方案）
   - 勾 **Add a README file** 可选，不勾也行
   - 点 **Create repository**
2. 进入仓库 → **Add file** → **Upload files**
   - 把 `index.html` 和 `README.md` 拖进去（先解压上架包）
   - 底部填一句提交说明，点 **Commit changes**
3. 仓库 **Settings** → 左侧 **Pages**
   - **Build and deployment** → **Source** 选 **Deploy from a branch**
   - **Branch** 选 `main`、目录选 `/(root)` → **Save**
4. 等 1 分钟左右，刷新 Pages 页面，顶部出现
   `Your site is live at https://用户名.github.io/仓库名/`
   点开就是标题界面，点「插入 U 盘」开玩。

> 手机浏览器上 GitHub 网页版不好上传文件，**建议用电脑浏览器做这几步**；做完之后手机也能直接打开网址玩。

## 二、为什么这样就能跑

- `index.html` 是**单文件**：React、样式、内联 SVG 照片、纯 JS 哈希、Web Audio 合成 BGM 全在里面，零外部请求
- 用相对地址、无绝对路径依赖 → 放在 `/仓库名/` 子路径下不会 404
- localStorage 存档按域名隔离，线上存档和你本地双击版互不影响
- GitHub Pages 只是把文件原样发给浏览器，**不需要构建、不需要 npm、不需要 Node**

## 三、想连源码一起传（可选，仍然不用 Node）

把 `无岸_第一章可玩版.zip` 里的 `无岸_第一章可玩版/` 整个文件夹也传进仓库（含 `src/`、`package.json`、`vite.config.js`、`.github/workflows/deploy.yml`），仓库里就同时有成品和源码。

两种部署方式**二选一**，别同时用：

| 方式 | 适用 | 操作 |
| --- | --- | --- |
| Deploy from a branch（推荐，上面那种） | 只传 `index.html` | Pages → main / root |
| GitHub Actions | 想每次 push 自动重新构建 | Pages → Source 选 **GitHub Actions**，用仓库里的 `deploy.yml`；云端的 `setup-node` 会装 Node，你本机还是不用装 |

只有**在本机改代码、跑 `npm run dev` 边改边看**才需要 Node.js 22+，VS Code 全程可选。

## 四、命令行版（可选，装了 git 才用）

```
git clone https://github.com/用户名/仓库名.git
cd 仓库名
cp /path/to/index.html .
git add index.html README.md
git commit -m "上线《无岸》"
git push
```
然后照第 3 步开 Pages。

## 五、上架前复核（已做）

| 项 | 结果 |
| --- | --- |
| 外部资源引用 | **0**（无 CDN、无字体、无图片外链） |
| 答案明文 | **0**，44 关只存 SHA-256 哈希 |
| 等价答句表 | 10 关有 `aliases`（`别回头`、`嗯`、`三只` 之类宽松口径），源码里能看到 |
| `file://` 双击 | 已实测 |
| `http(s)` 静态托管 / 子路径 | 已实测（见回归记录） |
| 剧透面 | 访客 `view-source` 能看到哈希与等价词表；哈希不可逆、等价词表不含推理过程。想彻底防剧透只能私有仓库，但代价是 Pages 不可用 |

一个如实提醒：**公开仓库 = 源码可见**，这是单文件静态站的固有代价，不是打包出错。谜题正文、选项、分支文案本来就要显示给玩家；哈希只是防「一眼看到答案」，防不住刻意翻源码的人。

## 六、上线后自查清单

- 打开网址 → 看到「无岸」标题界面，不是白屏
- 点「插入 U 盘」→ 右下角 U 盘通知 → 4.8 秒后第一封邮件弹出
- 随便双击几个桌面图标、开论坛、开政务站，窗口都正常
- 刷新页面 → 出现「继续上次」，点进去进度还在
- 手机浏览器打开同一网址，标题界面能自适应

## 七、常见故障

| 症状 | 原因 / 处理 |
| --- | --- |
| 404 | Pages 还没生效（等 1 分钟），或 Branch 选错分支 / 目录没选 `/(root)` |
| 白屏 | 上传的不是最外层 `index.html`，是 Vite 源码里的 `index.html`（那个需要构建，不能直接开） |
| 改了文件没变化 | 浏览器缓存，强制刷新；GitHub Pages 有约 1 分钟 CDN 延迟 |
| 存档没了 | 换了域名 / 换了浏览器 / 无痕模式，localStorage 本来就不跨这些 |


## 八、实测记录

本地起静态服务模拟 `https://用户名.github.io/仓库名/` 子路径，用无头浏览器完整走了一遍：标题界面「无岸」→ 插入 U 盘 → 4.8s 首封邮件「起点」/ 72:00:00 → 做一关 → 开论坛（6 版块）→ 刷新出现「继续上次 · 第 1 天 · 上午 · 70:24:00」→ 点进去停在「和现场对」。站外请求 0，控制台报错 0。
