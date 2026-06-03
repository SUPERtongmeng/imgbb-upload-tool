# imgBB 本地上传工具

基于 WebGL 深度视差的 imgBB 图片上传工具。

## 功能

- **图片上传** — 选择或拖拽图片，一键上传到 imgBB，返回直链
- **深度视差背景** — 基于 Three.js 自定义 Shader，深度图驱动鼠标视差效果
- **上传历史** — localStorage 持久化，支持复制直链、单条删除、清空记录
- **玻璃拟态 UI** — 半透明毛玻璃面板，适配桌面端与移动端

## 技术栈

- Three.js (WebGL ShaderMaterial)
- imgBB API
- 纯原生 HTML/CSS/JS，零依赖

## 使用方式

直接在浏览器打开 `hermes-imgbb-upload.html`，选择图片后点击上传即可。

## 文件说明

| 文件 | 用途 |
|---|---|
| `hermes-imgbb-upload.html` | 主页面 |
| `Webpage background.jpg` | 视差背景原图 |
| `tmpzmx9n_mj.png` | 深度图（灰度） |
