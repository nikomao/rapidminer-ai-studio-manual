# RapidMiner AI Studio · 中文操作符手册

一份单文件（self-contained）的 RapidMiner AI Studio 中文操作符速查手册，内联全部样式与脚本，可直接用浏览器打开，无需服务器或联网依赖。

## 在线阅读

GitHub Pages：**https://nikomao.github.io/rapidminer-ai-studio-manual/**

## 内容

- 中英文名称检索操作符，支持别名（SVM、PCA、NER）
- 每个操作符的用途、官方分类、输入/输出端口与参数
- 可跟练的业务案例（含公开数据集链接与网页内复算）

## 阅读与检索增强

| 能力 | 说明 |
| --- | --- |
| 命中高亮 | 搜索词在标题、中文名、描述中高亮显示 |
| 键盘操作 | `/` 或 `Ctrl/⌘ + K` 聚焦搜索；`↑ ↓ ← →` 在结果间移动；`Enter` 打开；`Esc` 关闭或清空；`?` 查看全部快捷键 |
| 最近搜索 | 本地记录最近 6 条查询，一键复用，可清除 |
| 动态面包屑 | 顶栏常驻，随章节、分类与操作符变化，可逐级点击回跳 |
| 分享链接 | 地址栏自动记录 `?q=` 搜索词、`?g=` 分类与 `#op-` 操作符，复制链接即可复现同一视图 |
| 阅读辅助 | 顶部进度条、回到顶部按钮、侧栏章节自动高亮 |

## 本地使用

下载 `index.html` 后双击即可。排版针对桌面与移动端做了响应式适配。

## 来源说明

操作符信息参考 RapidMiner 官方文档 <https://docs.rapidminer.com/latest/studio/operators/index.html>。
本仓库为个人中文整理，与 RapidMiner 官方无隶属关系；相关商标归其各自所有者。

## 视觉主题

采用西门子（Siemens）品牌设计语言：

| 角色 | 色值 |
| --- | --- |
| 品牌主色 Siemens Petrol | `#009999` |
| 深色 / 页头 Siemens Blue Dark | `#000028` |
| 高亮 Siemens Green Light | `#00FFB9` |
| 浅色品牌底 Siemens Green Lighter | `#C4FFEE` |
| 正文 / 次级文字 | `#000028` / `#4C4C68` |
| 分隔线 / 画布 | `#D9D9DF` / `#F5F6F8` |

字体栈优先 `SiemensSans`，缺失时回落到系统无衬线；组件圆角统一为 4px。

## 技术说明

页面为单文件实现，增强层以独立的 `<style>` 与 `<script>` 追加在原文之后，不修改原始渲染与筛选逻辑；主题层（`siemens-skin`）再叠加在其后，只做配色、字体与圆角覆盖。