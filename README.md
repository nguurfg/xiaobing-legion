# 小兵军团从零驻防

Cocos Creator 3.8.7 的 H5 塔防游戏，完整离线镜像，可直接部署到 GitHub Pages 玩。

## 部署

推到仓库根目录，Settings → Pages → Branch 选 `main`，目录 `/ (root)`，保存。

访问 `https://<用户名>.github.io/<仓库名>/`

## 重要

`.nojekyll` 必须保留，否则下划线开头的引擎文件会被 Jekyll 过滤导致白屏。

不需要任何后端、不需要联网、不需要数据库。存档走浏览器 localStorage。

详细说明见 [注意事项.md](./注意事项.md)。
