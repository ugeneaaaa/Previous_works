# Earth Online · 创建你的角色

**你是怎样的玩家？** 打开一段对话，让 AI 用开放世界 RPG 的语言，把八字、星盘和 MBTI 讲成一张你能看懂、也能纠正的个人角色卡。

## 开始游戏

**普通聊天模型**　打开 [SKILL.md 纯文本](https://raw.githubusercontent.com/ugeneaaaa/Previous_works/main/skills/earth-online/SKILL.md)，把全文复制到新对话里，末尾加一句「请按以上指令开始游戏」。无需预先准备一大段提示词。

**Codex**　把这句话发给支持从 GitHub 安装 Skill 的 Codex。

```text
请安装 https://github.com/ugeneaaaa/Previous_works/tree/main/skills/earth-online 里的 Skill。
```

也可以[下载 ZIP](https://github.com/ugeneaaaa/Previous_works/archive/refs/heads/main.zip)，解压后把 `skills/earth-online` 整个文件夹放进 `~/.agents/skills/`。安装后开一个新对话，输入 `$earth-online`。

## 一局怎么玩

1. **先建角色。** AI 主动问出生日期、出生时的当地时间、出生城市和 MBTI，然后等你回答。不知道的可以跳过，也可以用已有的四柱和星盘落点代替出生资料。
2. **看懂自己。** AI 先单独解读你的角色。你擅长什么？单刷和组队有什么不同？同一项天赋在什么场合会让你吃亏？看完可以告诉它哪里没说准。
3. **再选赛季。** 想看版本时再说「明年呢」或「看今年的事业副本」。AI 会用刚才的角色讲变化、代价和可选任务。只想了解自己，停在角色卡就好。

比如一位虚构玩家说「每次组队，我都习惯先去探路」。角色卡可能会这样写：

> **侦察兵 · 先手探路**
> 队友还在挑路，你已经试完两条近道。麻烦在于，他们看见你往前冲，以为已经开打了。下次出发前说句「我先探路，等大家到齐再打」，看看队友能不能跟上你的节奏。

这套 Skill 提供对话流程和解读方法，不含排盘引擎。能否核算精确落点取决于模型可用的工具。传统象征适合用来讨论自己的选择，不能保证预测结果。请在私下对话中提供必要资料，别把个人信息发进公开 Issue。
