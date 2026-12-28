# Deep Signal · Shot direction / 分镜提示词

These prompts describe the performance for an animator. [GNM v4 Lite](https://huggingface.co/sayakaaiart/gnm-v4-lite) takes visual input and estimates parameters. It does not render this scene from text.

### One uninterrupted take

> Frame a brass diving robot on the left and a translucent coral-pink jellyfish on the right. Place the lamp on the side of the helmet. In the first two seconds the bell sinks almost level with the lamp. As it rises, tilt the helmet and lamp together. Let the tentacles follow a fraction later. Two smaller bells drift out of the dark coral. Keep the diver’s smile and the three bells visible at the end.

> 固定广角镜头。黄铜潜水机器人在左侧，透明的珊瑚粉水母在右侧。头灯装在头盔侧边。前两秒水母伞盖下沉到接近灯头的高度。水母上升时，头盔带着灯一起抬起，触须慢半拍。两只小水母从珊瑚后游出来。结尾同时看清微笑和三只水母。

### Two passes through the same gap

> Keep the water, swimming motion, lamp mounting point and camera unchanged. At frame 53 the beam points straight across. At frame 77 it points up 21°. Omit the intermediate head samples. First hold the old angle, then interpolate the gap. Pause both passes at frame 70. Does the center of the beam meet the bell or the trailing arms?

> 两次保持水流、水母轨迹、灯的安装点和机位不变。第 53 帧光束水平，第 77 帧向上抬 21 度，中间不提供姿态数据。先保持原角度，再用直线补间。两次都停在第 70 帧，观察光束中心落在伞盖还是触须上。
