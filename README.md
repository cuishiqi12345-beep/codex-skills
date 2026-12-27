# Codex Skills

一组可供 Codex 使用的可复用技能。仓库正在整理，当前公开内容并非本机全部技能的完整备份。

## 已收录

[seedance-production-prompter](seedance-production-prompter/)：面向 Seedance 2.0/2.5 短剧单镜头提示词，将主体、动作、空间、镜头、灯光和声音组织为可执行描述。目录包含技能指令、参考资料及来源说明。

## 下载与安装

在本页选择 Code → Download ZIP，解压后，将完整的 `seedance-production-prompter` 文件夹复制到个人技能目录 `~/.agents/skills/`。Windows 用户可放到 `%USERPROFILE%\.agents\skills\`，保持文件夹内的 `SKILL.md`、`references` 等结构不变。也可放在项目根目录的 `.agents/skills/` 中，仅供该项目使用。

Codex 会扫描这些目录；如果技能未出现，重启 Codex。Codex CLI 或 IDE 中可用 `/skills` 或输入 `$seedance-production-prompter` 明确选择技能。具体界面请参考 [官方技能文档](https://learn.chatgpt.com/docs/build-skills)。

## 使用示例

选择该技能后，说明人物、场景、动作、镜头、氛围和目标时长，例如：“使用 seedance-production-prompter，为雨夜街头的短剧写一个单镜头提示词。”检查生成的提示词并按实际模型和素材要求调整。

## 范围与来源

这是指令与模板，不包含视频生成模型，也不保证第三方接口或生成效果。该适配版已进行文本和结构检查，尚未在生成视频中验证。来源、适配范围与许可见 [ATTRIBUTION.md](seedance-production-prompter/ATTRIBUTION.md) 和 [许可证目录](seedance-production-prompter/licenses/)；使用或再分发时请保留相应版权与许可说明。
