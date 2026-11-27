# Ambitious

这个方法来自 Felix Rieseberg 的文章 [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)。

这个 skill 让 agent 通过逐问逐答理解你的任务，再按你选择的 Altitude、Depth 或 Range 重新审视它。任务尚未开始时，你会得到一份可直接使用的新提示词；任务已有进展或初稿时，你会先得到下一步计划，确认后 agent 直接实施。

## 用法

在支持自定义 skill 的 agent 中主动调用，并在 skill 名后指定方向：

- `$ambitious Altitude`：追问交付背后的目标，必要时提出更合适的交付形式。
- `$ambitious Depth`：用领域顶尖从业者的原始材料、方法和独立验证，把同一件事做深。
- `$ambitious Range`：把交付物还原为动作，跨领域组队，借用其他领域的做法。

省略方向时，agent 会先请你选择三种方向之一。这个 skill 仅供主动调用，agent 不会自行启用。

## 安装

将本目录放到 agent 的 skills 目录。以 Codex 为例：

```bash
ln -s /path/to/ambitious ~/.codex/skills/ambitious
```
