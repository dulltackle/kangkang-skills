---
name: init-zgnb-project
description: 在当前目录初始化采用「文档方案」的新项目。
argument-hint: "[项目名、一句话定位、技术栈]"
disable-model-invocation: true
---

# 初始化文档方案项目

目标目录默认是调用本 skill 时的当前工作目录，先用 `pwd` 确定；用户指定了其他路径时，以用户指定的为准。模板路径相对于本 skill 所在目录，其余路径相对于目标目录。

整个流程只创建下列文件和本地 Git 仓库。提交、安装依赖、连接或创建远端仓库，都等用户另行要求。

## 1. 检查目标目录

只读检查，目标目录必须符合以下一种情况：

- **不存在**：仅限用户指定的路径，写入时再创建。
- **为空**：`ls -A` 没有输出。
- **只含 `.git`**：`ls -A` 只输出 `.git`，且 `git rev-parse -q --verify HEAD` 失败，即还没有提交。

再从目标目录（不存在时，从最近的已有上级目录）运行 `git rev-parse --show-toplevel`。输出为空或就是目标目录时，才能继续；否则说明目标目录位于其他 Git 仓库内。

任何一项不符合，就列出发现的内容并停止，保持所有文件原样。

完成标准：目标目录的绝对路径已确定，并明确符合上述哪种情况。

## 2. 确认项目信息

需要以下三项。对话里已有的直接使用，只把缺少的合并成一次提问：

- **项目名**：使用小写英文和连字符，默认取目标目录名；目录名不符合格式时再问。项目名只写入文档，目录名保持不变。
- **一句话定位**
- **基础技术栈**

完成标准：三项都来自用户，或来自符合格式的目录名。

## 3. 写入文件

目录不存在时先创建；没有 `.git` 时运行 `git init -b main`。完整读取四份模板，按项目信息填写后写入：

- [AGENTS.template.md](templates/AGENTS.template.md) → `AGENTS.md`
- [README.template.md](templates/README.template.md) → `README.md`
- [ROADMAP.template.md](templates/ROADMAP.template.md) → `ROADMAP.md`
- [gitignore.template](templates/gitignore.template) → `.gitignore`，并按技术栈补上依赖目录和构建产物
- 新建空文件 `docs/.gitkeep`；子目录等有内容时再建

填写规则：

- 「文档与工作流」一节原样写入。
- 内容只来自用户提供的信息和当前目录的实际情况。
- 还没有的安装、运行或验证命令，以及尚未实现的功能，写「尚未建立」；已确定要做的功能写进 `ROADMAP.md` 的「待办」。命令写「尚未建立」时，去掉外面的代码块。
- 没有内容的可选列表项和章节直接删掉。保留可选章节时，去掉标题里的「（按需）」或「（公开项目按需）」。

完成标准：五个文件都已写入，模板中的每个占位符都已填写或随所在内容删除。

## 4. 自检

在目标目录运行：

```bash
rg -n '\{\{|\}\}' AGENTS.md README.md ROADMAP.md
git check-ignore .tmp/check .env
git check-ignore .env.example docs/.gitkeep
git status --short --untracked-files=all
d=$(pwd -P); h=$(cd "$HOME" && pwd -P); while :; do for f in CLAUDE.md CLAUDE.local.md .claude/CLAUDE.md; do p="${d%/}/$f"; [ -e "$p" ] && [ "$p" != "$h/.claude/CLAUDE.md" ] && echo "$p"; done; [ "$d" = / ] && break; d=$(dirname "$d"); done
```

预期结果依次为：

1. 没有输出，说明占位符已全部处理。
2. 输出 `.tmp/check` 和 `.env`，说明两者会被忽略。
3. 没有输出，说明这两个文件不会被忽略。
4. 只列出上述五个文件，且都是未跟踪状态。
5. 没有输出。有输出时，说明 Claude Code 默认会读取列出的文件，而不读取 `AGENTS.md`；只报告路径，由用户决定如何处理。

前三条命令没有匹配时会返回 1，这是正常结果；按输出判断是否通过。再逐个确认三份文档里的相对链接都指向已有文件。

第 1 至 4 项或链接检查失败时，修复后重新运行。都通过后，用本机时间（`date '+%Y-%m-%d %H:%M'`）更新 `ROADMAP.md`：

- 「最近完成」：记录项目初始化。
- 「最近验证」：记录检查对象、方式、结果和限制，包括第 5 项的发现。

最后重新运行第 1 项。

完成标准：第 1 至 4 项和链接检查全部通过，第 5 项的结果已告知用户，检查结果已写入 `ROADMAP.md`。

## 5. 汇报

说明目标目录、已创建的文件、自检结果、写了「尚未建立」的内容，并说明尚未提交。
