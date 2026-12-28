# 深海信号

[六秒无声短片](demo.mp4) · [分镜与提示词](prompts.md) · [English](README.md)

水母突然上浮，潜水机器人连续 23 帧没有收到新的头部姿态。灯光还能跟上吗？

1. 下载 [index.html](index.html) 原始文件，在浏览器离线打开，点 **Play**。
2. 点 **Lost track** 停在 2.80 秒。**Hold pose** 让头灯保持前一角度，光束落在触须附近。**Bridge gap** 根据前后两帧补出倾角，灯光回到伞盖。两版的水母位置相同。
3. 点 **Opening** 从头重播。两个版本都缺第 54 至 76 帧，从零开始计数。补间依赖第 77 帧，适用于已有录像，无法知道空缺期间真实发生的动作。
4. **Sample JSON** 下载示例，**Load JSON** 读取自己的灯光轨迹，**Reset** 恢复原轨迹。每行是一对帧号与顺时针角度，按 25 帧每秒计算。帧号从 0 到 149 严格递增，角度范围 ±30 度。文件最多 64 KiB，含 2 至 150 组数据。

用 **Save PNG** 从两种模式分别保存同一时刻，或取用[保持](before.png)和[补间](after.png)。在 [Teruns 双图工具](https://teruns.com/before-after-studio?utm_source=github&utm_medium=deep_signal&utm_campaign=before-after-studio&utm_content=before-after-studio) 按顺序载入，选 **Side by side**，让两张图完整显示再导出。自己试拍时固定手机，改变台灯方向，让同一物件的不同部位亮起来。在线工具仅制作静帧对照，动画和轨迹切换在离线页完成。[更多动效案例](https://github.com/Haihe2026/awesome-ai-motion-examples)

[GNM v4 Lite](https://huggingface.co/sayakaaiart/gnm-v4-lite) 是独立开发者的参数估计器。[视频输出脚本](https://huggingface.co/sayakaaiart/gnm-v4-lite/blob/main/predict.py)保留检测成功的原始帧号。[英文说明](README.md)提供可选的本地转换示例，使用可信的 25 fps 输入，将前六秒的颈部与头部旋转转换为相对首帧的倾角。正面起拍，镜像输入可能需要反转角度。请妥善保管个人素材和轨迹。

本片用代码原创绘制，轨迹手工设定。转换示例用合成矩阵验证，未运行模型或采集真人影像。仓库的 MIT 许可仅适用于这里的原创文件。
