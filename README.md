# ASTER — 规格书官网（第二站）

Aster（星芒）的**规格书式**官网，与主站 `Maxx-EX/xmwx` 完全不同的一套设计语言：
工程图 / 仪表 / 终端风，冷色青绿，纯 CSS 动效。

- 线上地址：https://xmwx.xyz.ci
- 主站（深空版）：https://xmwx.cc.cd
- 项目仓库：https://github.com/Maxx-EX/aster-os

## 设计

| 维度 | 本站 | 主站 |
| --- | --- | --- |
| 语言 | 规格书 / 数据 | 叙事 / 海报 |
| 底色 | 墨黑 + 荧光青 | 深空蓝 + 暖金 |
| 背景 | 网格 + 雷达扫描 + 陡角度流星 | 星点 + 极光 + 流星 |
| 排版 | 等宽标签 + 编号 + 细线表格 | 巨大标题 + 截图墙 |

## 性能

- 背景全部为 CSS 合成层动画（`transform` / `opacity`），**没有任何 rAF 主循环**。
- 页面只跑三段逻辑：语言切换、滚动淡入（IntersectionObserver）、数字滚动一次。
- 截图用 WebP，懒加载 + 固定宽高比，无布局抖动。
- `prefers-reduced-motion` 下关闭全部动画。

## 音乐

`assets/audio/bgm.mp3`（96 kbps，336 KB / 28 秒，自托管，不依赖外链），曲目 **Alone — Falling Down (GIIC Remix)** 的高能段落（原曲 213s–241s，1.2 秒淡入 / 1.6 秒淡出，整体 -4 dB 压电平，适合长时间当背景）。浏览器禁止自动播放时不硬播，右下角浮出「播放背景音乐」按钮；开播后右下角显示曲目胶囊，点一下即可暂停/继续，音量固定在 0.5。
## 部署

GitHub Pages，`CNAME` 写入 `xmwx.xyz.ci`。

```
python3 -m http.server 8012   # 本地预览
```

---

由 **无定工作室** 支持 · programmingscience@foxmail.com

## 上线状态（2026-12-05）

- 当前站点内容同步到 Aster OS **v1.0.3**：49 项回归测试、310 个软件包索引、桌面任务管理器、多语言 SDK、树莓派双分区 SD 镜像与六张发行下载卡。
- 新增 `assets/shots/taskmgr.webp`，首屏截图轨道以桌面任务管理器作为第一张实拍图。
- 下载链接统一指向 `Maxx-EX/aster-os` 的 `v1.0.5` Release，包含 Termux、PC、树莓派、ISO、完整 SDK、独立星语包与源码。
- 同步 v1.0.3 tag 之后的 main 桌面修复（后随 v1.0.4 发布）：新增 `wifi-desktop.webp`、`wifi-password.webp`、`pkg-size.webp`、`aedit-click.webp`，截图轨道加入 WiFi 演示、包大小列和 aedit 跨行输入；时间线加入 MAIN 条目。文案明确 QEMU `wifi demo` 仅为界面演示，不代表真机 WiFi 已通。
- 源码版本常量与打包默认值升到 **v1.0.4**：`make test` 49 PASS，`make dist VER=1.0.4` 产出 9 个资产并通过 sha256 校验；main、v1.0.3/v1.0.4 tag 已推送，v1.0.4 Release 已发布，本站下载卡已切换到 v1.0.4。
- 第二官网同步到 **v1.0.5**：时间线新增 1.0.5 条目，下载区新增独立星语包卡片，Termux/SDK 文案更新为完整 SDK 与星语适配；v1.0.5 Release 共 10 个上传文件，`make test` 49 PASS / 0 FAIL，资产哈希与压缩包完整性通过。

## 历史上线状态（2026-11-28）

- 域名：`xmwx.xyz.ci`，HTTPS 证书已批准（至 2027-02-26）。
- 已加：截图灯箱（点击放大 / ESC 关闭）、顶部滚动进度条、`assets/og.jpg` 分享卡、`robots.txt`、`sitemap.xml`、`404.html`。
- 实测：TTFB 1.2 s，首屏 HTML 42 KB（gzip 后约 14 KB），无图片与字体请求。
