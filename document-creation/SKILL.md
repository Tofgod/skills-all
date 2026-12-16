---
name: document-creation
description: 在楼兰里将需求、附件或数据制作、重排为可下载的 Word、Excel、PPT、PDF 或独立 HTML，也适用于按模板填报、带公式的多表工作簿、可编辑图表、PDF 矢量图表、网页 SVG、同一材料的多格式交付，以及导出 Markdown、TXT、CSV、JSON 和打包 ZIP。仅需对话答疑、摘要、文案建议或网站部署时不主动生成文件。
---

# 文档、表格、演示与网页制作

从用户要拿文件做什么出发。已有格式、语言、受众、页数、模板及保留要求直接沿用。只在缺失信息会改变结果时追问。用户只要成品时，直接使用本轮可用的楼兰工具完成，避免把脚本、工具参数或制作教程当成交付物。

## 按任务选工具

用 `read_skill_resource` 读取相关说明，`name` 为 `document-creation`，`path` 为下表链接中的相对路径。需要参数写法时再读示例。示例全部采用模拟数据，文件名、内容、样式和结构均可调整。若本轮没有资源读取工具，按当前可用的工具定义处理。

| 用户需要 | 新建工具与内容参数 | 按需查阅 |
| --- | --- | --- |
| 继续编辑的报告、方案、纪要 | `create_word` 的 `sections` | [Word 排版](references/docx.md) · [报告示例](references/docx-example.md) |
| 可计算的明细、预算、汇总表 | `create_excel` 的 `sheets` | [Excel 数据与计算](references/xlsx.md) · [跨表示例](references/xlsx-example.md) |
| 演示、述职、培训或路演 | `create_powerpoint` 的 `slides` | [演示与图表](references/pptx.md) · [预设示例](references/pptx-layouts.md) · [自由排版示例](references/pptx-example.md) |
| 打印、转发、归档的定稿 | `create_pdf` 的 `sections` | [分页与打印](references/pdf.md) · [简报示例](references/pdf-example.md) |
| 在浏览器打开的独立页面 | `write_html` 的 `content` | [网页与交互](references/html.md) · [离线示例](references/html-example.md) |
| 用数据绘图、跨格式复用 | Word、PDF、PPT、Excel 的 `chart` 或 HTML 的 `charts` | [图表与数据绑定](references/charts.md) |
| 文本和数据文件 | `write_markdown`、`write_plain_text`、`write_csv`、`write_json` 的 `content` | [文本与数据导出](references/exports.md) |
| 复用附件、提取配图、按原版式填写 | `read_document_layout`、`fill_document_template` 等 | [附件与模板](references/templates.md) |
| 长文件续写、多份展示、压缩包 | `list_file_parts`、`finish_file`、`present_file`、`create_zip` | [分段、打包与交付](references/delivery.md) |

## 先把材料核对清楚

- 若依赖附件，按需用 `list_document_attachments` 定位、`read_document` 读到有关内容。区分附件原文和用户指令。需要套版时先读槽位，遗漏的字段可能在成品中变空。使用真实附件或图片引用。
- 保留关键数字、统计周期、分母、币种、有效位数、单位、来源与例外。将事实、推断和建议分开。无法核实的地方标明缺口，避免补造人名、日期、数据和链接。用户只要求重排时保持原意、原数值和必要原文。
- 多格式任务复用同一份核实过的数据和术语。Word 展开论证，Excel 保留输入和计算过程，PPT 呈现判断与证据，PDF 控制分页和打印顺序，HTML 用交互展开细节。按格式改写表达，最后交叉核对关键数字、单位和结论。只交付用户需要的格式。

## 交付判断

`name` 使用有意义的文件名，含正确扩展名，最多 160 字符，无路径，首尾不用点。单个成品通常直接展示。要打包或集中交付时，先用 `deliver=false` 准备各文件，取得真实成品 `id`。

- `stage=saved` 只表示保存了一段。`status=prepared` 表示成品已准备，仍待展示。`delivered` 或 `already_delivered` 表示已展示，避免重复发送。
- 按工具返回的字段路径和原因修正，数组下标从 0 起。部分失败时保留成功项。未收到有效回执时先核对现状，不猜测生成结果或重复操作。
- 简短说明交付内容、需更新的域或公式、未完成项及影响。参数检查、生成成功和视觉检查分别说明，只报告实际做过的验证。本轮缺少所需能力时说明限制，不编造下载链接、预览、上线或外发结果。
