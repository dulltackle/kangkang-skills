# {{PROJECT_NAME}} 项目规范

## 项目定位与核心功能

{{ONE_SENTENCE_POSITIONING_AND_STACK}}

- {{CORE_CAPABILITY_1}}
- {{CORE_CAPABILITY_2}}

## 核心目录结构

```text
{{PROJECT_NAME}}/
├── {{CORE_DIR_1}}/        # {{RESPONSIBILITY_1}}
│   └── {{KEY_SUBDIR}}/    # {{SUB_RESPONSIBILITY}}
├── {{CORE_DIR_2}}/        # {{RESPONSIBILITY_2}}
├── docs/                  # 现行产品与架构文档
└── workflows/             # 项目专属 AI 流程规则（按需创建）
```

## 核心工作流（按需）

```text
[1] {{STAGE_1}}（{{BRIEF_1}}）  ->  workflows/{{STAGE_1_DOC}}.md
 |
 v
[2] {{STAGE_2}}（{{BRIEF_2}}）  ->  workflows/{{STAGE_2_DOC}}.md
 |
 v
[3] {{STAGE_3}}（{{BRIEF_3}}）  ->  workflows/{{STAGE_3_DOC}}.md
```

## 文档与工作流

### 文档职责

- `AGENTS.md`：只写长期稳定的项目定位、顶层目录职责、约定、命令和红线；不抄文件级目录树，不重复全局规则。修改前必须先经用户确认。
- `README.md`：面向人的功能说明和用法，只写当前真实可用的内容，按需读取。
- `ROADMAP.md`：记录进度、待办、验证结果和关键决策。查进度或历史决策、接手跨阶段任务、更新进度前先读。
- `docs/`：存放现行正式文档，按需拆分 `product/`、`architecture/`、`guides/`，不预建空子目录。
- `docs/plans/`：存放阶段方案，文件名为 `YYYY-MM-DD-<slug>.md`，顶部标注状态。落地后把结论写入现行文档，原稿移入 `docs/archive/`。
- `docs/archive/`：只存需要保留的旧文档，默认不作为现行依据。
- `workflows/`：存放项目专属 AI 流程，单个文件也放这里；有多个文件时，以 `workflows/README.md` 为总入口。在本文件中注明入口。跨项目通用的流程做成 skill。

### 文档更新

- 仅在提交前或阶段收尾、且有实质变化时，按需更新 `README.md` 和 `ROADMAP.md`，无需逐次确认。更新文档不代表获准提交。
- `ROADMAP.md` 仅在状态变化、完成验证或作出正式决策后更新。同一事项只保留一个当前状态，验证通过后才能移入「最近完成」；待办和历史「下一步」不构成执行授权。
- 「最近完成」和「最近验证」按时间倒序各保留最多 20 条，以本机时间 `YYYY-MM-DD HH:MM` 开头，写明对象、方式、结果和限制；不链接 `.tmp/`，超出的条目不另建归档。
- 「关键决策」每条写明日期、结论和理由，不限条数；内容较长时放入 `docs/architecture/`，这里只留链接。

### 临时文件与交接

- AI 执行过程产生的临时文件放在 `.tmp/<task-slug>/`，交接文件放在 `.tmp/handoffs/`；`.tmp/` 不提交到 Git，正式项目不得依赖其中的内容。
- 任务完成后，只清理本次新建、且没有混入其他内容的任务临时目录；保留交接文件，不清空整个 `.tmp/`。
- 长任务进入新阶段或上下文明显变重时，主动提议写交接文件并开启新会话。交接文件写明目标、已验证的决策、精确路径和下一步；长期有效的结论写入正式文档。

## 约定与注意事项

- 工具与风格：{{PACKAGE_MANAGER_OR_NON_OBVIOUS_CONVENTIONS}}
- 标杆与禁区：{{CANONICAL_REFERENCE_FILES_OR_GENERATED_DIRS_DO_NOT_EDIT}}
- 常见雷区：{{RECURRING_GOTCHAS}}

## 项目红线

- {{PROJECT_SPECIFIC_RED_LINES}}

## 常用命令与验证

安装与开发启动：

```bash
{{INSTALL_AND_DEV_COMMANDS}}
```

日常局部改动（定向快验）：

```bash
{{FAST_TARGETED_VALIDATION_COMMAND}}
```

跨模块核心改动或发布前（全量校验）：

```bash
{{FULL_VALIDATION_COMMAND}}
```
