# 小柒工具站 Xiaoqi Tools

纯前端实用工具集：所有文件在浏览器本地处理，不上传服务器。PWA，可安装到主屏幕离线使用。

A collection of pure-frontend utilities. Everything runs locally in your browser — no uploads. Installable PWA with offline support.

**演示 Demo:** https://guohs0824.cc.cd/tools/

## 功能 Features

| 工具 Tool | 说明 Description |
|---|---|
| PDF 合并 / 拆分 | Merge / split PDF files |
| PDF 转 Word | PDF to Word (.docx), 双栏排版与希腊字母支持 |
| Word 转 PDF | Word (.docx) to PDF |
| PDF 转图片 / 图片转 PDF | PDF ↔ images |
| 图片压缩 / 格式转换 / 编辑 | Image compress, convert, edit |
| 二维码生成 | QR code generator (UTF-8 中文支持) |
| JSON 格式化 | JSON formatter / validator |
| 文本工具箱 | Text toolbox |
| 字数统计 | Word counter |
| 时间戳转换 | Timestamp converter |
| 颜色转换 | Color converter (HEX/RGB/HSL) |
| 密码生成器 | Password generator |

## 本地运行 Run locally

```bash
git clone https://github.com/guohs1/xiaoqi-tools.git
cd xiaoqi-tools
python3 -m http.server 8000
# 打开 http://localhost:8000
```

也可以直接用浏览器打开 `index.html`（PWA 离线功能需通过 http 服务）。

Or simply open `index.html` in a browser (PWA offline features require serving over http).

## 技术 Tech

- 原生 HTML/CSS/JavaScript，无构建步骤 / Vanilla, no build step
- 第三方库经 CDN 加载：pdf-lib、pdf.js、mammoth、html2pdf、JSZip、qrcodejs
- Service Worker 离线缓存 / offline caching

## 隐私 Privacy

所有处理都在本地完成，文件不离开你的设备。All processing is local; files never leave your device.

## 许可证 License

[MIT](LICENSE) © 2026 guohs1 (小柒)

欢迎贡献，见 [CONTRIBUTING.md](CONTRIBUTING.md)。Contributions welcome.
