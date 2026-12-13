# Cn.zip-missing-backup_20261213

用途：保存「当前游戏 Cn.csv 有、zip 的 Cn.csv 没有」的词条，等 zip 翻译完成后合并补齐，避免回退英文。

## 来源

- 当前游戏 Cn.csv：`GameLink/Card Survival - Fantasy Forest_Data/StreamingAssets/Localization/Cn.csv`（2026-12-02，28,576 key）
- zip Cn.csv：`.tmp/zipcheck_cn_20261213/utf8/Cn.csv`（2026-12-09，33,672 key）
- 生成日期：2026-12-13

## 统计

| 分类 | 数量 | 处理 |
|---|---|---|
| 当前 Cn 有、zip 没有 | 377 | 本备份 |
| 其中有中文、key 仍有效 | 354 | zip 翻译完成后合并回去 |
| 其中有中文、但 key 是 OLD_ 等废弃项 | 12 | 可丢弃，不合并 |
| 其中无中文、key 仍有效 | 11 | zip 也没有，需要补进 zip 并翻译 |
| 其中无中文、key 废弃 | 0 | 可丢弃 |
| 另：其他语言 CSV 有、当前 Cn 没有、zip 也没有 | 25 | 无中文可备份，补 zip key 骨架时加上（见文末附录） |

## 合并规则

1. 先完成 zip 的翻译。
2. 把 `tr_ok` 的 354 行追加/合并进 zip 的 Cn.csv；若 zip 后续已补同名 key，以 zip 的新翻译为准。
3. `tr_stale` 12 行是 OLD_ 旧 key，不合并。
4. `un_ok` 11 行是 zip 同样缺失的 key，补进 zip 的 key 骨架并翻译。
5. 合并时不要改 key 的大小写和数组下标；zip 的部分数组下标与当前版本不同，合并前先核对。

## un_ok（11 条，zip 也没有）

- `BeeSkep_UsageDurability.OnFull.ActionDescription` | The Skep is swarming!
- `Bp_ArrowBone_BpDutySetup.DutyName` | Craft Bone Arrow
- `Bp_ArrowBone_BpDutySetup.DutySummary` | Crafting a bone arrow.
- `Bp_Insecticide_BpDutySetup.DutyName` | Make Insecticide
- `Bp_Insecticide_BpDutySetup.DutySummary` | Making insecticide.
- `Bp_Poridge_BpDutySetup.DutyName` | Make Poridge
- `Bp_Poridge_BpDutySetup.DutySummary` | Making poridge.
- `Shape_MetalRynd_OnStatsChangeActions[0].ActionName` | Set Strikes to 4 if Material is Iron ( metal type 200 )
- `Shape_MetalRynd_OnStatsChangeActions[1].ActionName` | Set Strikes to +1 if Material is Iron ( metal type 200 ) of 30% quality or higher
- `Shape_MetalRynd_OnStatsChangeActions[2].ActionName` | Set Strikes to +1 if Material is Iron ( metal type 200 ) of 50% quality or higher
- `tag_HasFlowersForBees_InGameName` | Temper

## tr_stale（12 条，建议丢弃）

- `OLD_SkinCured_OnStatsChangeActions[0].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[1].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[2].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[3].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[4].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[5].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[6].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[7].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[8].ActionName`
- `OLD_SkinCured_OnStatsChangeActions[9].ActionName`
- `OLD_SkinLeatherPlaced_OnStatsChangeActions[0].ActionName`
- `OLD_SkinLeatherPlaced_OnStatsChangeActions[1].ActionName`

## 附：其他语言 CSV 有、当前 Cn 没有、zip 也没有（25 条）

这 25 条没有中文，不需要进本备份；但补 zip 的 key 骨架时需要加上。全部是数组下标差异的 `AlternateDismantleActions` / `DismantleActions` / `FadeMessage` / `ActionDescription`，合并前先核对下标。

- `Barren_MountainFields_AlternateDismantleActions[0].ActionName`
- `Barren_MountainFields_AlternateDismantleActions[0].CustomConfirmText`
- `Barren_MountainFields_AlternateDismantleActions[0].FadeMessage`
- `Barren_MountainFields_DismantleActions[3].FadeMessage`
- `Barren_StaggeredRocks_AlternateDismantleActions[0].ActionName`
- `Barren_StaggeredRocks_AlternateDismantleActions[0].CustomConfirmText`
- `Barren_StaggeredRocks_AlternateDismantleActions[0].FadeMessage`
- `Barren_StaggeredRocks_DismantleActions[3].FadeMessage`
- `Permasnow_Icewall_AlternateDismantleActions[0].ActionName`
- `Permasnow_Icewall_AlternateDismantleActions[0].CustomConfirmText`
- `Permasnow_Icewall_AlternateDismantleActions[0].FadeMessage`
- `Permasnow_Icewall_AlternateDismantleActions[1].ActionName`
- `Permasnow_Icewall_AlternateDismantleActions[1].CustomConfirmText`
- `Permasnow_Icewall_AlternateDismantleActions[1].FadeMessage`
- `Permasnow_Icewall_DismantleActions[3].FadeMessage`
- `Permasnow_Icewall_DismantleActions[4].FadeMessage`
- `Permasnow_Snowfields_AlternateDismantleActions[0].ActionName`
- `Permasnow_Snowfields_AlternateDismantleActions[0].CustomConfirmText`
- `Permasnow_Snowfields_AlternateDismantleActions[0].FadeMessage`
- `Permasnow_Snowfields_DismantleActions[3].FadeMessage`
- `Permasnow_Snowfields_DismantleActions[5].ActionDescription`
- `Permasnow_SnowyPass_DismantleActions[3].FadeMessage`
- `Permasnow_SnowyPass_DismantleActions[4].ActionDescription`
- `Permasnow_SnowyPass_DismantleActions[5].ActionDescription`
- `Permasnow_WesternClimb_DismantleActions[4].ActionDescription`
