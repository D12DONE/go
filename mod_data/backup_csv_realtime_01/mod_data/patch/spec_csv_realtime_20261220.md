# spec: 每周期 CSV gzip 与 /realtime/csv（原阶段 10A）

- 状态: 待用户执行脚本
- 创建: 20261220（拆分自旧 design_rules.md；正文编号为旧规约节号）
- 依赖: dataserver, tradingwindow
- 涉及文件:
  - mod_data/tasks/sina_stock/task.py
  - mod_data/tasks/sina_stock/csvfmt.py
  - mod_data/client_lib.py
  - mod_data/tests/test_csvfmt.py
  - mod_data/tests/test_sina_csv.py
  - mod_data/tests/test_sina_task.py
- 脚本命名: spec_csv_realtime_20261220_NN.py（NN 从 01 起，保存在 mod_data/patch/）

## 脚本交付记录

| 脚本 | 日期 | 内容 | 状态 | 测试结果 |
| --- | --- | --- | --- | --- |
| stage10a.py（旧脚本名） | — | CSV gzip 与 /realtime/csv | 待用户执行脚本 | 待反馈 |
<!-- scripts -->
<!-- /scripts -->

## 需求与实现

注：旧脚本 stage10a.py 已交付（待用户执行）；csvfmt.py 及其测试在执行后才存在。

### 14.18 阶段 10A 记录（脚本交付）

- 状态：已应用/已验证。
- 目标：每周期 CSV gzip 文件与 `/realtime/csv` 资源（数据直接由 JSON 解析、不转换；时间不合法的记录不写入）。
- 依赖：阶段 7、9。
- 实现范围：新增 `tasks/sina_stock/csvfmt.py`（`build_csv`、`pack_csv`）；`task.py` 每个周期写 `raw/YYYYMMDDHHMMSS.csv.gz` 并发布 `/realtime/csv`（`urls.csv`，`count` 为 CSV 行数）；不落盘时 CSV 与 raw 同样只保留最近 `raw_keep` 个；`client_lib.py` 增加 `download_text`；测试：新增 `test_csvfmt`（含 5000 行合成数据压缩后小于 500 KB 的验收）、`test_sina_csv`，修改 `test_sina_task` 的夹具与两处文件计数。
- 不包含：每股 NPY/CSV 资源与 persist 限制（阶段 10B）。
- 测试方法：脚本自动运行并把日志写到 `/var/tmp/output_mod_data_stage10a.txt`；预期 `Ran 98 tests ... OK`（5 + 6 + 27 + 27 + 12 + 9 + 12）。
- 测试结果：用户本地执行 stage10a.py，98 个用例全部通过（`Ran 98 tests ... OK`，2026-12-20）；含 5000 行合成数据 CSV gzip 小于 500 KB 的验收和经 HTTP 下载 CSV 的端到端用例；输出中的 dropped 告警与 IsADirectoryError 堆栈来自故意注入失败的用例。
