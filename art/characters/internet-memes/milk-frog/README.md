# Milk Frog / 奶蛙

采用网传经典 3D 造型，保留黄身、绿眼、奶白腹部和深色爪尖。站姿、工作姿势和大笑定姿由 OpenAI ImageGen 生成。 [热梗报道](https://news.southcn.com/node_08203b6b14/5c38574ae9.shtml) · [大笑动作参考](https://naiwa.meme/video/v066/)

七段动作使用本地 ComfyUI 的 MiniMax H3 FL2VA 和 LightX2V v1.2 四步生成。普通站姿作为大笑的首尾控制。大笑定姿用于动作审查，中段由 H3 连续生成捧肚、仰头张嘴、笑颤和回正闭嘴。工作镜头使用实体键盘和有支撑的小桌。

原片为 512×512、24 fps，透明 GIF 经 CPU 绿幕抠像和边缘去绿处理，保留全部 426 个正序帧，保全绿色虹膜、奶白腹部和牙齿。大笑为 107 帧、4 秒。导入包包含无声循环 GIF、人设和原创互动台词。

[制作记录](source.json)保存来源、实际提示词和工作流校验值。[Python 播放记录](playback.json)包含逐状态的实际导入与循环检查。
