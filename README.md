# 冲呀！饼干人：王国 · 日常挂机

[![Release](https://img.shields.io/github/v/release/DADiDiDiDA/Cookie?label=release)](https://github.com/DADiDiDiDA/Cookie/releases/latest)
[![License](https://img.shields.io/github/license/DADiDiDiDA/Cookie?label=license)](LICENSE)
[![MaaFramework](https://img.shields.io/badge/framework-MaaFramework-blueviolet)](https://github.com/MaaXYZ/MaaFramework)
![Platform](https://img.shields.io/badge/platform-Android%20(ADB)-3ddc84)

> 个人自用存档：基于 [MaaFramework](https://github.com/MaaXYZ/MaaFramework) 把《冲呀！饼干人：王国》（CookieRun: Kingdom，仓库名 Cookie）的日常任务自动化。
> 任务逻辑都写在 `assets/` 里，欢迎直接 copy 改造，无需询问，也无需另行告知。
> 目前仅在 **安卓端（ADB）** 测试过。

## 它能做什么

基于 `assets/interface.json` 共提供 **10 项任务**，**默认全部勾选**；在 MAA 启动器（MFAAvalonia）的任务列表中勾选 / 取消对应项，即可自定义要运行的任务。

| 任务 | 说明 | 默认勾选 | 相关选项 |
| --- | --- | --- | --- |
| **启动游戏** | 启动或唤醒游戏，处理各类弹窗并进入游戏主界面 | 是 | 启动游戏选项 |
| **王国竞技场** | 进入「大事记 - 王国竞技场」完成挑战并领取奖励 | 是 | — |
| **王国生产** | 进入饼干活动与王国生产总览，使用一次「填满」功能 | 是 | — |
| **熊熊果冻列车** | 完成果冻列车的全部交货，并领取收获奖励 | 是 | — |
| **熊熊果冻热气球** | 派遣果冻热气球探险，并自动选择角色 | 是 | — |
| **许愿树** | 交付许愿树所需道具，并领取进度宝箱奖励 | 是 | — |
| **悬赏令** | 寻找并扫荡指定类型的悬赏令 | 是 | 悬赏令类型 |
| **邮箱奖励** | 进入邮箱一键领取所有未领取的奖励 | 是 | — |
| **每日免费奖励** | 领取每日刷新的扭蛋免费奖励 | 是 | — |
| **王国通行证** | 领取赛季通行证的任务奖励与等级奖励 | 是 | — |

## 任务选项

| 适用任务 | 选项 | 可选值 | 默认 |
| --- | --- | --- | --- |
| 启动游戏 | 启动游戏 | 需要启动游戏 / 不需要启动游戏 | 未指定 |
| 悬赏令 | 悬赏令类型 | 技能粉末 / 砂糖结晶 / 经验星星糖 / 钱币 / 混沌的蛋糕碎块 | 未指定 |

- **启动游戏**：选择「启动游戏」任务是否由脚本启动游戏。
- **悬赏令类型**：选择「悬赏令」任务要寻找并扫荡的悬赏令种类。

> 上述两项在 `interface.json` 中未设置默认值，请在启动器内手动选择后再运行。

## 使用前准备

- **控制器**：安卓端（ADB），`display_short_side: 720`；控制器需选择「安卓端」
- 分辨率参考 `interface.json` 中的 `display_short_side` 设置（短边 720）
- 「启动游戏」可通过选项切换「需要启动游戏 / 不需要启动游戏」

## 安装与运行

### 下载发布包（推荐）

1. 前往 [Releases](https://github.com/DADiDiDiDA/Cookie/releases/latest)，按操作系统与架构下载对应压缩包：
    - Windows 通常选择 `Cookie-win-x86_64-v*.zip`（ARM 设备选 `aarch64`）
    - macOS / Linux / Android 同理，按 `<os>-<arch>` 选择
2. 解压后运行目录中的 MFAAvalonia 启动器（Windows 为 `MFAAvalonia.exe`）。
    - 启动器为非自包含发布，若提示缺少运行时，请先安装 [.NET 10 Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)
    - Android 平台压缩包不含桌面启动器，仅包含 MaaFramework 资源文件
3. 按「使用前准备」完成模拟器与游戏设置，在启动器中勾选任务后开始运行

### 从源码运行与打包

本仓库基于 [MaaPracticeBoilerplate](https://github.com/MaaXYZ/MaaPracticeBoilerplate) 模板：本地调试与构建流程见 [开发文档](docs/zh_cn/develop/how_to_develop.md)；推送 `v*` 标签后由 [install 工作流](.github/workflows/install.yml) 自动打包并发布 Release。

## 项目结构

```text
assets/
├── interface.json      # 任务、选项与控制器定义（Project Interface V2）
└── resource/
    ├── pipeline/       # 任务流水线
    ├── image/          # 图像模板
    └── model/          # OCR 等模型
agent/                  # Python 自定义动作 / 识别器
docs/zh_cn/develop/     # 开发与打包说明
```

## 说明

- 项目尚在完善中，任务与说明以 `assets/interface.json` 实际配置为准。
- 自用稳定，日常够用；遇到问题会更新修复。
- 长期不更新，即视为弃坑。
- 本项目以 [MIT License](LICENSE) 开源，仅供学习与个人使用；请遵守游戏用户协议，使用脚本产生的账号风险由使用者自行承担。
