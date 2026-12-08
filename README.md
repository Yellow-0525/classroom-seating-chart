# 班主任座位表工具

一个面向班主任的**单文件离线座位表网页**。导入 Excel 花名册后，可以随机排座、拖动换座、固定座位、按列/按组轮换、切换多个班级，并打印 A4 横向座位表或保存 PDF。

> 本仓库只包含通用版本，不包含任何真实学生姓名。README 和商品图中的名单均为虚构演示数据。

- 在线使用：<https://yellow-0525.github.io/classroom-seating-chart/>
- GitHub 仓库：<https://github.com/Yellow-0525/classroom-seating-chart>

![座位表预览](preview.png)

## 功能

- Excel 花名册导入：`.xlsx` / `.xls` / `.csv`，自动识别姓名、性别、学号等列
- 一键随机排座，支持 1–16 组、每组 1–4 列、1–12 排
- 拖动或点选交换座位，支持撤销
- **固定座位**：随机排座和轮换时保持不动
- **一键轮换**：按列（组内）或按组（整组）向左/向右循环平移
- **多班级管理**：每个班的名单、座位、布局、侧席和固定座位分别保存，可切换编辑
- 讲台两侧可选 2 席，讲台宽度可调
- 讲台视角：布局翻转 180°，讲台在下方，姓名保持正向
- 标题、座位姓名字号可调
- A4 横向打印 / 另存 PDF
- 本地保存：名单只保存在浏览器 localStorage，不上传服务器
- 单文件离线网页：不需要安装、不需要联网

## 本地使用

1. 下载或克隆本仓库。
2. 双击 `index.html`，用 Microsoft Edge 或 Chrome 打开。
3. 点“导入名单”选择花名册，或先使用 `班级花名册模板.xlsx`。
4. 排好后点“打印”，纸张 A4、方向横向。

## GitHub Pages 部署

1. 把本目录推到 GitHub 仓库的 `main` 分支。
2. 打开仓库 **Settings → Pages**。
3. Source 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`。
4. 保存后访问：

   `https://yellow-0525.github.io/classroom-seating-chart/`

`.nojekyll` 已包含，GitHub Pages 会直接按静态文件发布。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 单文件主程序，已内嵌 Excel 解析组件 |
| `使用说明.txt` | 面向使用者的中文说明 |
| `班级花名册模板.xlsx` | 姓名 / 性别 / 学号模板，不含真实数据 |
| `preview.png` | 功能预览图，名单为虚构演示 |
| `.nojekyll` | GitHub Pages 静态发布标记 |

## 隐私说明

- 通用版 `index.html` 不包含学生姓名。
- 导入的名单只写入当前浏览器的 localStorage，不会上传到任何服务器。
- 换电脑、换浏览器或清理浏览器数据后，需要重新导入名单。
- 请勿把真实花名册、含学生姓名的个人版 PDF/图片提交到公开仓库。

## 兼容性

- Windows 10/11 + Microsoft Edge / Chrome
- 手机可查看和点选换座；完整排座和打印建议用电脑
- 不是微信小程序，是单文件离线网页
