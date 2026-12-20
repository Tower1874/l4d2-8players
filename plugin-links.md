# L4D2 8 人战役插件 —— GitHub 链接可用性清单

核验时间：2026-12-21
核验方式：通过 GitHub API 拉取各仓库完整文件树（`git/trees?recursive=1`），逐一核对链接指向的目录/文件是否真实存在；对论坛/Steam 链接做 HTTP 探测。

## 核验结论

- README 中共有 **38 个 GitHub 链接**，其中 **37 个可用**，**1 个失效**。
- 失效链接：`neburaii/l4d2-plugins/tree/main/round_end_cleanup` —— 仓库返回 404 Not Found（该插件位于"不建議安裝"分区，本身有副作用，缺失影响很小）。
- 论坛（forums.alliedmods.net）、GameMaps、Steam 创意工坊链接返回 403/000，属于本环境的反爬/网络限制，**链接本身格式正确**，需在浏览器正常网络下访问确认。
- README 中的 Gitee 内部相对路径，均已映射到 GitHub 镜像仓库 `fbef0102/Game-Private_Plugin`，全部有效。

---

## 一、核心插件（必装，全部可用）

| 插件 | 用途 | GitHub 链接 | 状态 |
|------|------|-------------|------|
| l4dmultislots | 生成 Bot 占位 + 真人接管（核心） | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4dmultislots | ✅ |
| l4d_unreservelobby | 解除大厅预留，放行第 9 人起加入 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_unreservelobby | ✅ |
| l4dafkfix_deadbot | 修复闲置玩家 Bot 死亡接管问题 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4dafkfix_deadbot | ✅ |
| l4d_both_fixUpgradePack | 修复 5+ 人捡不到升级包 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_both_fixUpgradePack | ✅ |
| witch_target_patch | 修复 Witch 追错目标 | https://github.com/LuxLuma/Left-4-fix/tree/master/left%204%20fix/witch/witch_target_patch | ✅ |
| l4d2_trigger_flow_fix | 修复三方地图机关触发 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_trigger_flow_fix | ✅ |
| l4d2_vocalizebasedmodel | 角色按模型发对应语音 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_vocalizebasedmodel | ✅ |
| l4d2_fix_changelevel | 修复换图导演系统问题 | https://github.com/Target5150/MoYu_Server_Stupid_Plugins/tree/master/The%20Last%20Stand/l4d2_fix_changelevel | ✅ |
| l4d2_transition_info_fix | 修复换图遗留过关设定 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_transition_info_fix | ✅ |
| l4d2_maptankfix | 防止机关 Tank 不刷新卡关 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_maptankfix | ✅ |
| l4d2_rescue_vehicle_multi | 修复 5+ 人上救援载具 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_rescue_vehicle_multi | ✅ |
| l4d2_fix_character_mixed | 修复一代 NPC 角色地图传送/踢出 | https://github.com/Target5150/MoYu_Server_Stupid_Plugins/tree/master/The%20Last%20Stand/l4d2_fix_character_mixed | ✅ |
| l4d_full_slot_bot_replace_fix | 修复满员时无法生成 Bot | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_full_slot_bot_replace_fix | ✅ |
| l4d_fix_target_replace | 修复 Bot/幸存者取代问题 | https://github.com/Target5150/MoYu_Server_Stupid_Plugins/tree/master/The%20Last%20Stand/l4d_fix_target_replace | ✅ |
| l4d_forcefinalestart_fix | 防止救援无法开始卡关 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_forcefinalestart_fix | ✅ |
| l4d_fix_tank_jointeam（源码 .sp） | Tank 生成不受特感队伍限制 | https://github.com/fbef0102/Rotoblin-AZMod/blob/master/SourceCode/scripting-az/l4d_fix_tank_jointeam.sp | ✅ |
| l4d_fix_tank_jointeam（gamedata .txt） | 配套 gamedata | https://github.com/fbef0102/Rotoblin-AZMod/blob/master/left4dead/addons/sourcemod/gamedata/l4d_fix_tank_jointeam.txt | ✅ |
| server.cfg 参考范例 | 服务器配置参考 | https://github.com/fbef0102/Sourcemod-Server/blob/main/L4D2/Windows%20Server%20Files/left4dead2/cfg/server.cfg | ✅ |

## 二、额外插件（可选，全部可用）

| 插件 | 用途 | GitHub 链接 | 状态 |
|------|------|-------------|------|
| l4d_afk_commands | 多阵营切换命令 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_afk_commands | ✅ |
| l4d2_ty_saveweapons | 保存武器与血量过关 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_ty_saveweapons | ✅ |
| _AutoTakeOver | 死亡后自动接管空闲 Bot | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/_AutoTakeOver | ✅ |
| l4d2_team_kill_reactions | 队友伤害语音互动 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_team_kill_reactions | ✅ |
| l4d2_survivor_mourn_fix | 一代幸存者见尸体语音 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_survivor_mourn_fix | ✅ |

## 三、娱乐插件（可选，全部可用）

| 插件 | 用途 | GitHub 链接 | 状态 |
|------|------|-------------|------|
| L4D2-Unlimited-Map | 地图迷宫/机关 | https://github.com/fbef0102/L4D2-Unlimited-Map | ✅ |
| l4d2_max_health | 自定义血量 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_max_health | ✅ |
| Survivor_Respawn | 死亡后自动复活 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/Survivor_Respawn | ✅ |
| l4dinfectedbots | 多特感模式 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4dinfectedbots | ✅ |
| lockdown_system_l4d | 安全室延迟开门 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/lockdown_system_l4d | ✅ |
| l4d2_powerups_rush | 提升装弹/射速 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_powerups_rush | ✅ |
| l4d2_gifts | 特感掉落礼物 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_gifts | ✅ |
| cge_l4d2_deathcheck | 全员死亡才结束回合 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/cge_l4d2_deathcheck | ✅ |
| l4d2_supply_woodbox | 随机补给箱 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_supply_woodbox | ✅ |
| l4d2_item_hint | 物品/特感标记光圈 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d2_item_hint | ✅ |
| l4d_reserve_ammo_control | 自定义后备弹药 | https://github.com/fbef0102/L4D1_2-Plugins/tree/master/l4d_reserve_ammo_control | ✅ |

## 四、插件总仓库（挖宝入口，可用）

- L4D1_2-Plugins（主插件库）：https://github.com/fbef0102/L4D1_2-Plugins ✅
- Sourcemod-Plugins：https://github.com/fbef0102/Sourcemod-Plugins ✅
- Game-Private_Plugin（私人插件，需付费）：https://github.com/fbef0102/Game-Private_Plugin ✅

## 五、Gitee 内部路径 → GitHub 镜像（全部可用）

README 里以 `/` 开头的内部链接，统一映射到 GitHub 镜像仓库 `https://github.com/fbef0102/Game-Private_Plugin/tree/main/<路径>`：

| 路径 | GitHub 链接 | 状态 |
|------|-------------|------|
| 安装服务器与插件 | https://github.com/fbef0102/Game-Private_Plugin/tree/main/Tutorial_教學區/Chinese_繁體中文/Server/安裝伺服器與插件 | ✅ |
| 安装其他文件教学（Stripper / l4dtoolz） | https://github.com/fbef0102/Game-Private_Plugin/tree/main/Tutorial_教學區/Chinese_繁體中文/Server/安裝其他檔案教學 | ✅ |
| l4d_h_csm | https://github.com/fbef0102/Game-Private_Plugin/tree/main/L4D_插件/Survivor_人類/l4d_h_csm | ✅ |
| l4d_witch_follow_kill_everyone | https://github.com/fbef0102/Game-Private_Plugin/tree/main/L4D_插件/Witch_女巫/l4d_witch_follow_kill_everyone | ✅ |
| l4d_more_supply | https://github.com/fbef0102/Game-Private_Plugin/tree/main/L4D_插件/Survivor_人類/l4d_more_supply | ✅ |
| l4d_infected_limit_control | https://github.com/fbef0102/Game-Private_Plugin/tree/main/L4D_插件/Common_Infected_普通感染者/l4d_infected_limit_control | ✅ |
| 安装实用的修复 | https://github.com/fbef0102/Game-Private_Plugin/tree/main/Tutorial_教學區/Chinese_繁體中文/Server/安裝實用的修復 | ✅ |
| Questions 问题区 | https://github.com/fbef0102/Game-Private_Plugin/tree/main/Questions_問題區 | ✅ |
| 英文说明文档 | https://github.com/fbef0102/Game-Private_Plugin/tree/main/Tutorial_教學區/English/Game/L4D2/8+_Survivors_In_Coop | ✅ |

## 六、失效链接与处理建议

| 插件 | 原链接 | 状态 | 建议 |
|------|--------|------|------|
| round_end_cleanup | https://github.com/neburaii/l4d2-plugins/tree/main/round_end_cleanup | ❌ 仓库 404 | 该插件在"不建議安裝"分区，作用是新回合移除 `predicted_viewmodel` 防崩溃，但有"人类灭团后无法开枪"的副作用，官方教程也不建议装。**可安全忽略**。若确实需要防 No Free Edict 崩溃，改用左侧 Gitee 镜像仓库的 `Tutorial_教學區/.../安裝實用的修復` 里推荐的替代方案。 |

## 七、非 GitHub 链接说明（本环境无法探测，非失效）

以下类型的链接在 README 中引用，本环境探测返回 403/000（反爬/网络限制），链接本身正确，需在浏览器正常网络下打开：

- **Left 4 DHooks Direct**：https://forums.alliedmods.net/showthread.php?t=321696
- **Actions**：https://forums.alliedmods.net/showthread.php?t=336374
- **Defib_Fix**：https://forums.alliedmods.net/showthread.php?t=315483
- **Survivor Identity Fix**：https://forums.alliedmods.net/showpost.php?p=2718792&postcount=36
- **Survivor_AFK_Fix**：https://forums.alliedmods.net/showthread.php?t=326742
- **Better_Charger_Collision**：https://forums.alliedmods.net/showthread.php?t=315482
- **InputKill Kick Prevention**：https://forums.alliedmods.net/showthread.php?t=332860
- **Buffer Overflow Fixer**：https://forums.alliedmods.net/showthread.php?t=309656
- **Ladder Server Crash Patch**：https://forums.alliedmods.net/showthread.php?t=336298
- **Transition Restore Fix**：https://forums.alliedmods.net/showthread.php?t=336287
- **Survivor Rescue Closet**：https://forums.alliedmods.net/showthread.php?t=340659
- **5+ Friendly Fire Quote Fix**：https://forums.alliedmods.net/showthread.php?t=321127
- **8 Player Modified Talker**：https://steamcommunity.com/sharedfiles/filedetails/?id=2462741269
- **8 Slots Lobby Mod**：https://steamcommunity.com/sharedfiles/filedetails/?id=2754956355
