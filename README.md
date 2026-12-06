# 爪友技术支持网站

静态站点，用于 GitHub Pages 托管。可作为 App Store / 应用内「技术支持 / 隐私政策」外链。

## 本地预览

用浏览器直接打开 `index.html`，或在本目录启动静态服务：

```bash
python3 -m http.server 8080
```

访问 `http://127.0.0.1:8080`。

## 发布到 GitHub Pages（账号 hu593877243）

### 1. 新建仓库

1. 打开 GitHub 右上角 **+ → New repository**
2. Repository name 建议：`zhuayou-support`（公开 Public）
3. 不要勾选 “Add a README”（本地已有文件）
4. Create repository

### 2. 推送代码

在本目录执行（把远程地址换成你的仓库地址）：

```bash
git init
git add .
git commit -m "Add Zhuayou support site for GitHub Pages"
git branch -M main
git remote add origin https://github.com/hu593877243/zhuayou-support.git
git push -u origin main
```

### 3. 开启 Pages

1. 仓库 → **Settings → Pages**
2. Source 选 **Deploy from a branch**
3. Branch 选 `main`，文件夹选 `/ (root)`
4. Save

约 1–2 分钟后访问：

`https://hu593877243.github.io/zhuayou-support/`

### 4. 填入应用后台

| 用途 | 建议 URL |
|------|----------|
| 技术支持 | `https://hu593877243.github.io/zhuayou-support/` |
| 隐私政策 | `https://hu593877243.github.io/zhuayou-support/privacy.html` |
| 用户协议 | `https://hu593877243.github.io/zhuayou-support/terms.html` |

客服邮箱：`support@zhuayou.app`

## 页面结构

- `index.html` — 帮助中心首页
- `faq.html` — 常见问题
- `contact.html` — 意见反馈与客服
- `privacy.html` — 隐私政策
- `terms.html` — 用户协议
- `community.html` — 社区规范
