# 中国科学技术大学《计算机导论》结课作业
**USTC Introduction to Computer Science — Final Course Report**

* **课程名称**：计算机导论（主讲：孙广中 教授）
* **论文题目**：《从“算得快”到“算得妙”与“算得爽”——基于计算思维看大模型时代的算力瓶颈与系统破局》

## 目录结构

```text
ustc-intro-to-cs-project/
├── paper/
│   ├── outline.md   # 论文详细结构提纲
│   ├── main.tex     # XeLaTeX 论文源码（含 TikZ 架构图与三线表）
│   └── main.pdf     # 编译生成的最终 6 页 PDF
└── README.md        # 仓库说明
```

## 编译方式

进入 `paper` 目录运行两次 `xelatex`（确保图表与文献交叉引用正确生成）：

```powershell
cd paper
xelatex main.tex
xelatex main.tex
```

## 进度规划

- [x] 确定结课论文选题与详细提纲（`paper/outline.md`）
- [x] 撰写完整中文 LaTeX 论文（`paper/main.tex`）
- [x] 绘制存储层次 TikZ 示意图与计算思维映射三线表
- [x] 添加参考文献与 AI 工具辅助完成情况说明
- [x] 编译生成不超过 6 页的最终版 PDF（`paper/main.pdf`）
