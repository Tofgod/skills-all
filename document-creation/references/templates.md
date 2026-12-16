# 附件、图片和模板

## 获取正确的材料

- `list_document_attachments` 无参数，列出最近一批文档的 `index`、`name` 和 `documentId`。用 `read_document` 按页读取正文。可用完整文件名定位历史上传，索引从 1 开始，文件名与索引同传要匹配。收到候选列表时先核对附件，别把候选当正文。页面可能是分批读取的文本，注意 `totalPages`、截断提示和所需范围。
- 只为配图时，`catalog_document_images` 会给出 `images[].id`、名称和可用位置，不额外向用户发送下载。需要判断图片内容时，对同一附件使用 `view_document_image`，`imageId` 填上一步的图片 ID。用户要提取原图时才用 `extract_document_images`。PDF 和 PPT 可指定源页 `page`，续取用 `nextOffset` 作为 `offset`。
- 用户提及会话里已有的素材，可按需用 `list_chat_media` 确认对象。文件工具的 `imageId` 使用该工具可接受的上传或提取图片引用。不要把任意素材号、文件名、下载地址、文档 ID 或描述塞进图片字段。

## 同格式重建

要复用排版时，用 `read_document_layout` 读取相关各页的 `format`、`templateId`、`usage` 和槽位。正文与排版分开核对。`fill_document_template` 传新文件名 `name`、相同的 `format`、真实 `templateId` 和按输出顺序排列的 `templatePages`，每项为用原 `slot` 字符串作键的对象。一次 1–100 项。不要同时传新建用的 `sections`、`sheets` 或 `slides`。原附件保持不变。

| 格式 | 一项代表什么 | 如何保留和替换 |
| --- | --- | --- |
| `docx` | 一次完整的原文档版式，省略 `source`。`blocks` 每批最多 30 个，读取批次对应同一套槽位 | 覆盖所有非空槽。文字传字符串，固定标签用布尔 `true`，表格传字符串或 true 组成的二维数组，图片传带 `imageId` 的对象。明确略过用 `null`。不要把每批 blocks 当成一份独立模板重复生成。 |
| `xlsx` | 一张工作表，`source` 从 1 开始，`name` 可重命名 | 地址如 `B3` 作键，值填文字、数值或布尔值。`{"copy":true}` 仅复用显示文字。注意 `cellSamplesTruncated`。需要可重算公式时用 `create_excel` 重建，模板路径不会将公式对象写成可计算公式。 |
| `pptx` | 一张幻灯片，`source` 从 1 开始 | 文字填字符串或 `{"copy":true}`，表格按原尺寸填二维数组，图片用 `imageId` 对象。图表可复制受支持的缓存，或传 `type`、`categories`、`values` 和可选的 `text`、`series`，复用原位置。 |
| `pdf` | 一张源页，`source` 从 1 开始 | 用编号槽位填文字，保留原标签用布尔 `true`，图片用 `imageId` 对象。按原区域控制长度，重新核对换行。 |

例如 PPT 返回第 2 页的标题槽 `1` 和图表槽 `3` 时，下面是一项的写法。实际任务从版式回执取键，另行补齐要保留的其他槽。

```json
{"source":2,"1":"B 版多获得 16 次报名","3":{"type":"columnChart","text":"报名人数（人）","categories":["A 版","B 版"],"values":[36,52]}}
```

Excel、PPT、PDF 漏填的位置可能为空。逐项核对固定文字、图片和需要保留的页面。遇到 `unsupported`、复杂图表、动画、批注或签章时说明重建差异。模板填充无法保证安全涂黑或签名有效性。

跨格式转换按目标格式重新组织内容。HTML、Markdown、TXT、CSV、JSON 参考件用相应写入工具传完整内容，可附同格式 `templateId`，没有自动合并原文的效果。
