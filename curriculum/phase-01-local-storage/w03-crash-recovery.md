---
week: 3
phase: local-storage
estimated_hours: 5
status: planned
---

# W03：修改到一半崩溃怎么办？

## 核心问题

SQLite 修改多个页时，怎样在异常退出后避免留下半笔事务？哪些写入顺序不能调换？

## 理论与设计（1.5 小时）

- OSTEP 第 42 章：崩溃一致性：FSCK 和日志（[英文：Crash Consistency: FSCK and Journaling](https://pages.cs.wisc.edu/~remzi/OSTEP/file-journaling.pdf) / [中文 PDF](https://pages.cs.wisc.edu/~remzi/OSTEP/Chinese/42.pdf)），选读日志与写入顺序。
- DDIA 第一版第 7 章：原子性与持久性定义。
- [SQLite Atomic Commit](https://sqlite.org/atomiccommit.html)：硬件假设、单文件提交与恢复。先画 rollback journal 模式的预期顺序。

## 目标源码（1 小时）

固定 SQLite 提交，在 `pager.c` 定位创建 journal、同步 journal、写数据库页、结束事务和恢复的相关逻辑。选一个事务测试核对流程，记录调用关系而不是抄完整函数。

## 验证步骤（2 小时）

1. 使用新测试库，明确设置并读回 `journal_mode=DELETE` 和 `synchronous=FULL`；保留参数与版本。
2. 建立基线：事务一次修改两组可核对的数据，正常提交后检查计数、内容和 `PRAGMA integrity_check`。
3. 在程序的“事务修改后、提交前”设置显式等待点，从另一终端终止自己的子进程；重开库检查事务状态。
4. 重复“提交返回后终止”的实验。对提交内部崩溃点，用设计与源码做推演；若要验证需使用可控故障注入，不能用随机 sleep 宣称覆盖了指定步骤。
5. 对比预测、观测与证据范围。仅终止进程没有清空操作系统缓存，也没有模拟断电。

## 交付物

- `notes/weeks/w03.md`：提交顺序图、故障点表、重开后的结果；原始输出保存在 `artifacts/w03/`。

## 验收标准（含 0.5 小时闭卷总结）

- [ ] 分别解释原子性与持久性。
- [ ] 指出 journal 与数据库文件各在什么阶段需要同步。
- [ ] 至少复现两个边界明确的进程退出实验，并核对完整性。
- [ ] 将“实际实验”与“按协议推演”清楚标注。

## 复盘

- 实际用时：
- 哪个写入顺序最难理解：
- 尚未覆盖的故障模型：
