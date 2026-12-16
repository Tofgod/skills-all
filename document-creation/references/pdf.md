

## 选择表达和版式

确认用途、读者、版本、纸张方向与必须保留的图表。短简报先写结论、证据和建议，长报告将口径、明细和来源分层。打印用图在灰度下也要有文字或符号区别。每个图表旁写清指标、单位、统计周期和出处，避免仅依靠颜色解释异常。

- 常规报告调用 create_pdf，传 name 与 sections，按阅读顺序组织 title、body、rows 或 imageId，每节至少一项。title 生成书签，使用有意义且可区分的章节名。正文换行分段。表格、配图和文字分节放置时，说明与对象相邻。
- 全文统一 A4。首节 style 可设 orientation 为 portrait 或 landscape，header 和 footer 为各不超过 100 字的单行文字，pageNumbers 为布尔值。宽表优先精简列名和单位，再考虑横向。后续重点章节用 style.pageBreak 另起一页。
- rows 首行为表头，列数一致。短表头便于续页重排，超过 8 列会分组。把大表主动拆成带同一标识列的子表。长备注移至正文，保留行号。配图可从 catalog_document_images 获取 imageId，必要时先用 view_document_image 确认清晰度和内容。
- 已指定 PDF 版式时，用 read_document_layout 取得 templateId 与可写区域。fill_document_template 传 format 为 pdf，templatePages 的 source 从 1 起，按 slot、usage 填写。检查新文案能否放进原区域，不声称已安全涂黑、签章或满足 PDF/A。
- 只有必须使用网页样式且本轮提供 html_to_pdf 时才走打印流程。让 write_html 生成自包含的打印稿，设置 checkPage=true、deliver=false。用 prepared 成品的 id 和输出 name 调用 html_to_pdf，布局用 @page 和 @media print。打印功能不可用时说明限制，未经确认不声称保留网页原貌。

交付前检查书签命名、重复表头、统计总数、正文和附录引用。无法实际查看输出页面时，避免保证确切页数或无裁剪。
