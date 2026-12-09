# mjy 个人主页

部署在 GitHub Pages，绑定域名 mjy.wwxx.uk。

## 文件说明

- `index.html` — 首页，样式全部内联，不依赖任何外部资源，国内加载也快
- `CNAME` — 告诉 GitHub Pages 这个站点的自定义域名是 mjy.wwxx.uk，内容必须是单独一行域名，不能有空格
- `README.md` — 本说明

## 改内容

直接编辑 `index.html`。可以改的地方：

- 页面标题 `<title>` 和 `<h1>` 里的名字
- `.avatar` 里的两个字母
- `<p class="tagline">` 副标题
- 三张卡片（GitHub / 关于 / 联系）的标题和描述
- 想加链接，就复制一个 `<a class="card" href="地址">...</a>` 块

配色在 `<style>` 顶部的 `:root` 里改，深色模式的变量在 `@media (prefers-color-scheme: dark)` 里。

## 更新方式

改完文件推送到仓库的 main 分支，GitHub Pages 会在 1 分钟左右重新构建，然后刷新浏览器即可。

## 注意

- 仓库必须是**公开**的，GitHub 免费账号的 Pages 只在公开仓库上可用
- 仓库名必须正好是 `majinyang8886.github.io`
- 不要在页面里写家里的内网地址、Tailscale IP 或任何账号密码，这站是公开的
