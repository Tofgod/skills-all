

## 先确定讲述顺序

按听众要做的决定安排内容。管理汇报先给判断，再给证据、风险与行动。培训材料按目标、演示、练习、检查组织。用户指定页数时分配每页任务，删去无信息量的过场。每页有一个能单独读懂的结论标题，数字旁给口径和来源。区分相关与因果，变化用百分比或百分点时明确基准。

## 生成路径

- 调用 create_powerpoint，传 name 和 slides。常规页可用 title、body、rows、imageId，过长会自动续页。需要精确排版时整页用 elements，避免与自动正文抢位置。背景 background 与颜色用 #RRGGBB。
- 每页画布 960 × 540 磅，原点左上。每个元素写 type、x、y、width、height，宽高为正且不出界。建议左右留 48 至 60 磅，标题 28 至 36、正文 17 至 22、脚注至少 12 磅。用共同基线和少量色彩建立层级。检查长中文、数字和图例的实际占位，优先压缩文案。
- 文字用 text，矩形用 rectangle 或 roundRect，圆用 ellipse。用 fill、border、color、size、bold、align 表达样式。image 必须有真实 imageId，附件用 catalog_document_images 取图，必要时用 view_document_image 看图后再布局。保留可编辑文字和原生图表。
- 比较用 columnChart，长标签排名用 barChart，连续时间用 lineChart 或 areaChart。pieChart 限单系列、非负且总和为正。radarChart 仅用于量纲已统一的指标。首系列填 text、categories、values，分类 1 至 256 个，后续 series 最多 7 组，每组含 name、values。所有数值数组等长且顺序一致。显示单位，缺失值不得擅自补零。
- 指定 PPTX 模板时，用 read_document_layout 读取相关页，fill_document_template 传 format 为 pptx、templateId 和 templatePages。每项用 source 标明从 1 开始的源页，按 slot 与 usage 填写。支持的图表槽可传 {"copy":true} 保留缓存数据，更新时填完整图表数据。遇到复杂效果或不支持的图形，说明重建差异。

交付前核对页序、标题与数据一致性、重复元素、图文重叠和可读性。每页最多 128 个元素，自动续页只在首张放置自定义元素。
