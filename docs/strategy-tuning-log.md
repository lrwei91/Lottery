# 策略自动调优日志

> 由 scripts/auto-tune.cjs 在复盘任务中自动追加。回测提升不等于未来中奖概率提升。

## 2026-11-07 自动调优：热号优先 STRATEGY_WEIGHTS.hot.statusBonus.hot 2 → 2.2

- 垫底策略：热号优先（hot，连续两窗口滚动均值 < 最优 ×0.85）
- 验证窗（240 期回放）：期级中奖率 26.39% → 30.00%；单注率 6.11% → 6.78%
- 留出窗：期级中奖率 27.78% → 28.06%
- 回放产物：scratch/auto-tune/2026-11-07-hot-STRATEGY-WEIGHTS-hot-statusBonus-hot-up.json（scratch/ 不进仓库提交，由复盘任务归档）
- 回滚：git revert <本提交>

## 2026-11-18 自动调优：冷号优先 RECENT_FREQ_CONFIG.underHalfPenalty 0.82 → 0.85

- 垫底策略：冷号优先（cold，连续两窗口滚动均值 < 最优 ×0.85）
- 验证窗（240 期回放）：期级中奖率 28.89% → 30.28%；单注率 6.50% → 6.72%
- 留出窗：期级中奖率 27.50% → 29.58%
- 回放产物：scratch/auto-tune/2026-11-18-cold-RECENT-FREQ-CONFIG-underHalfPenalty-up.json（scratch/ 不进仓库提交，由复盘任务归档）
- 回滚：git revert <本提交>

## 2026-12-16 自动调优：热号优先 HOT_COLD_CONFIG.hotRatio 1.25 → 1.3

- 垫底策略：热号优先（hot，连续两窗口滚动均值 < 最优 ×0.85）
- 验证窗（240 期回放）：期级中奖率 30.28% → 31.39%；单注率 6.72% → 7.17%
- 留出窗：期级中奖率 29.72% → 29.72%
- 回放产物：scratch/auto-tune/2026-12-16-hot-HOT-COLD-CONFIG-hotRatio-up.json（scratch/ 不进仓库提交，由复盘任务归档）
- 回滚：git revert <本提交>

