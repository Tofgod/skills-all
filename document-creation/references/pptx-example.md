# 可编辑的演示文稿示例

演示三页汇报，依次说明结果、证据和复测设计。第二页使用原生可编辑图表。以下为 create_powerpoint 的完整参数，全部数字均为模拟数据。实际交付须替换内容、结论和文件名。

```json
{
  "name": "报名页实验复盘.pptx",
  "slides": [
    {
      "background": "#102F3D",
      "elements": [
        {
          "type": "rectangle",
          "x": 56,
          "y": 60,
          "width": 44,
          "height": 6,
          "fill": "#5DD6BB"
        },
        {
          "type": "text",
          "x": 52,
          "y": 76,
          "width": 580,
          "height": 40,
          "text": "实验复盘     /     落地页",
          "size": 16,
          "color": "#86E1CF",
          "bold": true
        },
        {
          "type": "text",
          "x": 50,
          "y": 136,
          "width": 862,
          "height": 75,
          "text": "B 版多获得 16 次报名",
          "size": 44,
          "color": "#FFFFFF",
          "bold": true
        },
        {
          "type": "text",
          "x": 52,
          "y": 221,
          "width": 847,
          "height": 62,
          "text": "两组各有 400 位访客。建议保留 A 版作对照，再进行一轮复测。",
          "size": 20,
          "color": "#D1E4EC",
          "bold": false
        },
        {
          "type": "text",
          "x": 48,
          "y": 310,
          "width": 340,
          "height": 90,
          "text": "+4 个百分点",
          "size": 37,
          "color": "#67E3C4",
          "bold": true
        },
        {
          "type": "text",
          "x": 427,
          "y": 328,
          "width": 430,
          "height": 52,
          "text": "报名率从 9% 升至 13%",
          "size": 23,
          "color": "#FFFFFF",
          "bold": true
        },
        {
          "type": "text",
          "x": 52,
          "y": 478,
          "width": 590,
          "height": 29,
          "text": "增长研究   /   模拟数据，仅供演示",
          "size": 12,
          "color": "#ACCDDA",
          "bold": false
        },
        {
          "type": "text",
          "x": 790,
          "y": 478,
          "width": 112,
          "height": 29,
          "text": "01   /   03",
          "size": 12,
          "color": "#ACCDDA",
          "bold": false,
          "align": "right"
        }
      ]
    },
    {
      "background": "#F6F9FA",
      "elements": [
        {
          "type": "text",
          "x": 48,
          "y": 40,
          "width": 862,
          "height": 60,
          "text": "访客数相同，B 版报名率更高",
          "size": 32,
          "color": "#142F41",
          "bold": true
        },
        {
          "type": "text",
          "x": 50,
          "y": 104,
          "width": 820,
          "height": 34,
          "text": "每组 400 人     /     报名率按报名人数除以访客数计算",
          "size": 15,
          "color": "#426171",
          "bold": false
        },
        {
          "type": "columnChart",
          "text": "报名人数（人）",
          "categories": [
            "A 版",
            "B 版"
          ],
          "values": [
            36,
            52
          ],
          "x": 52,
          "y": 165,
          "width": 475,
          "height": 278
        },
        {
          "type": "text",
          "x": 573,
          "y": 170,
          "width": 310,
          "height": 48,
          "text": "36 人  →  52 人",
          "size": 25,
          "color": "#086B62",
          "bold": true
        },
        {
          "type": "text",
          "x": 573,
          "y": 235,
          "width": 320,
          "height": 160,
          "text": "两组访客来源和分流方式仍待核实。仅凭本轮结果，还不能认定页面改版带来了全部增量。",
          "size": 18,
          "color": "#142F41",
          "bold": false
        },
        {
          "type": "text",
          "x": 52,
          "y": 478,
          "width": 590,
          "height": 29,
          "text": "增长研究   /   模拟数据，仅供演示",
          "size": 12,
          "color": "#4D6A79",
          "bold": false
        },
        {
          "type": "text",
          "x": 790,
          "y": 478,
          "width": 112,
          "height": 29,
          "text": "02   /   03",
          "size": 12,
          "color": "#4D6A79",
          "bold": false,
          "align": "right"
        }
      ]
    },
    {
      "background": "#F6F9FA",
      "elements": [
        {
          "type": "text",
          "x": 48,
          "y": 40,
          "width": 866,
          "height": 62,
          "text": "复测前，先统一分组和统计口径",
          "size": 32,
          "color": "#142F41",
          "bold": true
        },
        {
          "type": "rectangle",
          "x": 55,
          "y": 148,
          "width": 4,
          "height": 55,
          "fill": "#0F897E"
        },
        {
          "type": "text",
          "x": 76,
          "y": 150,
          "width": 185,
          "height": 43,
          "text": "核对流量来源",
          "size": 19,
          "color": "#06665E",
          "bold": true
        },
        {
          "type": "text",
          "x": 293,
          "y": 148,
          "width": 603,
          "height": 66,
          "text": "按渠道分层，让两版在相同周期内获取可比流量。",
          "size": 18,
          "color": "#142F41",
          "bold": false
        },
        {
          "type": "rectangle",
          "x": 55,
          "y": 246,
          "width": 4,
          "height": 55,
          "fill": "#0F897E"
        },
        {
          "type": "text",
          "x": 76,
          "y": 248,
          "width": 185,
          "height": 43,
          "text": "统一去重规则",
          "size": 19,
          "color": "#06665E",
          "bold": true
        },
        {
          "type": "text",
          "x": 293,
          "y": 246,
          "width": 603,
          "height": 66,
          "text": "每位访客只计入一组，两版使用同一报名完成事件。",
          "size": 18,
          "color": "#142F41",
          "bold": false
        },
        {
          "type": "rectangle",
          "x": 55,
          "y": 344,
          "width": 4,
          "height": 55,
          "fill": "#0F897E"
        },
        {
          "type": "text",
          "x": 76,
          "y": 346,
          "width": 185,
          "height": 43,
          "text": "确认报名质量",
          "size": 19,
          "color": "#06665E",
          "bold": true
        },
        {
          "type": "text",
          "x": 293,
          "y": 344,
          "width": 603,
          "height": 66,
          "text": "同步统计有效报名，预先设定样本量和停止条件。",
          "size": 18,
          "color": "#142F41",
          "bold": false
        },
        {
          "type": "text",
          "x": 52,
          "y": 478,
          "width": 590,
          "height": 29,
          "text": "增长研究   /   模拟数据，仅供演示",
          "size": 12,
          "color": "#4D6A79",
          "bold": false
        },
        {
          "type": "text",
          "x": 790,
          "y": 478,
          "width": 112,
          "height": 29,
          "text": "03   /   03",
          "size": 12,
          "color": "#4D6A79",
          "bold": false,
          "align": "right"
        }
      ]
    }
  ]
}
```
