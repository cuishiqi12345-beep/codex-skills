# 模型与入口核验记录

核验日期：2026-09-06。这里是公开资料核验，不是用户账号实测。具体限制变化时刷新对应官方页面，不推定所有地区、套餐、API、网页一致。

| 家族 | 入口与核验依据 | 使用规则 |
|---|---|---|
| Seedance 2.0 | 国内即梦/豆包、海外Dreamina/Higgsfield及其他有授权的入口；本轮未逐个登录实测 | 保留2.0流程；按当前入口读取模式和限制，不继承2.5的新能力。 |
| Seedance 2.5 | [ByteDance Seed发布说明](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5)，2026-07-31；[Dreamina海外页面](https://dreamina.capcut.com/seedance/seedance-2-5) | 官方介绍了长片段、多模态、编辑、延长及白模。海外页面有4K描述；不能再把旧720p结论写成所有入口上限，也不能保证用户账号原生4K。 |
| 可灵 VIDEO 3.0 | [官方指南](https://kling.ai/quickstart/klingai-video-3-model-user-guide) | 标准VIDEO 3.0指南列3–15秒并区分多镜头开关；不能泛化为所有可灵模式的时长，更不能声称单次两分钟。Omni、Motion Control、Avatar另查各自说明。 |
| 可灵 IMAGE | [IMAGE 3.0](https://kling.ai/quickstart/klingai-image-3-model-user-guide)、[IMAGE 3.0 Omni](https://kling.ai/quickstart/klingai-image-3-omni-user-guide) | 图像参考、局部修改、系列图及电影预演分别按所选产品处理，不能与VIDEO参数混用。 |
| Wan3 | [阿里Model Studio官方Wan3指南](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/wan3-video-generation-guide) | 核对到Wan3.0的文生、首帧、首尾帧、参考、编辑及延长模式。官方API按地区分资源并要求Key；本包只整理提示词，不安装API执行器，不用其他Wan版本替代。 |
| ChatGPT / Codex | [OpenAI图像提示词指南](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide)、[Skills说明](https://learn.chatgpt.com/docs/build-skills) | 使用宿主实际暴露的图像工具。模型名称、分辨率、输入图数量不能由API文档直接推定为当前原生工具参数。 |

最小记录：model / version / surface / region / mode / duration / ratio / references / audio / verified_at / evidence / unresolved。未核验字段写“待当前入口确认”。该字段不是要求用户每次填表；已有会话证据直接复用。
