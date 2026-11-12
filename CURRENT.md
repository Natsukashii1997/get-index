# 当前状态

当前阶段目标：常态维护（不设阶段目标）；多行 tags 修复待真实 GET NOTES 扫描验证。（2026-11-08 常浩确认，digital-twin#114）

更新：2026-11-07。GET 索引增量维护工具已转为活跃项目（数字分身名册 v1.3），建了 GitHub 私有仓库，只放代码。唯一下一步：常浩下次跑「运行 GET 索引维护.command」时，确认多行 tags 兼容修复在真实 GET NOTES 上扫描通过。

## 修复独立审计 F-08 / F-07（2026-11-12，Codex，常浩授权仅修两项并测试；未提交、未发布）

- 时间：开工 `2026-11-12 10:55`（`date '+%F %H:%M'` 记录）。在 `codex/audit-fix-1112` 隔离 worktree 修复独立审计确认的两项高严重度问题；起点 `de6604d1f75bf7556e9837a09d29c40a8c732b2d`，开工工作区干净。
- 改了哪些文件：`get_index_incremental.py` 在草稿路径校验时保存父目录与祖先目录身份，写入前及替换前复核，并校验实际打开的父目录 FD 身份；`.gitignore` 忽略完整 `state/` 和 apply / journal / recovery 三类事务临时文件；`tests/test_review_drafts.py` 新增祖先目录竞争回归（两个时点 × 两种重定向）；`tests/test_atomic_apply.py` 新增真实合成事务中断残留的 Git 忽略回归；本文件补交接。无顺手修改、无业务行为变化。
- 测试：两项均先补测试并在修前确认断言失败，再修复通过；F-08 `Ran 1 test in 0.508s` / `FAILED (failures=3)` → `Ran 1 test in 0.403s` / `OK`；F-07 `Ran 1 test in 0.053s` / `FAILED (failures=1)` → `Ran 1 test in 0.102s` / `OK`。优先 `/usr/bin/python3 -B -m unittest discover -s tests`：`Ran 110 tests in 18.325s` / `FAILED (failures=8, errors=11)`，系统 Python 3.9.6 不支持既有 `zip(..., strict=True)`；本机 `python3 -B -m unittest discover -s tests`（Python 3.14.5）：`Ran 110 tests in 39.005s` / `OK`；`node --test tests/*.test.mjs`：`ℹ tests 4` / `ℹ pass 4` / `ℹ fail 0`。
- 验证：全部使用指定证据目录下自动清理的合成夹具；未访问真实 GET、`data/`、运行状态或私人日志，未联网、未提交、未推送。`git diff --check`、`zsh -n '运行 GET 索引维护.command'` 退出 0；`node scripts/check-rules.mjs` 输出 `通用规则检查通过`。总结和原样日志：`/Users/nat/Library/Application Support/get-index/evidence/2026-11-12-codex-fix/summary.md`。
- 截图：无，未改界面。
- 发布与回读：未发布；仅本 worktree 的未提交候选修复，目标使用环境尚未采用。
- 与授权不一致之处、遗留问题、范围外发现：无越界改动。系统 Python 3.9 兼容性未修改；F-01～F-06 不在本轮修复范围。原有多行 tags 真实扫描待验状态保持不变。项目引用的旧 Vault 工作卡路径已不存在，本轮只依据当前明确授权与本地约定修复，不据此推断业务状态或改写已定内容。
- 本轮新坑：无（本轮修复来自既有审计）。

## 转为活跃：补协作骨架、去掉索引数据后建私有远端（2026-11-07，Claude，常浩说「get-index 调为活跃、建 GitHub 仓库」，选「只推代码」；已提交并推送、无需发布）

- 时间：开工 `2026-11-07 19:52`（`date '+%F %H:%M'` 记录）。来由：常浩看过全量项目盘点后，把 get-index 从「只登记」调为活跃。
- 改了哪些文件：
  - 9-20～9-28 留下没提交的改动一并提交：多行 tags 兼容（`get_index_incremental.py`、`tests/test_block_tags.py`、`.scratch/tags-block/`）、操作入口小改（`get_index_operator.py`、`get_index_render.py`、`tests/test_operator.py`）、`.scratch/get-incremental/issues/04` 补记。
  - `part-*.jsonl` 三份和 `state/accepted-snapshot.json` 移出跟踪（文件留在本机原位），加进 `.gitignore`。
  - `AGENTS.md`：「不连接远程仓库」改为「远端只放代码，数据不入库不上传」；issue 看板改为 GitHub；末尾加「协作骨架」一节。`docs/agents/issue-tracker.md` 换成 GitHub 版。
  - 用「项目起步」补铺：`CURRENT.md`（本文件）、`docs/LESSONS.md`、`docs/OPERATIONS.md`、`docs/templates/handoff.md`、`tests/handoff-format.test.mjs`、`scripts/check-rules.mjs`（保持默认，Python 项目里没有它扫的目录，自动跳过）与 `tests/check-rules.test.mjs`、`.github/pull_request_template.md`。
  - 历史重建：旧历史里带着索引数据（177 条笔记的标题与分类，部分标受限），所以远端用一份新的单提交历史；旧历史连同数据打包在 `~/Archive/repos/备份/get-index-旧历史含数据-20261107.tgz`。
- 测试：`python3 -m unittest discover -s tests` 原样结果 `Ran 108 tests` / `OK`（提交前的旧 HEAD 为 103 项 OK）；`node --test tests/*.test.mjs` 原样结果 `ℹ pass 4` / `ℹ fail 0`；`node scripts/check-rules.mjs` 输出 `通用规则检查通过`。
- 验证：推送后用 `gh api` 列远端文件，确认没有 `part-*.jsonl` 和 `state/`。
- 截图：无。
- 发布与回读：无需发布。
- 与授权不一致之处、遗留问题、范围外发现：多行 tags 修复还没在真实 GET NOTES 上跑过「仅检查」；`.scratch/` 旧本地票没迁到 GitHub Issues。
- 本轮新坑：无。
