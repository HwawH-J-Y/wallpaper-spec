# Wallpaper Spec / 壁纸规范

Bilingual wallpaper production skill, v3.3. / 双语壁纸规范技能 v3.3。

- [English skill](SKILL.md)
- [中文规范](SKILL.zh-CN.md)
- Five device wallpapers + three showcases; portrait iPad lock screen, paired phones and WeChat Moments.
- 5 张设备壁纸 + 3 张展示图，依次为 iPad 竖屏锁屏、手机双屏和朋友圈封面。
- Native-resolution provenance, aspect-preserving upscaling, quality acceptance, and Gaussian-blurred showcase backgrounds.

## Install / 安装

Clone this repository into your agent’s skills directory as `wallpaper-spec`, or download and extract the ZIP. For Codex’s default user skills location:

```sh
git clone https://github.com/HwawH-J-Y/wallpaper-spec.git ~/.codex/skills/wallpaper-spec
```

Use the command only if that destination does not already exist. Restart or refresh your agent’s skill discovery if needed.

首次安装时执行上述命令；目录已存在时不要覆盖。必要时重启或刷新技能列表。

## Invoke / 调用

“Use $wallpaper-spec to create a complete wallpaper set with [theme/style].”

“使用 $wallpaper-spec，生成一套 [主题/风格] 壁纸。”

For assistants without skill installation, provide the GitHub SKILL.md link and ask them to read and follow it. Availability of image-generation and processing tools depends on that environment.

不支持安装 Skill 的工具可直接提供 SKILL.md 链接并要求读取遵循；实际生图和处理能力取决于使用环境。

Reference screenshots are layout examples only. Ignore screenshot borders, viewer controls, branding, and the old white backgrounds; use the Gaussian backgrounds required by the skill.
