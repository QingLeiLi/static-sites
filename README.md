# Static Sites

通过 GitHub Pages 托管各项目的静态网页，包括隐私政策、帮助文档和小型站点。每个项目使用独立的一级目录，页面放在对应目录的 `index.html` 中。

## 页面

- [FeiKeep 隐私政策](https://qingleili.github.io/static-sites/feikeep/privacy/) · [源文件](feikeep/privacy/index.html)

## 发布

在仓库的 **Settings → Pages** 中，将 **Source** 设为 **Deploy from a branch**，选择 `main` 分支和 `/(root)`，然后点击 **Save**。

首次部署完成后，推送到 `main` 的更新会自动发布。页面的访问路径对应仓库中的目录，例如 `feikeep/privacy/index.html` 发布到 `/static-sites/feikeep/privacy/`。
