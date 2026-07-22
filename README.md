# Humanizer-zh

去除中文文本中的 AI 生成痕迹（"AI 味"），让文字读起来像真人写的。

## 这是什么

一个 LLM Agent Skill，教会模型识别并消除中文 AI 生成文本的典型特征——翻译腔、公文腔、模板套话、夸大宣传等——并按文体分别处理，确保改写后语体不跑偏。

## 解决什么问题

AI 写出来的中文有明显的"机器味"：

- **翻译腔/欧化中文**："的"字泛滥、"被"字滥用、"进行了+名词"、长定语堆叠
- **公文腔/新八股**：赋能、抓手、闭环、深度融合……删掉一半名词意思不变
- **模板套话**："值得注意的是""综上所述""在当今社会""随着……的不断发展"
- **跨语言通用模式**：夸大意义、模糊归因、三段式排比、谄媚语气、空洞结尾

这些特征在 ChatGPT/Claude 生成的中文文本中普遍存在。本 Skill 提供了一套系统性的诊断和改写方法。

## 核心特性

### 四种文体路线，各走各的路

| 文体 | 改法 |
|---|---|
| 博客/随笔/公众号 | 删套话 + 注入观点和个人色彩 |
| 新闻/资讯 | 删填充，保留事实，不注入观点 |
| 公文/报告/通知 | 保留规范句式，只删空洞套话，不被口语化 |
| 正式评论/专栏/深度文章 | 删模板，保留论证力度 |

**每种文体有自己的清除项、保留项和禁区。** 公文不会被口语化，新闻不会被注入立场。

### 两种使用模式

- **改写模式**：判定文体 → 诊断 → 重写 → 保真校验 → 自检评分
- **审查模式**：不改写，只做体检，输出问题定位和严重度评级

### 三条红线

1. 引号内的原话不得改写——要么原样保留，要么去掉引号转述
2. 套话要删，但套话里裹着的事实要留
3. 不添加原文没有的评价和论点

## 目录结构

```
humanizer-zh/
├── SKILL.md                          # Skill 主文件
├── README.md                         # 本文件
└── references/
    ├── ai-patterns.md                # 完整 AI 模式库（含改写前后对照）
    ├── review-checklist.md           # 审查模式检查清单
    └── registers/                    # 文体细则
        ├── blog.md                   # 博客/随笔/公众号
        ├── news.md                   # 新闻/资讯
        ├── gongwen.md                # 公文/报告/通知
        └── essay.md                  # 正式评论/专栏/深度文章
```

## 知识来源

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)（WikiProject AI Cleanup 维护，跨语言通用模式来源）
- 余光中《论的的不休》《怎样改进英式中文》
- 思果《翻译研究》（中文欧化/翻译腔部分的经典研究）

在这套知识基础上，结合中文 AI 文本的实际表现做了本土化扩展和多文体框架。

## 安装

本 Skill 适用于支持 Agent Skills 的 LLM 客户端。

### Claude Code

将仓库克隆到 `.claude/skills/` 目录下：

```bash
git clone https://github.com/ksufer/humanizer-zh-skill.git ~/.claude/skills/humanizer-zh
```

### OpenCode

将仓库克隆到 `.agents/skills/` 目录下：

```bash
git clone https://github.com/ksufer/humanizer-zh-skill.git ~/.agents/skills/humanizer-zh
```

### 其他平台

将整个目录放到对应平台的 skills 目录中即可。Skill 通过 `SKILL.md` 中的元数据自动注册。

## 使用方式

安装后，在对话中直接提出需求即可触发：

- "帮我把这段话去一下 AI 味"
- "降一下这段的 AI 率，保持新闻语体"
- "帮我检查这段有没有翻译腔"
- "这段公文太八股了，帮我删掉套话但别改格式"

Skill 会自动判定文体、执行对应处理流程。

## License

MIT
