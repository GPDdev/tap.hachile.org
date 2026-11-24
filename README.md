# 循济 TongjiTap 官网

<div align="center"><img alt="GitHub Pages" src="https://img.shields.io/badge/hosting-GitHub%20Pages-234fdf"> <img alt="界面版本 1.0.0" src="https://img.shields.io/badge/screens-v1.0.0-234fdf"> <img alt="HTML 与 CSS" src="https://img.shields.io/badge/site-HTML%20%2B%20CSS-345653"> <img alt="Apache 2.0" src="https://img.shields.io/badge/license-Apache--2.0-345653"></div>

循济是一款用于编排点击、调节音乐速度和按屏幕状态切换 Wi-Fi 的 Android 应用。本仓库托管产品官网，包含四个页面的真实截图、安装入口、兼容性说明和使用指南。

[访问官网](https://tap.hachile.org/) ｜ [Android 应用源码](https://github.com/GPDdev/TongjiTap) ｜ [下载 APK](https://github.com/GPDdev/TongjiTap/releases/latest/download/tongjitap.apk)

[本地预览](#本地预览) ｜ [发布与维护](#发布与维护) ｜ [许可与素材](#许可与素材)

## 本地预览

在仓库根目录启动静态服务器。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

打开 [本地首页](http://127.0.0.1:8000/)。选择手机下方的四个标签可切换界面，点击屏幕可查看原图，使用指南可用键盘展开。页面仅使用 HTML、CSS 和本地资源。

## 发布与维护

| 文件 | 用途 |
| --- | --- |
| `index.html` | 产品介绍、下载地址、截图切换和安装指南 |
| `style.css` | 响应式排版、手机预览和键盘焦点样式 |
| `assets/` | 应用图标、发布版本的四张原始 PNG 和本地字体 |
| `CNAME`、`.nojekyll` | GitHub Pages 自定义域名及静态文件部署 |

下载按钮使用应用仓库的最新正式版入口，APK 文件由 GitHub Releases 提供。更新界面时，替换对应版本的截图，并一起更新预览版本、图片引用、替代文本和兼容性说明。素材来自 [TongjiTap v1.0.0](https://github.com/GPDdev/TongjiTap/tree/v1.0.0/docs/images)。

GitHub Pages 从 `main` 分支根目录发布。提交前在桌面和手机宽度检查四张预览、原图链接、安装包下载和折叠指南。需要撤回时，用 `git revert <commit>` 回退相应提交并推送。

官网问题可提交到[本站 Issues](https://github.com/GPDdev/tap.hachile.org/issues)。应用运行或兼容性问题请提交到[应用 Issues](https://github.com/GPDdev/TongjiTap/issues)。

## 许可与素材

官网代码采用 Apache License 2.0。应用图标和截图原样取自 GPDdev 的 TongjiTap 项目，并保留上游声明。[LICENSE](LICENSE) ｜ [应用版权声明](assets/APP-NOTICE.txt)

Barlow Semi Condensed 由 The Barlow Project Authors 制作，按 SIL Open Font License 1.1 分发。[字体来源](https://github.com/google/fonts/tree/main/ofl/barlowsemicondensed) ｜ [字体许可证](assets/barlow/OFL.txt)
