# babeldoc-trans

PDF 论文自动翻译技能，基于 [BabelDOC](https://github.com/funstory-ai/BabelDOC) 引擎。

## 功能

- 支持 arxiv URL / arxiv ID / 本地 PDF 作为输入
- 智能版式分析，保留原始排版（图表、公式、图片位置不变）
- 公式保护，不破坏数学公式
- 自动提取论文标题并翻译为中文作为文件名（`{中文标题}.pdf`）
- 渲染后默认对参考文献区做悬挂缩进重排（`--reflow` 默认开），成品即主交付
- 可选双语对照输出（`--dual`，默认关，一般只要一个单语成品即可）
- 四位一体翻译质量方法论：术语一致性引擎（译前建术语表强制套用）+ 形态冻结 + 数据保真（去幻觉）+ 学术文体与回译（去 AI 味），详见 `references/` 下各方法论文档（`babeldoc_翻译守则.md` 总纲，配套 `translation-rules.md` / `glossary-template.md` / `academic-format-cheatsheet.md` / `academic-style-guide.md` / `faq.md`）
- 内置专业学术译者立场与学术文体规范（`references/academic-style-guide.md`），以"中文写作水准"为首要目标，显著降低翻译腔、贴近"学者愿意直接引用的中文文本"
- 附可累积的故障案例库（`references/故障案例与恢复.md`），遇到"想不通为什么"的流水线异常可快速对照根因与恢复流程
- 渲染成功后**不自动清理** work 工作目录；任务完成后会提示用户该中间产物文件夹可手动删除（不直接代删）
- **免密钥（keyless）：不在本机配置任何翻译 API 密钥**——不用申请、不用填环境变量、不用装 openai SDK。翻译调用由**宿主智能体**发起：译文由运行本技能的智能体（如 WorkBuddy）用它自身的模型通道完成（智能体软件内部的 API，或该软件内置、代转官方的 API），密钥与计费都在宿主侧，本技能与 BabelDOC 只做本地版面处理

## 免密钥的工作方式

真实的调用关系有三层：

- **本技能与 BabelDOC：零翻译请求。** 不读取 `BABELDOC_API_KEY`，不初始化 OpenAI 客户端
  （`offline_translator.py` 刻意跳过 `BaseTranslator.__init__`，避免其建立客户端与缓存连接），
  版面解析与渲染全部在本地完成。
- **翻译这一步：由宿主智能体发起。** 调用落在智能体软件那一侧——它内部的模型 API，或像 WorkBuddy
  这样内置、代转官方 API 的通道。密钥与计费都在宿主里，与本机环境变量无关。
- **用户侧因此零配置**：不用自备密钥、不用配环境变量、不必单独为翻译 API 付费。

BabelDOC 在此流程中只负责两件事：

1. **版面解析 + 文本抽取**（阶段 1，collect）
2. **把译文注回版面 + 中文重排渲染**（阶段 3，render）

中间由 **Agent** 在对话里完成真正的翻译（阶段 2），译文以 `k`（内容哈希）键写入
`translations.jsonl`，脚本据此注入 babeldoc 渲染管线。

> **前提条件**：宿主智能体必须有可用的模型通道，否则本技能无法完成翻译。

## 安装

```bash
# 1. 复制本文件夹到任意 Agent 的技能目录，例如：
cp -r babeldoc-trans/ ~/.codebuddy/skills/babeldoc-trans/
#   或
cp -r babeldoc-trans/ ~/.claude/skills/babeldoc-trans/

# 2. 安装依赖（仅本地包：babeldoc / pymupdf / opencv 等，无需 openai）
bash ~/.codebuddy/skills/babeldoc-trans/scripts/setup.sh
```

> **不需要任何翻译 API 密钥**，也不需要设置 `BABELDOC_API_KEY`——翻译由宿主智能体完成。
> 注意：首次 `setup.sh` 仍需联网下载依赖与静态资源（CJK 字体、版面模型）。

## 快速开始

在对话中发送 arxiv 链接或 PDF 文件路径即可触发；或手动调用：

```bash
python ~/.codebuddy/skills/babeldoc-trans/scripts/translate.py "<输入>" --output-dir "<输出目录>" --collect-only
# 阶段 2：Agent 翻译 work/.../pending.jsonl → translations.jsonl
python ~/.codebuddy/skills/babeldoc-trans/scripts/translate.py "<输入>" --output-dir "<输出目录>"
```

完整流程见 `SKILL.md`，阶段 2 的翻译守则见 `references/babeldoc_翻译守则.md`。

## 依赖

- Python 3.10+
- babeldoc
- onnxruntime（ONNX 推理后端，babeldoc 的依赖，安装 babeldoc 时自动装入。默认安装 CPU 版；询问机主是否换成安装 GPU 版（onnxruntime-gpu）；需要确认 onnxruntime-gpu 与机内 NVIDIA 驱动版本匹配、并先卸载 CPU 版 onnxruntime，稍麻烦，虽运行更快，但更适合有基础的用户，没有基础的用户建议直接按照默认流程安装 CPU 版）
- pymupdf
- opencv-python-headless
- （无需 openai SDK / 无需在本机配置任何翻译 API 密钥；翻译由宿主智能体完成）

## 文件结构

```
babeldoc-trans/
├── SKILL.md                     # AI 触发指令与三阶段流程
├── README.md                    # 本文件
├── references/
│   ├── babeldoc_翻译守则.md        # 阶段 2 必读：版面保全翻译规则 + 四支柱质量方法论
│   ├── translation-rules.md        # 翻译质量四支柱方法论详述（术语/形态/数据/文体）
│   ├── glossary-template.md        # 术语表模板：译前建表、强制套用、译后汇报
│   ├── academic-format-cheatsheet.md  # 公式/符号/引用语法形态冻结速查
│   ├── academic-style-guide.md    # 学术文体落地模板：译者身份与立场 + 句式/时态/术语参考/翻译陷阱/质量清单
│   ├── faq.md                      # 高频问答与反模式（含数据保真、去 AI 味）
│   ├── 故障案例与恢复.md          # 可累积的故障案例库：异常现象、根因与恢复流程
│   └── usage_guide.md              # 完整参数、中间文件格式、故障排查
└── scripts/
    ├── setup.sh                 # 安装本地依赖
    ├── translate.py             # 三阶段执行脚本
    ├── offline_translator.py    # babeldoc 自定义翻译器（查表注入）
    ├── reflow_references.py     # 参考文献悬挂缩进重排（--reflow 调用）
    └── layout_rules.py          # 图/表/公式透传判定规则
```

## 与原版（上游）的区别

本技能修改自 [babeldoc-trans](https://github.com/kaixindelele/wechat_agent_bridge_skills/tree/main/babeldoc-trans)。原版为「自备密钥直连翻译 API」模式（必须自己申请并填写 `BABELDOC_API_KEY`、依赖 `openai`、翻译由外部 LLM API 完成、费用记在自己账号上）；本版在此基础上做了如下修改与优化：

| | 原版 | 本修改版 |
|---|---|---|
| 翻译方式 | 外部 LLM API：用户自备 `BABELDOC_API_KEY` 写入环境变量，babeldoc 直连 API、按量计费 | **免密钥**：翻译由宿主智能体的模型通道完成（其内部 API，或内置/代转官方 API），本技能不发起翻译请求 |
| 密钥所在位置 | 用户本机环境变量 | 宿主智能体内部（用户侧零配置） |
| `openai` 依赖 | 必须 | 已移除 |
| 翻译质量约束 | 仅一份 `usage_guide.md` | 四位一体质量方法论 + 多份学术文体参考文档 |
| `references/` 文档数 | 1 份 | 8 份 |

核心修改：

1. **免密钥：不再需要用户自备翻译 API 密钥（最大架构变化）**：移除 `openai` 依赖与 `BABELDOC_API_KEY` 必填项，`--api-key/--api-base/--model/--qps` 一并废弃；流水线改为「智能体在环直译」（`--collect-only` 解析 → 读 `pending.jsonl` 直译 → `--merge` → 渲染）。调用方从本技能换成了宿主智能体：翻译请求由智能体软件发起（其内部 API，或内置、代转官方 API 的通道），密钥与计费都留在宿主侧，因此用户电脑上不需要任何配置。
2. **翻译质量方法论（最大优化点）**：引入「术语一致性引擎 + 形态冻结 + 数据保真（去幻觉）+ 学术文体与回译（去 AI 味）」四位一体方法论，集中在 `babeldoc_翻译守则.md`（总纲）与 `academic-style-guide.md`（落地模板）。
3. **内置「专业学术译者」身份与学术文体规范**：`academic-style-guide.md` 开篇即「译者身份与立场」，把目标锚定在"中文写作水准"而非"逐词对应"；含话题与主语即时性、动词驱动（介词框架警示）、主语后置与跨句指代、译后质量清单等。
4. **中间产物管理更可控**：所有中间 / 最终产物只出现在用户指定 PDF 同目录；`work/` 收进源目录；渲染后不自动清理，由用户自行删除。
5. **新增可累积的故障案例库**：`故障案例与恢复.md` 记录实际异常现象、根因与恢复流程，并预留案例模板；SKILL.md / usage_guide.md 增加通用指向。
6. **依赖与运行说明修正**：补列 `onnxruntime`（babeldoc 推理后端依赖，随 babeldoc 自动安装，默认 CPU 版、可换 GPU 版 onnxruntime-gpu）；删除 `openai`。

## 其他借鉴仓库

除上游 `babeldoc-trans` 外，本技能还融合了以下仓库的提示词与方法论——均已消化整合进统一的学术文体与翻译质量体系，而非简单堆叠文件：

- [xindaya-translator](https://github.com/rongxinzy/RongxinAI/tree/main/SKILLs/xindaya-translator) — 学术英→中句式与文体参考，用于 `academic-style-guide.md` 的句式模板与文体规范
- [translate-polisher](https://github.com/rookie-ricardo/erduo-skills/tree/main/skills/translate-polisher) — 翻译腔诊断与润色要点，用于去 AI 味与译后质量清单
- [paper-translation](https://github.com/Thoryn-Y/skills-warehouse/tree/main/paper-translation) — 中文流畅度与可读性优化（同在本仓库中，由作者本人创作）
- [学术论文翻译师（中文版）](https://skillhub.cn/skills/chenlin-academic-paper-translator-zh) — 术语一致性引擎 + 形态冻结 + 数据保真 + 学术文体与回译的四支柱方法论内核（提炼自 PDFMathTranslate，经 credible-writer / humanizer-zh 写作哲学重构）；本技能的翻译质量总纲 `babeldoc_翻译守则.md` 即源于此
