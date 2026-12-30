
# Tickets App

让安卓保持开放！访问：[![Keep Android Open](https://shields.io)](https://keepandroidopen.org)

**Tickets** 是一款面向 Android 的本地电子票据管理应用，核心理念是：

> **我的设备，我的票**

Tickets 用于在自己的设备上整理和管理数字票据，并提供设备之间的票据传递与实时状态展示。

## 主要功能

### 电子票据管理
支持多种常见数字票据类型，包括：

- 车票
- 机票
- 演出票
- 门票
- 取餐码
- 取件码

票据可以在设备本地保存和管理，方便集中查看重要的数字凭证。

### 设备间传票
Tickets 支持在用户主动操作下，将票据发送到另一台设备。

用户可以自行选择数据传输方式：

- Google Nearby
- Wi-Fi Direct
- Bluetooth

NFC 和二维码主要用于建立分享会话与确认，实际票据数据使用用户选择的数据传输通道发送。

传票过程需要用户主动发起和确认，不会在后台自动向附近设备发送票据。

### 智能地铁 Beta
v7.0.0 加入持续开发中的“智能地铁”测试版功能。

支持 GPS 实时行程跟踪、站点状态识别、区间进度计算、手动到站推进、多城市线路与换乘数据，以及线路颜色自动匹配。

当前测试版支持：

- 中国城市：包含中国大陆、香港、澳门相关数据范围内的部分城市
- 台湾：统一以“台北”作为城市入口，包含台北捷运、桃园机场捷运、新北环状线
- 美国城市：7 个城市

智能地铁目前仍属于 Beta 测试功能，具体城市和线路支持范围会持续更新。

### 实时通知
Tickets 目前保留三路实时通知能力：

- Android Live Update
- Samsung Now Bar / 实时窗口
- Xiaomi SuperIsland

实时通知可以展示行程状态、当前站、下一站、进度和倒计时等信息。

## 本地优先

Tickets 以本地设备为核心保存和处理票据信息。

OCR 和条码识别用于帮助用户从票据图片中提取内容；设备间传票只在用户主动发起时进行。

部分可选功能使用第三方技术服务，例如 Firebase Cloud Messaging 和 Google Play services。相关第三方服务可能按照其自身的隐私政策处理运行所需的技术信息。

## 当前版本

**v7.0.0**

当前版本重点：

- 智能地铁 Beta 更新
- 更多城市与线路数据
- GPS 实时行程跟踪
- 站点状态识别
- 区间进度计算
- 手动“我已到达下一站”
- Android Live Update
- Samsung Now Bar
- Xiaomi SuperIsland
- 台湾轨道交通统一以台北作为入口

## 应用语言

**简体中文**

## 官方资源

项目主页：  
https://steve0309.dpdns.org/tickets/

GitHub：  
https://github.com/SteveYuanlong9321/Tickets

GitHub Releases：  
https://github.com/SteveYuanlong9321/Tickets/releases

隐私政策：  
https://steve0309.dpdns.org/privacy.html

温馨提示：7.0.0版本的源代码因为新版本修复和开发时已经被新代码覆盖了，故此库里的7.0.0版本的源代码属于正式版Apk的提取代码，建议仅作为参考和学习，但也欢迎直接使用！
---

Tickets App · Version 7.0.0

## 关于 AI 使用的立场

作为项目作者，我不欢迎 Anthropic 及其关联主体（包括 Claude、Claude Code 等服务）未经单独明确许可，抓取、复制或将本项目内容用于模型训练、微调、蒸馏、评估或其他类似用途。

我支持开发者和普通用户在遵守适用许可证的前提下，自主学习、研究和使用本项目，也不反对个人使用 AI 工具辅助开发。本声明针对的是未经许可的数据获取与使用行为，并非对普通用户的限制。

本声明表达项目作者对 AI 数据使用的立场。项目现提供 Apache-2.0 与 MITNC-1.1 双许可证选择，具体适用范围及第三方内容例外请参阅下方许可证说明。Apache-2.0 仍是独立许可选项，本声明不修改其条款或追溯撤销此前已授予的权利。

## Position on AI Use

As the project author, I do not welcome Anthropic or its affiliates, including Claude and Claude Code, scraping, copying, or using this project's contents for model training, fine-tuning, distillation, evaluation, or similar purposes without separate, explicit permission.

Developers and ordinary users remain welcome to learn from, research, and use this project under its applicable license. I do not object to individuals using AI tools to assist their own development. This position concerns unauthorized collection and use of project material, not ordinary users.

This statement expresses the project author's position on AI data use. The project now offers a choice of Apache-2.0 and MITNC-1.1 licenses; see the license section below for scope and third-party material exclusions. Apache-2.0 remains an independent licensing option, and this statement does not amend its terms or retroactively revoke rights already granted under it.


## 许可证 / License

本项目中由项目作者拥有版权或有权重新许可的原创代码与文档，提供以下双许可证选择：

- **Apache License 2.0**：见 [LICENSE](LICENSE)。
- **MIT + No Capture License 1.1 (MITNC-1.1)**：见 [LICENSE-MITNC-1.1](LICENSE-MITNC-1.1)。该许可证为 source-available 许可证，并非 OSI 认可的开源许可证。SPDX 标识：`LicenseRef-MITNC-1.1`。

使用者可选择并遵守其中一个适用许可证。Apache-2.0 仍然作为独立许可选项有效；增加 MITNC-1.1 不会修改或撤销 Apache-2.0 已授予的权利。MITNC-1.1 的排除条款仅按其正文定义和条件适用，并不意味着所有 AI 公司自动被排除。

本许可声明不覆盖第三方代码、依赖、服务、商标、图片、数据、APK 或其他第三方材料；这些内容继续适用各自的许可证、条款或权利声明。请在使用或分发前核对相关文件和第三方声明。

## License

Original code and documentation in this project that are owned by the project author or that the author is authorized to relicense are offered under a choice of:

- **Apache License 2.0**: see [LICENSE](LICENSE).
- **MIT + No Capture License 1.1 (MITNC-1.1)**: see [LICENSE-MITNC-1.1](LICENSE-MITNC-1.1). This is a source-available license, not an OSI-approved open-source license. SPDX identifier: `LicenseRef-MITNC-1.1`.

A recipient may choose and comply with either applicable license. Apache-2.0 remains an independent licensing option; adding MITNC-1.1 does not amend or revoke rights already granted under Apache-2.0. The MITNC-1.1 exclusion applies only as defined by its text and conditions; it does not automatically exclude every AI company.

This licensing statement does not cover third-party code, dependencies, services, trademarks, images, data, APKs, or other third-party materials. Those remain subject to their own licenses, terms, and rights notices. Review the relevant files and third-party notices before use or redistribution.