# 循济 TongjiTap 官网

<div align="center"><img alt="GitHub Pages" src="https://img.shields.io/badge/hosting-GitHub%20Pages-234fdf"> <img alt="界面版本 1.2.0" src="https://img.shields.io/badge/screens-v1.2.0-234fdf"> <img alt="HTML 与 CSS" src="https://img.shields.io/badge/site-HTML%20%2B%20CSS-345653"> <img alt="Apache 2.0" src="https://img.shields.io/badge/license-Apache--2.0-345653"></div>

循济是一款 Android 工具。你可以在指定应用里连点、给 Wi-Fi 设定倒计时，也可以调节音乐倍速。官网提供正式版 APK、四张应用截图和常见问题解答。

[访问官网](https://tap.hachile.org/) ｜ [Android 应用源码](https://github.com/GPDdev/TongjiTap) ｜ [下载 APK](https://github.com/GPDdev/TongjiTap/releases/latest/download/tongjitap.apk)

[本地预览](#本地预览) ｜ [发布与维护](#发布与维护) ｜ [许可与素材](#许可与素材)

## 本地预览

在仓库根目录启动静态服务器。

```sh
python -m http.server 8000 --bind 127.0.0.1
```

打开 [本地首页](http://127.0.0.1:8000/)。选择「连点」「Wi-Fi」「随步」或「更多」切换界面，点击手机屏幕可查看原图。电脑上可以展开二维码，用安卓手机扫码下载。界面切换和折叠指南支持键盘操作。页面只用 HTML、CSS 和本地资源。

## 发布与维护

| 文件 | 用途 |
| --- | --- |
| `index.html` | 产品介绍、下载地址、截图切换和安装指南 |
| `style.css` | 响应式排版、手机预览和键盘焦点样式 |
| `assets/` | 应用图标、下载二维码、四张原始截图和本地字体 |
| `CNAME`、`.nojekyll` | GitHub Pages 自定义域名及静态文件部署 |

下载按钮和二维码使用应用仓库的最新正式版入口，APK 文件由 GitHub Releases 提供。发版时核对这两个入口，再同步更新版本说明、界面截图、替代文本和兼容性说明。应用素材见 [TongjiTap v1.2.0](https://github.com/GPDdev/TongjiTap/tree/v1.2.0/docs/images)。

GitHub Pages 从 `main` 分支根目录发布。提交前在桌面和手机宽度检查四张预览、原图链接、安装包下载和折叠指南。需要撤回时，用 `git revert <commit>` 回退相应提交并推送。

官网问题可提交到[本站 Issues](https://github.com/GPDdev/tap.hachile.org/issues)。应用运行或兼容性问题请提交到[应用 Issues](https://github.com/GPDdev/TongjiTap/issues)。

## 许可与素材

官网代码采用 Apache License 2.0。应用图标和截图原样取自 GPDdev 的 TongjiTap 项目，并保留上游声明。[LICENSE](LICENSE) ｜ [应用版权声明](assets/APP-NOTICE.txt)

Barlow Semi Condensed 由 The Barlow Project Authors 制作，按 SIL Open Font License 1.1 分发。[字体来源](https://github.com/google/fonts/tree/main/ofl/barlowsemicondensed) ｜ [字体许可证](assets/barlow/OFL.txt)
