# 研究生学习与论文写作

> 记录研究生阶段的学习过程、文献阅读、实验记录与毕业论文写作。

## 研究生学习笔记

- [Transformer 原理学习笔记](notes/transformer/README.md)
- [查看学习笔记目录](notes/README.md)

## 📁 目录结构

| 目录 | 用途 |
|------|------|
| `courses/` | 课程学习笔记（建议按 `课程名/` 分子目录） |
| `papers/` | 文献阅读笔记（每篇论文一个 `.md`，命名建议 `年份-作者-关键词.md`） |
| `experiments/` | 实验记录、实验代码与结果 |
| `thesis/` | 毕业论文源文件（LaTeX / Word） |
| `weekly/` | 周报与阶段性进度总结（`2026W38.md` 格式命名） |
| `assets/` | 图片、数据等资源文件 |
| `templates/` | 文献笔记模板、周报模板 |

## 🚀 快速开始

```bash
# 新建一篇文献笔记（从模板复制）
cp templates/paper-note-template.md papers/2026-deepmind-alpha.md

# 写周报
cp templates/weekly-report-template.md weekly/2026W39.md

# 提交同步
git add . && git commit -m "..." && git push
```

## 💡 使用建议

1. **小步提交**：每天/每个工作块结束就 commit + push，云端的备份才是真备份
2. **笔记用 Markdown**：纯文本可 diff、可搜索、永不过时
3. **大文件**：数据集、模型权重不要进 git（见 `.gitignore`），需要的话用网盘并在 README 里记链接
4. **论文写作**：建议用 LaTeX（版本控制友好）或 Word + 每日提交
