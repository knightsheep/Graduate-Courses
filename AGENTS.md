# Graduate-Courses 课程资料维护指南

本指南适用于仓库根目录及所有课程子目录。整理资料时保留原题的题意、符号、数值、选项和表格空白。原稿疑似有误时单独注明，避免在排版修复中改动题目。

## GitHub 公式排版

行内公式用 `$...$`，独立公式和多行方程组用标记为 `math` 的围栏代码块。行内公式的分隔空格写在美元符号外侧。中文逗号、左括号与下一个公式之间留一个半角空格，尤其要检查同一句中的第二个及后续公式。

| 已遇到的问题 | 会出错的写法 | 本仓库已验证的写法 |
| --- | --- | --- |
| GitHub 提示 `The following macros are not allowed: operatorname` | `$\operatorname{cond}(A)$` | `$\mathrm{cond}(A)$` |
| 中文括号内直接显示公式源码 | `（$k=0,1,\ldots$）` | `（ $k=0,1,\ldots$ ）` |
| 中文逗号后面的公式未渲染 | `$x_1$，$x_2$` | `$x_1$， $x_2$` |

[数值分析试卷 A 的修复记录](https://github.com/knightsheep/Graduate-Courses/commit/ece1649b41ba7b19d9de472fe4028aad5230aad3) 中，第 13 行替换了条件数的排版命令，第 15、25、33、56、136 行只补了空格。该版本在 GitHub 上验证了 75 个行内公式、6 个独立公式和 3 张表格。其他资料应按各自的源码统计。

提交前检查整份改动过的文档，包括公式分隔符、上下标、表格列数和相对链接。检查时排除有意展示源码的示例。上次本地 KaTeX 检查通过后，GitHub 仍出现报错，因此线上预览是发布验收的一部分。

## 分支与提交

1. 先用 `git status -sb`、`git branch -vv`、`git remote -v` 和 `git diff` 核对当前分支、远程地址和已有改动。用 `git diff --cached` 检查已有暂存内容，保留用户的其他工作。
2. 在用户授权的范围内执行提交和推送。提交前用 `git fetch origin` 更新远程信息。基于最新默认分支（当前为 `master`）创建任务分支，如 `fix/numerical-analysis-math-preview` 或 `docs/course-index`。已有对应分支时继续使用。
3. 只用 `git add -- <文件路径>` 暂存本次改动。运行 `git diff --cached --check`，再逐项核对 `git diff --cached`。排版修复应确认数学内容未变。不要把无关改动、个人信息或临时文件带入提交。
4. 每次提交围绕一个目的。标题使用 `类型: 中文摘要`，类型沿用 `Documents`（资料）、`Fix`（修复）、`Feature`（功能）或 `Chore`（维护）。空一行后写明修改原因、修改摘要和影响范围，内容以实际差异为准。提交后用 `git log -1` 核对。

```text
Fix: 修复数值分析试卷 A 在 GitHub 预览中的公式显示

修改原因：GitHub 禁用 \operatorname，部分紧跟中文标点的公式显示为源码。
修改摘要：第 13 行改用 \mathrm{cond}(A)，第 15、25、33、56、136 行补充分隔空格。
影响范围：仅调整数值分析试卷 A 的行内公式排版，保留题意、数值和选项。
```

## 合并、推送与线上验收

1. 推送前再次执行 `git fetch origin`。确认目标分支和待推送的提交，按本仓库现有流程切回 `master`，用 `git merge --ff-only <任务分支>` 合入。检查 `git log --oneline origin/master..HEAD` 和 `git diff --stat origin/master HEAD` 后执行 `git push origin master`。如有分叉或冲突，先核对并整合变更，禁止强推覆盖远程历史。
2. 比对 `git rev-parse HEAD` 和 `git ls-remote origin refs/heads/master` 的提交哈希，用 `git status -sb` 确认同步状态。
3. 在浏览器打开 GitHub 上刚推送的文件，刷新并选择 **Preview**，核对文件对应的最新提交。先逐处检查本次修改，再从头到尾查看受影响的文档。检查红色报错、残留的美元符号或 LaTeX 命令、公式缺失或截断、表格错位及链接跳转。对含公式的文档，核对渲染数量并目视检查复杂公式。
4. 如仍有问题，修复后按相同流程追加提交、推送并重新预览。汇报时附提交链接、预览链接、实际修改和验证结果。若无法打开线上预览，明确写出未验证的部分及原因，不得仅凭推送成功或本地检查通过就宣称线上显示正常。
