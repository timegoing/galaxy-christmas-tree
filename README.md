# 🎄 Galaxy Christmas Tree · 星河粒子圣诞树

以 [zwxll/galaxy-christmas-tree](https://github.com/zwxll/galaxy-christmas-tree) 为视觉与交互蓝本的互动 3D 星河圣诞树，并定制为「三个月纪念日」版本。

## 本次定制

- 标题下增加「三个月纪念日 · 送给我的女孩」。
- 默认祝福改为三个月纪念文案，落款「爱你的我」，烟花文字「3个月 · 我爱你」。
- 默认加载 `public/assets/photos/photo-01.jpg` 至 `photo-05.jpg` 共 5 张照片；进入「星云散开」后以原版圆形流金照片徽章展示。
- 默认背景音乐为《好不容易 · 方大同》（`public/assets/audio/hao-bu-rong-yi.mp3`），切歌时仍保留原项目的 3 首合成圣诞曲。

## 运行

```bash
npm install
npm run dev
```

浏览器打开终端显示的本地地址（通常为 `http://localhost:5173`）。

生产构建与预览：

```bash
npm run build
npm run preview
```

## 操作

- 拖拽旋转，滚轮缩放。
- 点击画布撒星光/烟花。
- 「星云散开」：粒子树散开，并展示圆形照片徽章。
- 「烟花秀」：照片粒子烟花与祝福文字。
- 右上角音乐按钮：播放/关闭《好不容易》；「切歌」可在 MP3 与内置合成曲之间轮换。
- `Space` 暂停旋转，`X` 切换树/星云，`M` 音乐，`N` 切歌，`F` 全屏。

## 素材

- 照片：`public/assets/photos/`
- 音乐：`public/assets/audio/hao-bu-rong-yi.mp3`
- 烟花音效：`public/audio/fireworks/`

## 部署与分享（让别人也能访问）

这是纯静态站，构建产物在 `dist/`，可放到任意静态托管。推荐两种免费方式：

### 方式 A：Netlify Drop（最快，无需命令行）
1. `npm run build`（本仓库已构建好，可直接用 `dist/` 目录）。
2. 打开 <https://app.netlify.com/drop>，把 `dist/` 文件夹拖进去，几秒后得到一个公网链接。

### 方式 B：GitHub Pages（永久、可版本管理）
1. 把本项目推送到你自己的 GitHub 仓库（`main` 分支）。
2. 仓库 **Settings → Pages → Source** 选择 **GitHub Actions**。
3. 之后每次 `git push` 都会自动构建并发布（已内置 `.github/workflows/deploy.yml`）。

> 站内「照片 → 分享圣诞树」已接入 Supabase 后端，可生成带二维码的分享链接，让朋友直接看到你这棵树的照片与祝福（链接形如 `?s=分享ID`）。

## 署名说明

本项目页面视觉与核心交互基于原作者 zwxll 的 [galaxy-christmas-tree](https://github.com/zwxll/galaxy-christmas-tree) 二次定制。参考原作者要求，二次创作、转载或公开展示时请保留来源署名及原作者信息（GitHub 仓库及抖音号 `Vvxxx1223`）。
