# worm-fluorescence

批量测量秀丽隐杆线虫荧光的 Codex 技能。AI 逐虫描边，你复核轮廓，ImageJ 从原图读数，导出逐虫 CSV、可编辑 ROI 和复核页。

## 看看实图小样

![上方是线虫 GFP 荧光图，下方用细黄线标出测量的 ROI](docs/public-demo/preview.png)

对图中的 ROI 实测：**10,104 像素，Mean 39.477**。

[原图](docs/media/celegans-gfp.jpg) · [可编辑 ROI](docs/public-demo/outline.roi) · [全精度 CSV](docs/public-demo/measurements.csv) · [复测步骤](docs/public-demo/README.md)

图源：[Dan Dickinson，Goldstein Lab，UNC Chapel Hill](https://commons.wikimedia.org/wiki/File:C._elegans.jpg)（[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)）。下图只叠加轮廓，示例数值来自公开 JPEG。

## 开始试用

1. 在 Windows 上按[安装说明](INSTALL.md)配置 Codex 技能、Python 和 ImageJ。
2. 先用 1–3 张单帧 RGB8 图像试跑。测量前确认纳入规则，复核后再扩到整批。
3. 打开复核页检查轮廓。重跑时，只重新测量有变动的图片。

在 Codex 里可以这样说：

> 用 $worm-fluorescence 先试测这个文件夹里的 3 张图。先跟我确认纳入规则，再给我逐虫 CSV、ROI 和复核页。

CSV 记录每条 ROI 的面积、Mean、最小值和最大值。Mean 为 RGB 三通道的非加权亮度，未扣背景。按纳入规则可另导出最终统计表。

[操作命令](references/workflow.md) · [统计规则](references/eligibility.md) · [合成测试](docs/quick-demo/README.md) · [验证记录](docs/VALIDATION.md) · [MIT 许可](LICENSE)
