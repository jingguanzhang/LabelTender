# NovaLabel

一个在浏览器中运行的条码标签设计与打印工具。无需安装、无需后端，打开网页即可设计标签、导入 Excel 数据批量生成，并打印或导出 PDF。

> 本仓库为网页版（旧版）。# NovaLabel

一个在浏览器中运行的条码标签设计与打印工具。无需安装、无需后端，打开网页即可设计标签、导入 Excel 数据批量生成，并打印或导出 PDF。

> 本仓库为网页版（旧版）。

## 功能

### 标签设计
- 元素：文本、段落文本、表格、条码、二维码（QR / DataMatrix / PDF417 等）、图像、图标、矩形、圆形、线条
- 图标素材库，支持按名称、拼音或分类搜索
- 对齐：左 / 水平居中 / 右 / 顶 / 垂直居中 / 底，水平等距、垂直等距
- 编辑：组合 / 取消组合、上移 / 下移一层、水平 / 垂直翻转、旋转 45°
- 表格：插入 / 删除行列，单元格可绑定数据
- 标签背景图片；可读取系统本地字体
- 撤销 / 重做、复制 / 粘贴、画布缩放与适应窗口

### 数据与变量
- 数据源：导入 Excel（.xlsx）/ CSV，可选工作表、首行作为标题，每行生成一张标签
- 全局变量：一次定义，多处引用
- 数据绑定片段：固定文本、数据源字段、自定义变量、序列号、当前日期、当前时间，可自由组合

### 打印与导出
- 打印预览：单标签模式与打印排版模式（整张纸排布多张标签）
- 打印方向（默认 / 翻转 180°）、多列打印、打印偏移、打印范围
- 导出 PDF

### 文件
- 标签文件为 .lblt，可新建、打开、保存、另存为
- 欢迎页显示最近打开的文件
- 新建时可设置标签尺寸、纸张尺寸与方向（卷式标签纸 / 标准标签纸）

## 使用方法

1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/jingguanzhang/novaLabel.git
   ```
2. 用 Chrome 或 Edge 打开 `index.html`，或部署到任意静态网站服务器（如 GitHub Pages）后访问。
3. 在欢迎页点击“新建空白标签”开始设计。

> 提示：保存文件和读取本地字体需要浏览器授权，弹窗时请点击“允许”。建议使用最新版 Chrome / Edge。

## 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 撤销 | Ctrl + Z |
| 重做 | Ctrl + Y |
| 复制 | Ctrl + C |
| 粘贴 | Ctrl + V |
| 删除 | Delete |

更多快捷键请在软件内打开“帮助与快捷键”查看。

## 目录结构

```text
novaLabel/
├── index.html   # 主程序（单页应用）
├── static/      # 脚本、样式、字体与图标索引
└── icons/       # 图标素材库
```

## 依赖

全部已随仓库提供（位于 `static/`），可离线使用：
[Fabric.js](https://github.com/fabricjs/fabric.js)（画布）、[bwip-js](https://github.com/metafloor/bwip-js)（条码 / 二维码）、[SheetJS](https://github.com/SheetJS/sheetjs)（Excel）、[jsPDF](https://github.com/parallax/jsPDF)（PDF）、[Day.js](https://github.com/iamkun/dayjs)（日期）、[Tailwind CSS](https://tailwindcss.com)、[Remix Icon](https://remixicon.com)。

## 功能

### 标签设计
- 元素：文本、段落文本、表格、条码、二维码（QR / DataMatrix / PDF417 等）、图像、图标、矩形、圆形、线条
- 图标素材库，支持按名称、拼音或分类搜索
- 对齐：左 / 水平居中 / 右 / 顶 / 垂直居中 / 底，水平等距、垂直等距
- 编辑：组合 / 取消组合、上移 / 下移一层、水平 / 垂直翻转、旋转 45°
- 表格：插入 / 删除行列，单元格可绑定数据
- 标签背景图片；可读取系统本地字体
- 撤销 / 重做、复制 / 粘贴、画布缩放与适应窗口

### 数据与变量
- 数据源：导入 Excel（.xlsx）/ CSV，可选工作表、首行作为标题，每行生成一张标签
- 全局变量：一次定义，多处引用
- 数据绑定片段：固定文本、数据源字段、自定义变量、序列号、当前日期、当前时间，可自由组合

### 打印与导出
- 打印预览：单标签模式与打印排版模式（整张纸排布多张标签）
- 打印方向（默认 / 翻转 180°）、多列打印、打印偏移、打印范围
- 导出 PDF

### 文件
- 标签文件为 .lblt，可新建、打开、保存、另存为
- 欢迎页显示最近打开的文件
- 新建时可设置标签尺寸、纸张尺寸与方向（卷式标签纸 / 标准标签纸）

## 使用方法

1. 下载或克隆本仓库：
   ```bash
   git clone https://github.com/jingguanzhang/novaLabel.git
   ```
2. 用 Chrome 或 Edge 打开 `index.html`，或部署到任意静态网站服务器（如 GitHub Pages）后访问。
3. 在欢迎页点击“新建空白标签”开始设计。

> 提示：保存文件和读取本地字体需要浏览器授权，弹窗时请点击“允许”。建议使用最新版 Chrome / Edge。

## 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 撤销 | Ctrl + Z |
| 重做 | Ctrl + Y |
| 复制 | Ctrl + C |
| 粘贴 | Ctrl + V |
| 删除 | Delete |

更多快捷键请在软件内打开“帮助与快捷键”查看。

## 目录结构

```text
novaLabel/
├── index.html   # 主程序（单页应用）
├── static/      # 脚本、样式、字体与图标索引
└── icons/       # 图标素材库
```

## 依赖

全部已随仓库提供（位于 `static/`），可离线使用：
[Fabric.js](https://github.com/fabricjs/fabric.js)（画布）、[bwip-js](https://github.com/metafloor/bwip-js)（条码 / 二维码）、[SheetJS](https://github.com/SheetJS/sheetjs)（Excel）、[jsPDF](https://github.com/parallax/jsPDF)（PDF）、[Day.js](https://github.com/iamkun/dayjs)（日期）、[Tailwind CSS](https://tailwindcss.com)、[Remix Icon](https://remixicon.com)。
