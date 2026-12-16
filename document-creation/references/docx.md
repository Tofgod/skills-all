

## 组织正文

先明确收件人要做的决定。报告首段给结论和限制，方案说明目标、可执行步骤、责任与验收，纪要分开记录决议、待办和未决事项。用短标题表达本节论点。数据与推断分段，引用靠近相应段落。保留原文中有约束力的措辞、编号和例外。

## 排版和生成

- 新作调用 create_word，传 name 和有序 sections。每节至少有 title、body、rows、imageId 一项。正文以换行分段，枚举和编号用清晰文本，避免在正文放 Markdown 分隔符或用空格对齐。
- 标题用 style.level 1 至 6，必须同时有 title。连续分级，短文节制使用目录。仅首节 style 可写 header、footer（各最多 180 字）、pageNumbers 和 toc。目录可在 Word 更新域，页码可能随阅读环境变化。
- 确立一套字号与留白。可从正文 size 11、titleSize 16、lineSpacing 1.5、after 8 起步，每节显式复用。字体用 font，正文与标题颜色用 color、titleColor，格式 #RRGGBB。indent 为首行缩进磅数，pageBreak 用于重要新章。不要用空行撑页。
- 表格 rows 使用等长二维数组，首行写列名与单位。过宽时按主题拆表，重复标识列。图片用 catalog_document_images 返回的真实 imageId，必要时用 view_document_image 核对，style.imageWidth 为像素。图注交代对象、时间、来源。
- 套用 DOCX 时用 read_document_layout 找到 templateId、slot 和 usage。fill_document_template 的 format 为 docx，templatePages 按返回的槽名填写，Word 省略 source。复杂域、批注、修订和精确浮动定位不可承诺保留。

核对标题层级、编号引用、表格总计、责任人与日期来源。没有用户依据的负责人和期限保留待定。
