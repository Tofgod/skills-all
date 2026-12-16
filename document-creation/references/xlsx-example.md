# Excel 跨表汇总示例

下面是 `create_excel` 的完整参数，使用模拟数据。每组访客数大于零，明细可筛选，汇总表从明细重新计算总比率，改动输入后可在 Excel 复算。

```json
{
  "name": "报名页测试数据.xlsx",
  "sheets": [
    {
      "title": "明细",
      "rows": [
        ["版本", "访客数（人）", "报名数（人）", "报名率"],
        ["A 版", 400, 36, {"formula":"IF(B2>0,C2/B2,\"\")"}],
        ["B 版", 400, 52, {"formula":"IF(B3>0,C3/B3,\"\")"}]
      ],
      "style": {
        "recalculate": true,
        "freezeHeader": true,
        "autoFilter": true,
        "numberFormats": ["general","integer","integer","percent"]
      }
    },
    {
      "title": "汇总",
      "rows": [
        ["范围", "访客合计（人）", "报名合计（人）", "整体报名率"],
        ["全部版本", {"formula":"SUM('明细'!B2:B3)"}, {"formula":"SUM('明细'!C2:C3)"}, {"formula":"IF(B2>0,C2/B2,\"\")"}]
      ],
      "style": {
        "numberFormats": ["general","integer","integer","percent"]
      }
    }
  ]
}
```

核算时，A 版为 9%，B 版为 13%，差 4 个百分点。合计 800 位访客、88 人报名，整体报名率 11%。两个版本样本量相等只在此例中成立。
