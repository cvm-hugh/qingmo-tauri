# 轻墨 Markdown 编辑器

轻墨是一款基于 Tauri 2 的本地 Markdown 编辑器。当前版本为 **2.3.20**。

## macOS 下载

[下载轻墨 2.3.20（Apple 芯片 Mac）](https://github.com/cvm-hugh/qingmo-tauri/raw/refs/heads/main/Qingmo-2.3.20-macOS-arm64.zip)。解压后，将「轻墨」拖入「应用程序」。下载包采用本地签名，校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。

点击顶部的「折叠代码」即可在全宽预览中继续编辑。点击「展开代码」恢复原来的分栏宽度。轻墨会记住上次的开关状态。

## 当前源码

源码位于仓库根目录：`src/`、`src-tauri/`、`package.json` 和 `package-lock.json`。版本号以 `package.json`、`src-tauri/Cargo.toml` 与 `src-tauri/tauri.conf.json` 为准。

主要能力包括 Markdown 源码编辑与预览、富文本粘贴、任务列表、表格、图片插入、PDF/Word 导出和主题支持。逐版说明和交接文档以仓库根目录中的 `轻墨2.3.*` 文档为准。

## 获取源码与构建

需要 Node.js、Rust 和 Tauri 2 的构建环境。

```sh
npm install
npm run dev
```

构建桌面应用：

```sh
npm run build
```

## 字体资源

`src/fonts/` 字体文件暂未上传。源码中的自定义字体声明仍保留；缺少相应字体时，界面会回退到系统字体。若需复现包含自定义字体的完整显示效果，请按各字体的授权条件自行取得字体文件后放入 `src/fonts/`。

## 当前验收状态

2.3.20 已验证代码窗口折叠和展开、分栏宽度恢复、预览编辑回写，以及开关状态记忆。富文本表格的“粘贴、保存、关闭并重新打开”回归验证仍待完成；详见 `轻墨2.3.19交接与迭代总览-2026-09-02.md`。
