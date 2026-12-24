# Woosh-DFlow 音效资产

这个仓库保存使用 SonyResearch/Woosh-DFlow 生成并混音的环境音效草稿。模型面向文本到音效生成，原始项目位于 [SonyResearch/Woosh](https://github.com/SonyResearch/Woosh)。

## 资产目录

- [爆炸音效](assets/woosh-dflow/woosh-explosion/index.html)
- [冰雹与暴雨](assets/woosh-dflow/woosh-weather/index.html)
- [战场多层音效](assets/woosh-dflow/woosh-battlefield/index.html)
- [古代集市、竹林暴雨与寄秋亭夜景](assets/woosh-dflow/woosh-scenes/index.html)
- [港口暴风雨、地下洞穴遗迹与雪夜小镇](assets/woosh-dflow/woosh-scenes-extra/index.html)`r`n- [历史剧战地多层声景](assets/woosh-dflow/woosh-226-inspired/index.html)`r`n- [刺杀悬疑多层声景](assets/woosh-dflow/woosh-assassination/index.html)

每个试听页都包含 WAV、MP3、分层音频和生成参数。多层场景还包含最终立体声混音。

## 生成规格

- 采样率为 48 kHz
- Woosh-DFlow 采样步数为 4
- 音频采用 5 秒短片段
- 多层混音加入时间延迟、增益、左右声像和软削波
- 所有音频均在 NVIDIA RTX 3060 上完成生成

## 许可说明

本仓库不包含模型权重。Woosh 公开权重采用 CC-BY-NC，商用前需要核对原始许可。原始代码和权重许可请以 [Woosh 官方仓库](https://github.com/SonyResearch/Woosh) 的说明为准。

这些音频是项目测试草稿，使用前请根据最终画面重新做响度、距离和时间同步调整。


