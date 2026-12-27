# WorkBench 第三方组件与许可声明

适用版本：WorkBench 桌面版 v1.0.0  
更新日期：2026-12-27

WorkBench 使用了以下第三方开源组件与外部服务。各组件的版权归其作者所有，并按下列许可证提供；许可证全文可在各组件官方仓库及工程源码目录中的 LICENSE 文件查看。

## 界面与文件处理

| 组件 | 版本 | 许可证 | 用途 |
| --- | --- | --- | --- |
| pdf.js / pdfjs-dist | 3.11.174 | Apache-2.0 | PDF 渲染与文本解析 |
| pdf-lib | 1.17.1 | MIT | PDF 写入与页面整理 |
| JSZip | 3.10.1 | MIT | ZIP 读取与打包 |

## 桌面框架与系统库

| 组件 | 许可证 | 用途 |
| --- | --- | --- |
| Tauri 2 及 tauri-plugin-autostart / notification / dialog / single-instance | Apache-2.0 / MIT | Windows 桌面壳、窗口与系统集成 |
| serde、chrono、zip、image、symphonia、tungstenite、windows-sys、windows、qrcode 等 Rust 组件 | 分别遵循 MIT / Apache-2.0 / BSD 等开源许可证 | 序列化、时间、压缩、图像、音频、网络、系统 API 与本地数据校验 |
| Microsoft Edge WebView2 Runtime 与 Windows 系统组件 | Microsoft 软件许可条款 | 界面渲染与系统能力 |

## 会议同传

| 组件 | 许可证 | 说明 |
| --- | --- | --- |
| sherpa-onnx 2.0.4 运行时 | Apache-2.0 | 离线语音识别 |
| sherpa-onnx-streaming-zipformer-en-20M int8 英文识别模型 | Apache-2.0 | k2-fsa / icefall 预训练模型，随包分发 |

## 在线服务（不属于随包软件）

- MyMemory Translation API（`https://api.mymemory.translated.net`）：由 Translated S.r.l. 提供的第三方在线翻译服务，适用其自身条款与隐私政策。

## 字体与图标

界面使用 Windows 系统自带字体，未随包分发第三方字体；界面图标为软件自绘或系统图形。

## 许可文件位置

完整许可证文本随安装包放在安装目录的 `resources/legal/` 下；工程源码目录中保留对应的第三方许可证文件。