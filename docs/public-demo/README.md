# 真实图片小样：一张图，一条 ROI

[原始 JPEG](../media/celegans-gfp.jpg) · [可编辑 ImageJ ROI](outline.roi) · [全精度 CSV](measurements.csv)

这是 Dan Dickinson（Goldstein Lab，UNC Chapel Hill）公开发布的秀丽隐杆线虫 GFP 显微图，见 [Wikimedia Commons 原始说明](https://commons.wikimedia.org/wiki/File:C._elegans.jpg)。原图及 [ROI 叠加预览](preview.png)按 [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) 提供；底图未调色，预览仅叠加实测掩膜边缘。不是项目作者采集的原始显微数据。

## 用 ImageJ 复测

1. 用 ImageJ 打开 JPEG，然后打开下载的 `outline.roi`，让选区叠加到图上。不要对 JPEG 重新缩放或调色。
2. 测量选择 Area、Mean gray value、Min & max gray value；RGB 采用非加权亮度，不扣背景。面积以像素数比较，不另作物理单位校准。
3. 点 **Analyze → Measure**。ImageJ 1.54p 的本次实跑显示 Area = 10104、Mean = 39.477、Min = 2、Max = 94；全精度值见 CSV。工作流另用解码后的像素与 ImageJ 掩膜复算，可见轮廓不等同完整解剖边界。

## 用项目工作流复跑

按[安装说明](../../INSTALL.md)配置 ImageJ 和已约定的测量设置。只把 `celegans-gfp.jpg` 放进新建的 `input/PUBLIC/`，用仓库的 `workflow.py init --source input --run demo-run` 初始化。将本页的 [selections.json](selections.json)复制到 `demo-run/`；参考[规则说明](../../references/analysis_rules.md)，确认该演示批次的测量和纳入规则。再运行 `python scripts/workflow.py measure --run demo-run` 及 `python scripts/workflow.py export --run demo-run --audit`。结果位于 `demo-run/tables/ALL_per_worm.csv`。初始化命令同样用 `python scripts/workflow.py` 执行。

这份轮廓由 AI 助手按公开图上可见荧光目视描绘（不是自动分割），未做人类真值验证，也未纳入训练或正式实验统计。
