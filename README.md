# taleb-incerto · 塔勒布不确定性五部曲 Skill

纳西姆·尼古拉斯·塔勒布 (Nassim Nicholas Taleb) **Incerto 系列全套知识库**，适用于 Claude Code 等 AI 编程助手。

## 涵盖内容

| 书名 | 章节数 |
|------|--------|
| 《随机漫步的傻瓜》Fooled by Randomness | 14 章 |
| 《黑天鹅》The Black Swan | 21 章 |
| 《随机生存的智慧》The Bed of Procrustes | 格言集 |
| 《反脆弱》Antifragile | 27 章 |
| 《非对称风险》Skin in the Game | 22 章 |

**总计 84 个章节文件 + 4 个核心索引文件。**

## 安装

```bash
# 复制到 Claude Code skills 目录
cp -r taleb-incerto ~/.claude/skills/

# 重启 Claude Code 会话即可
```

## 使用

触发词：`塔勒布`、`黑天鹅`、`反脆弱`、`杠铃策略`、`叙述谬误`、`极端斯坦`、`风险共担` 等。

```
# 直接提问
塔勒布怎么说杠铃策略？

# 指定章节
反脆弱第11章讲了什么？

# 套用框架分析现实问题
用极端斯坦/平均斯坦的视角看我现在的工作

# 跨书对比
黑天鹅里的叙述谬误和随机漫步里的幸存者偏差有什么关系？
```

## 结构

```
taleb-incerto/
├── SKILL.md           # 入口：Incerto 概念地图 + 完整章节/主题索引
├── cheatsheet.md      # 决策速查：规则、矩阵、阈值、气味侦测
├── patterns.md        # 22个可操作模式
├── glossary.md        # 55个核心术语
└── chapters/          # 84个章节摘要（按需加载）
    ├── folr-*         # 随机漫步的傻瓜
    ├── bs-*           # 黑天鹅
    ├── procrustes-*   # 随机生存的智慧
    ├── antifragile-*  # 反脆弱
    └── sIg-*          # 非对称风险
```

## 生成方式

使用 [book-to-skill](https://github.com/virgiliojr94/book-to-skill) 从 EPUB 电子书提取生成。
