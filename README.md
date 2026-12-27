# Humanizer-zh

用中文审稿、润色和改写非虚构文章。保留作者的意思、事实、引语和文体，处理影响理解的翻译腔、重复解释、模板套话和宣传用语。

## 使用示例

- “帮我看看这篇新闻有没有 AI 味。只指出问题，先别改。”
- “给这篇随笔去掉翻译腔，保留我的语气，只给正文。”
- “润色这份通知，只改第二条，其他地方连标点和换行都保留。”
- “交稿前复核这份方案，把建议、预期效果和已经测到的结果分清楚。”
- “先审再改这篇评论，说明哪些地方容易让读者误解。”

审稿时按影响给出原文位置、问题和建议。改稿时默认只交成稿，已经合适的部分原样保留。需要改动说明或对照稿时，可在请求中说明。技能只评估文字表达，不鉴定作者身份或计算 AI 生成概率。

## 文体和资料

从 [SKILL.md](SKILL.md) 进入，按用途选读细则。

| 文体 | 核对重点 |
|---|---|
| [博客、随笔、个人文章](references/registers/blog.md) | 原有语气、体验、用词和有意的重复 |
| [新闻、资讯](references/registers/news.md) | 引语、来源、时间、数量和事件进度 |
| [公文、报告、通知、纪要](references/registers/gongwen.md) | 格式、依据、分工、要求、期限和例外 |
| [评论、专栏、深度分析](references/registers/essay.md) | 论点、证据、推理和判断的适用范围 |
| [方案、技术文档、操作说明](references/registers/technical.md) | 实测与预期、命令和参数、操作条件与失败处理 |

[审稿清单](references/review-checklist.md)说明如何定位问题、判断影响。[常见写法与例句](references/ai-patterns.md)列出 44 类值得回读的写法。词频和句长只用于发现可能需要修改的地方。

## 示例

原稿写“据项目组初步估计，首批预计有约 30 家门店参加试点”。可简化为“据项目组初步估计，首批约有 30 家门店将参加试点”。改稿保留了估计的来源、数量范围和时间状态。改成“30 家门店已开始试点”就改变了原意。

## 参考

- [blader/humanizer](https://github.com/blader/humanizer) 和 [Wikipedia 的 Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- 余光中《论的的不休》《怎样改进英式中文》
- 思果《翻译研究》

## 安装

支持 Agent Skills 的客户端可以加载这个技能。下面的命令安装仓库中已发布的版本。使用本地版本时，复制整个技能目录。

### Claude Code

在 `.claude/skills/` 下安装。

```bash
git clone https://github.com/ksufer/humanizer-zh-skill.git ~/.claude/skills/humanizer-zh
```

### OpenCode

在 `.agents/skills/` 下安装。

```bash
git clone https://github.com/ksufer/humanizer-zh-skill.git ~/.agents/skills/humanizer-zh
```

### 其他平台

将整个目录放入客户端的技能目录，按客户端要求重新加载。

## License

MIT
