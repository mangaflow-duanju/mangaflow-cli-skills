# MangaFlow CLI Skill

这套 Skill 帮助 Codex 使用已安装的 MangaFlow CLI 操作画布、剧集和成片中心。使用前，你需要已有账号并获得对应工作区的访问权限。

## 安装

1. 通过 MangaFlow 管理员提供的授权渠道获取并安装 CLI。在终端运行 `mangaflow --version`，确认命令可用。
2. 用支持 `gh skill` 的 GitHub CLI 安装本仓库的 Skill。
3. 在 Codex 中使用 `$mangaflow-cli`。按需运行 `mangaflow login web`，然后用 `mangaflow capabilities` 查看当前服务支持的操作。

```bash
gh skill install JamieRuner/mangaflow-cli-skills mangaflow-cli@v1.29.0 --agent codex --scope project
```

Skill 版本为 1.29，配套的 CLI 版本为 0.1.43。可用功能取决于当前账号权限和服务端能力。

参阅 [Skill 指南](skills/mangaflow-cli/SKILL.md) 和 [更新记录](skills/mangaflow-cli/CHANGELOG.md)。
