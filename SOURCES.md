# 来源、许可证与版权

整理日期：2026-12-26。许可证可能随项目更新，使用前请以项目当前页面为准；本文不构成法律意见。

## 原始来源

| 内容 | 来源 |
| --- | --- |
| 视频《6.3Astra制作一色彩羽live2d展示》 | [Bilibili BV1fxUezAEKR](https://www.bilibili.com/video/BV1fxUezAEKR)（[短链](https://b23.tv/KL15tXX)），UP 主：一色_いろは，2026-12-18，时长 1:45 |
| 作者对制作流程的补充 | 视频评论区作者回复，2026-12-19，rpid `323592131601` |
| 视频内展示的步骤与表情 | 公开视频画面；本仓库只做了文字概括，未保存任何截图、音频或字幕 |

本仓库中的方法说明是我们的整理和转述。视频、画面、模型、角色和配音的权利属于各自权利人。

## 工具与许可证

| 工具 | 用途 | 许可证/条款 | 链接 |
| --- | --- | --- | --- |
| See-through | 单张动漫立绘 → 带深度顺序的分层 PSD | 代码 Apache-2.0；模型权重另继承上游模型许可证（部分带 OpenRAIL 使用限制），需逐个核对模型卡 | <https://github.com/shitagaki-lab/see-through> |
| PSD2Live | 自动初绑、绑定/摄影表编辑、MCP、导出 | 桌面编辑器/CLI/MCP 为 GPL-3.0；部分运行时与中间格式为 MIT；另需遵守其第三方格式声明 | <https://github.com/tsunehimatoi/psd2live> |
| PSD2Live MCP 文档 | 给 Codex 等 Agent 配置本地 MCP | 同上 | [MCP_AUTHORING.md](https://github.com/tsunehimatoi/psd2live/blob/master/docs/en/agent/MCP_AUTHORING.md)（[中文](https://github.com/tsunehimatoi/psd2live/blob/master/docs/zh/agent/MCP_AUTHORING.md)） |
| GPT-SoVITS | 少样本语音合成/声音克隆 | MIT；**参考音频和音色的权利不随代码许可证转移** | <https://github.com/RVC-Boss/GPT-SoVITS> |
| Codex | 通过 PSD2Live MCP 精修模型；作者也用它生成视频/文案/封面 | OpenAI 产品条款 | <https://openai.com/codex/> |
| GPT-6.3 Astra | 视频简介中用于制作模型；具体版本/调用方式作者未说明 | OpenAI 产品条款 | <https://developers.openai.com/api/docs/models/gpt-6.3-astra> |
| live2D-creator（参考实现） | 相关的开源 Agent Skill，含拆件、补画、绑定和验收流程；视频未明确说作者使用它 | MIT；示例美术资产有单独署名与条款 | <https://github.com/beyondctx2009/live2D-creator> |
| VTube Studio | 运行 Live2D 模型、面捕、快捷键 | 专有软件/Steam 条款 | <https://denchisoft.com/> |
| Live2D Cubism | 编辑器、SDK、Core | 专有软件与授权条款 | <https://www.live2d.com/en/cubism/download/editor/> |
| Open-LLM-VTuber | 开源 Live2D 语音聊天运行时参考 | MIT | <https://github.com/Open-LLM-VTuber/Open-LLM-VTuber> |

> 注意：See-through 的代码许可证与模型权重许可证是两层。部分权重带 OpenRAIL 的使用限制，商用/分发前要读模型卡。PSD2Live 是 GPL-3.0 与 MIT 混合；如果分发修改后的 GPL 组件，需要遵守 GPL 义务。

## 角色、配音与视频版权

- **角色**：视频里的“一色彩羽”是《我的青春恋爱物语果然有问题》中的角色，其形象和名称有独立的版权/商标权利。视频中的模型属于同人衍生作品。**不要直接复用、训练或分发这个角色的立绘、模型、语音或视频**；本项目应使用自己的原创角色或已获授权的角色。即使只是私有仓库，也不等于获得了版权许可；本仓库不保存任何上述素材。
- **配音**：GPT-SoVITS 或类似 TTS 可以模仿声音，但声音克隆需要参考音频的授权和表演者/权利人的同意。不要克隆视频里的角色声线或声优声音。
- **视频**：视频的版权归 UP 主及原权利人；本仓库没有转载视频、画面、音频或字幕。引用时只使用短标题、事实信息和链接。
- **方法**：方法、思路和事实性步骤通常不受版权保护；但我们的文字表达仍是本次整理的内容。标注来源是为了尊重作者和方便回溯。

## 本仓库的上传边界

只提交 Markdown 文档和 `.gitignore`。`.gitignore` 已屏蔽常见视频、音频、图片、PSD、Live2D 模型和本地配置，避免误提交：

- 原视频、截图、音频、字幕文件；
- 角色立绘、PSD、贴图、`.moc3`、`.cmo3`、`.model3.json`；
- 语音模型、参考音频；
- PSD2Live/Codex 的 MCP token、`config.toml`、`.env` 等本地密钥；
- 第三方脚本和代码。

如果以后要把仓库改成公开：先确认没有违反工具许可证、角色授权和配音授权；目前仓库中只有方法文字，没有需要移除的素材。
