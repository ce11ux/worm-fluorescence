# 合成小样：两个交叠的 ROI

这是一张程序生成的 RGB 图，不是线虫实验图。两个矩形轮廓由 [make_demo.py](../../examples/make_demo.py) 预设，没有调用 AI 圈选。

![合成输入和 ImageJ 掩膜边界对照](preview.png)

- [input.png](input.png)：原始合成图，180 × 130 像素。
- [demo-rois.zip](demo-rois.zip)：工作流生成的两条可编辑 ImageJ ROI。先用 ImageJ 打开 PNG，再在 ROI Manager 里点 **More → Open…** 导入 ZIP，然后可勾选 **Show All**。
- [preview.png](preview.png)：同一张输入图的左右对照，右图只叠加 ImageJ 输出的掩膜边界，亮度未增强；不是软件截图。
- [measurements.csv](measurements.csv)：首次 ImageJ 测量中该图的三列摘录。Area_px 是区域像素数；Mean 是未扣背景的非加权 RGB 亮度。技术测量保留两条记录，交叠处可以分别计入两条 ROI。

## 复现

先按[安装说明](../../INSTALL.md)配置 Python、Java 和 ImageJ。在仓库根目录，用已配置的虚拟环境解释器运行：

```sh
python -X utf8 scripts/verify_install.py --config references/local_environment.json --output ../worm-demo-check
```

把配置路径替换成自己的，输出目录须为仓库外未存在的目录。无桌面 Linux 参照[安装页](../../INSTALL.md)加上虚拟显示。验证脚本会生成 3 张测试图，首次测量并核对固定期望值，然后故意修改其中一条轮廓以测试缓存和复核。因此，**脚本跑完后，`run/tables/ALL_per_worm.csv` 含修订后的结果**，不应把它当作本页的首次测量表。要追查本例，可在 `run/history/` 中查找含 `imagej/DEMO/DEMO_001/verified_measurements.json` 的历史目录，那里保存了首次测量和原版 ROI。整套测试的通过情况见输出目录下的 `verification.json`。

本例只演示用法和软件行为，不是实验数据，也不代表真实图像的识别准确率。
