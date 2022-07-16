官方版的YOLOv7相同体量下比YOLOv5精度更高，速度快120%（FPS），比 YOLOX 快180%（FPS），比 Dual-Swin-T 快1200%（FPS），比 ConvNext 快550%（FPS），比 SWIN-L快500%（FPS）。
在5FPS到160FPS的范围内，无论是速度或是精度，YOLOv7都超过了目前已知的检测器，并且在GPU V100上进行测试， 精度为56.8% AP的模型可达到30 FPS（batch=1）以上的检测速率，与此同时，这是目前唯一一款在如此高精度下仍能超过30FPS的检测器。

本文做出的贡献如下：
设计了几种可训练的bag-of-freebies，使实时检测器可以在不提高推理成本的情况下大大提高检测精度；

对于目标检测的发展，作者发现了两个新的问题，即模块重参化如何高效替代原始模块，以及动态标签分配策略如何处理好不同输出层的分配。因此在本文中提出了方法进行解决。

作者为实时探测器提出了“扩展”和“复合缩放”（extend” and “compound scaling”)方法，可以更加高效地利用参数和计算量，同时，作者提出的方法可以有效地减少实时探测器50%的参数，并且具备更快的推理速度和更高的检测精度。（这个其实和YOLOv5或者Scale YOLOv4的baseline使用不同规格分化成几种模型类似，既可以是width和depth的缩放，也可以是module的缩放）

OLOv7-E6 目标检测器（56 FPS V100，55.9% AP）比基于Transformer的检测器 SWIN-L Cascade-Mask R-CNN（9.2 FPS A100，53.9% AP）的速度和准确度分别高出 509% 和 2%，并且比基于卷积的检测器 ConvNeXt-XL Cascade-Mask R-CNN (8.6 FPS A100, 55.2% AP) 速度提高 551%，准确率提高 0.7%，以及 YOLOv7 的表现还优于：YOLOR、YOLOX、Scaled-YOLOv4、YOLOv5、 DETR、Deformable DETR、DINO-5scale-R50、ViT-Adapter-B 和许多其他速度和准确度的目标检测器。此外，只在 MS COCO 数据集上从零开始训练 YOLOv7，而不使用任何其他数据集或预训练的权重。

[Welcome to the yolov7 wiki!](https://mp.weixin.qq.com/s?__biz=MjM5ODExNDA2MA==&mid=2449947553&idx=1&sn=6633e693468a06542cac43f4e4691f21&chksm=b13c3dc2864bb4d4290a139d6c0a9633a255b657cc331651f375085698e37b5e73f359430fb4&mpshare=1&scene=1&srcid=0711x1fnA8mFWYrhYKY8K344&sharer_sharetime=1657519866057&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd)

https://mp.weixin.qq.com/s?__biz=MzUxNjcxMjQxNg==&mid=2247550919&idx=2&sn=884a1f6f2c969d67a4c532511b8240a9&chksm=f9a17548ced6fc5e44e8d7db791181f90e2d8f024c14c7765726d0face59e6c8797caf029f1a&mpshare=1&scene=1&srcid=0707CkTQcUImmWvLLzbdHgwu&sharer_sharetime=1657171000826&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd


