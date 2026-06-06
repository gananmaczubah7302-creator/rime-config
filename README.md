# Rime 输入法配置

个人 Rime（小狼毫/Weasel）输入法配置仓库。

## 简介

本仓库包含我在 Windows 上使用的 [Rime](https://rime.im/) 输入法的全部自定义配置。输入方案以**朙月拼音（Luna Pinyin）**为主，配合 [Rime ICE](https://github.com/iDvel/rime-ice) 增强方案。

## 词典来源

自定义词典数据来自多个渠道：

- **搜狗细胞词库提取** — 从搜狗输入法词库中提取的高质量词条
- **个人知识库** — 日常积累的专业术语、人名、地名等
- **maomiTFT** — 来自 maomiTFT 项目的补充词条

## 主要文件

| 文件 | 说明 |
|------|------|
| `default.custom.yaml` | 全局默认配置（方案列表、切换快捷键等） |
| `luna_pinyin.custom.yaml` | 朙月拼音方案自定义配置 |
| `luna_pinyin.custom_dict.dict.yaml` | 自定义词典（合并多来源词条） |
| `custom_phrase.txt` | 用户自定义短语 |
| `weasel.custom.yaml` | 小狼毫（Weasel）前端外观配置 |
| `rime.lua` | Lua 脚本扩展（日期、计算器等） |
| `rime_ice.schema.yaml` | Rime ICE 输入方案 |
| `melt_eng.schema.yaml` | 英文混合输入方案 |
| `lua/` | Lua 脚本集合（自动纠错、中英混输等） |
| `cn_dicts/` | 中文词典文件 |
| `en_dicts/` | 英文词典文件 |

## 使用方法

1. 安装 [小狼毫（Weasel）](https://rime.im/download/)
2. 将本仓库中的配置文件复制到 Rime 用户目录：
   - Windows: `%APPDATA%\Rime\`
3. 重新部署（右键任务栏图标 → 重新部署）

## 注意事项

- `build/` 目录和 `*.userdb/` 目录已通过 `.gitignore` 排除
- `installation.yaml` 和 `user.yaml` 包含设备特定信息，已包含但可能需要根据实际环境调整
