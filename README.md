<div align="center">

<img src="docs/brand-logo.png" width="96" alt="OriginSIM Logo">

# OriginSIM

**在 OriginOS 上显示四网 SIM 的流量余量与话费余额，而不只是「已用多少」。**

[![release](https://img.shields.io/github/v/release/Epiphany311/OriginSIM?color=7C5CFF&label=release)](https://github.com/Epiphany311/OriginSIM/releases/latest)
[![platform](https://img.shields.io/badge/Android-10%2B-3DDC84?logo=android&logoColor=white)](#)
[![framework](https://img.shields.io/badge/LSPosed-required-8A2BE2)](#安装)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/Epiphany311/HyperSIM/blob/main/LICENSE)

</div>

OriginOS 的控制中心里，移动数据卡片只显示已用量。OriginSIM 读取运营商 App 的余量查询结果，把**通用流量剩余**与**话费余额**补进卡片和手机管家，并跟随系统统计的用量自动扣减。

| 项 | 说明 |
|---|---|
| 适配系统 | OriginOS（vivo、iQOO） |
| 运营商 | 中国移动 / 中国联通 / 中国电信 / 中国广电 |
| 系统版本 | Android 10 及以上 |
| 运行框架 | LSPosed / Vector（需 root 环境） |
| 包名 | `io.github.epiphany311.originsim` |

## 安装

1. 到 [Releases](https://github.com/Epiphany311/OriginSIM/releases/latest) 下载 `OriginSIM-v*.apk` 直接安装，覆盖安装即可，无需整机重启
2. 在 LSPosed / Vector 启用模块，作用域勾选 **手机管家**；若列表中出现运营商 App，一并勾选
3. 强制停止手机管家，让作用域生效
4. 开启无障碍服务，打开运营商 App 进到余量查询页触发一次读取

> ⚠️ **v1.4.7 起包名变更为 `io.github.epiphany311.originsim`**：这是全新应用，升级前请先卸载旧版，装好后重新勾选作用域、开启无障碍服务。

## 同系列

四套模块共用同一套源码，按品牌参数化构建，功能与界面一致：

- [HyperSIM](https://github.com/Epiphany311/HyperSIM) — 澎湃OS / HyperOS（小米、Redmi）
- [OriginSIM](https://github.com/Epiphany311/OriginSIM) — OriginOS（vivo、iQOO）
- [ColorSIM](https://github.com/Epiphany311/ColorSIM) — ColorOS / realme UI（OPPO、一加、真我）
- [HarmonySIM](https://github.com/Epiphany311/HarmonySIM) — HarmonyOS（华为、荣耀）

## 反馈与许可

- 问题反馈、完整更新日志与源码：见 [HyperSIM 仓库](https://github.com/Epiphany311/HyperSIM)
- 基于 [Lw5959/hyper-china-mobile-usage](https://github.com/Lw5959/hyper-china-mobile-usage) 二次开发，上游版权归原作者；本项目新增与修改部分采用 MIT 许可

自动刷新受系统省电与后台策略影响，不保证完全稳定；本项目仅供技术学习交流，使用风险由使用者自行承担。
