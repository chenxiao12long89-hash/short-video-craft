# 字体入口（不打包字体文件）

本目录只放官方下载入口和 LICENSE 文本，禁止纳入 TTF、OTF、TTC、WOFF。私有仓库也不例外。制作机从官方入口下载后，安装到自己的环境，并确认实际加载的字族名和字重。不要用网盘同名字体替代。

## 渲染时 fontsdir 怎么指

制作机当前字重在（不进本仓）：

`F:\AI_Video_Workflow\share\short-video-craft\official-fonts\`

下面是分类子目录：`NotoSansSC`、`SmileySans`、`GlowSans`、`WenJinMincho`、`GenYoMin`、`GenRyuMin`。libass 的 `fontsdir` 通常不会往下找，不要指到这个根目录。请任选：

- 已经平铺装好的用户字体目录：`C:\Users\LENOVO\AppData\Local\Microsoft\Windows\Fonts`
- 或按当次用字指到上面某一个子目录

不要用系统自带的 `NotoSansSC-VF.ttf` 出粗字，避免落到细字。

## 今日用法

| 用途 | 用什么 | 官方入口 | 许可证据 | 备注 |
|---|---|---|---|---|
| 口播正文 / 字幕 / 说明 | Noto Sans SC 静态 Regular / Bold / Black | [Google Fonts 目录](https://github.com/google/fonts/tree/main/ofl/notosanssc) 或 [思源黑体](https://github.com/adobe-fonts/source-han-sans) | [Noto OFL](../licenses/evidence/NotoSansSC-OFL.txt) / [思源](../licenses/evidence/SourceHanSans-LICENSE.txt) | 是否固化为全库默认，仍须用户点头 |
| 默认口播短标题 | 得意黑 或 未来荧黑，同屏只选一款 | [得意黑 v2.0.1](https://github.com/atelier-anchor/smiley-sans/releases/tag/v2.0.1) / [未来荧黑 v0.93](https://github.com/welai/glow-sans/releases/tag/v0.93) | [得意黑](../licenses/evidence/SmileySans-LICENSE.txt) / [未来荧黑](../licenses/evidence/GlowSans-OFL.txt) | 官方得意黑目前只有 Oblique，字族名 `Smiley Sans` |
| 参数大数字 | 未来荧黑 ExtraBold + Noto 说明 | 同上 | 同上 | 只放占位数字 |
| 品质背书标题 | 优先文津宋体 | [文津宋体](https://github.com/takushun-wu/WenJinMincho) | [文津](../licenses/evidence/WenJinMincho-LICENSE.md) | 字族名如 `文津宋體 第0平面` |
| 品质背书标题备用 | 源样明体 / 源流明体 | [genyo-font](https://github.com/ButTaiwan/genyo-font) / [genryu-font](https://github.com/ButTaiwan/genryu-font) | [源样](../licenses/evidence/GenYoSerif-OFL.txt) / [源流](../licenses/evidence/GenRyuSerif-OFL.txt) | 官方字族名是 TW / TC / JP，没有 SC 面，简体标题不要默认拿去顶 |

3C 默认不加圆体、花体、行楷；不用霞鹜文楷、站酷快乐体、黄油体、马善政楷书做默认。源雲明體不列入今日标题范围。厂商字体只看 [VENDOR.md](VENDOR.md)，启用普惠体仍须用户先读完官方协议并点头。未核实的网盘包、剪映/CapCut 预设、微软雅黑、未核协议原文的鸿蒙字体，不要用。
