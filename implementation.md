# L4D2「8 位玩家游玩战役模式」代码下载与实现方式说明

生成时间：2026-12-21
来源仓库：https://gitee.com/fbef0102/Game-Private_Plugin

## 一、先说结论

你给的链接指向的是 Gitee 仓库 `fbef0102/Game-Private_Plugin` 里的一个**教学目录**，实际名称为
`Tutorial_教學區/Chinese_繁體中文/Game/L4D2/8位玩家遊玩戰役模式`（链接中的"游玩到剧情模式"是笔误，正确是"遊玩戰役模式"）。

这个目录本身**没有可编译的源码**，只有：
- `README.md`（17.5 KB，一份安装清单/教学文档，最后更新 2026/10/24）
- `image/1.jpg`、`image/2.jpg`（两张效果截图）

README 的本质是一份**插件拼装清单**：它列出要实现"8 人以上打战役"必须安装的一堆第三方/作者自研插件，并给出各自的 GitHub/论坛链接。真正的代码分散在这些被链接的插件仓库中。

因此，为了让你真正理解"它是怎么实现的"，我额外下载并剖析了其中最核心的两个插件源码：
- `l4dmultislots.sp`（2007 行）—— 多人占位的核心
- `l4d_unreservelobby.sp`（325 行）—— 解除大厅人数预留

## 二、下载清单（本地路径）

| 文件 | 来源 | 说明 |
|------|------|------|
| `README.md` | Gitee 教学目录 | 安装总览、必要/额外/娱乐插件清单、FAQ |
| `image/1.jpg` | 同上 | 效果截图 1（125 KB） |
| `image/2.jpg` | 同上 | 效果截图 2（437 KB） |
| `l4dmultislots.sp` | GitHub fbef0102/L4D1_2-Plugins | 核心插件：生成 Bot + 真人接管（7.4 版） |
| `l4d_unreservelobby.sp` | 同上 | 解除大厅预留（1.7h 版） |

## 三、实现方式（核心原理）

### 为什么需要这么麻烦

《求生之路》(L4D1/2) 的引擎里把"幸存者"硬编码成**最多 4 个真人**，战役模式的大厅也只预留 4 个位置。这些限制在引擎内部，单靠普通 Cvar 改不了。所以整套方案是一层层"绕开引擎假设"的插件组合。

### 五个环节

1. **突破人数硬上限 —— l4dtoolz（C++ 扩展）**
   这是 Metamod/SourceMod 的原生扩展，负责解除引擎对服务器玩家数的硬限制。配合在 `server.cfg` 里写：
   ```
   sm_cvar precache_all_survivors 1   // 预载所有幸存者角色模型
   sm_cvar sv_consistency 0           // 关闭文件一致性检查，避免用了太多模组的玩家进不来
   ```
   只有**专属服务器（dedicated server）**才能开到 8 人以上；本地房（listen server）最多 8 人——因为 SourceMod 本身对区域服务器支持有限。

2. **解除大厅预留 —— l4d_unreservelobby**
   L4D 服务器默认把位置"预留"给 Steam 大厅匹配，导致第 5 人之后无法通过 IP 或浏览器直接加入。这个插件的做法（源码实证）：
   - 用 `L4D_LobbyIsReserved()` 判断大厅是否被预留；
   - 当大厅满员或空服时调用 `L4D_LobbyUnreserve()` 解除预留；
   - 把 `sv_allow_lobby_connect_only` 设为 0，允许直接连接；
   - 用 `heartbeat` 命令周期性通知 Steam 主服务器"还有空位"，让匹配更容易填人。
   客户端侧再订阅 Steam 创意工坊的 `8 Slots Lobby Mod`，让建房时大厅显示 8 个座位。

3. **生成"占位 Bot" —— l4dmultislots（核心插件）**
   这是整套方案的心脏。引擎不认第 5 个真人，但认 Bot。插件的做法是**先造 Bot 占位，再让真人去接管 Bot**：
   - `SpawnFakeClient()` 调用 `CreateSurvivorBot()` 创建一个"假客户端"（fake client），把幸存者队伍补到目标人数；
   - 默认 `l4d_multislots_max_survivors 10`、`l4d_multislots_min_survivors 4`；教程里把 min 设为 8，实现开局就 8 个 bot 站位；
   - 新 Bot 被传送到随机幸存者身边（`TeleportEntity`），并补上血量、武器。

4. **真人接管 Bot —— 关键的"挂接 + 接管"两步**
   当真人玩家加入时（`JoinTeam_ColdDown` / `Timer_NewPlayerAutoJoinTeam_Coop`）：
   - 先把玩家切到观察者队伍 `ChangeClientTeam(client, TEAM_SPECTATORS)`；
   - 用 `L4D_SetHumanSpec(bot, client)` 把玩家"挂"到某个 Bot 上观战；
   - 再调用 `L4D_TakeOverBot(client)` 让玩家接管这个 Bot 的身体。
   从引擎视角看，队伍里始终只有"4 个真人 + 若干 Bot"，从而绕过了硬编码上限。插件用实体属性 `m_humanSpectatorUserID` 记录"哪个玩家挂在哪个 Bot 上"（`HasIdlePlayer` / `IsClientIdle`），用于玩家离开/闲置时回收 Bot。玩家下线时，`Timer_KickNoNeededBot` 会把多余的 Bot 踢掉。

5. **修补 5+ 人引发的连锁 Bug —— 一大票补丁插件**
   引擎内部到处假设"幸存者只有 4 个、角色模型一一对应"，一旦 8 人就会出问题。README 列了 20 多个针对性修复，例如：
   - `Defib_Fix`：修复电击器复活错人；
   - `Survivor Identity Fix`：修复 5+ 人角色模型/身份错乱；
   - `Survivor_AFK_Fix`、`l4dafkfix_deadbot`：修复闲置/死亡接管错 Bot；
   - `Better_Charger_Collision`、`witch_target_patch`：修复 Charger/Witch 追错目标；
   - `l4d_rescue_vehicle_multi`：修复 5+ 人上救援载具；
   - `Transition Restore Fix`：用过图保存武器（用 DHooks 改引擎内部函数）；
   - `l4d2_vocalizebasedmodel`：让角色按自身模型发出对应语音。
   这些插件大量依赖 **DHooks / Left4DHooks** 在运行时挂钩并修改游戏内部函数。

### 一句话概括

> 用 C++ 扩展解除人数上限 → 解除大厅预留放行玩家 → 用 SourceMod 插件生成"假客户端 Bot"占位 → 让真人以观战挂接方式接管 Bot → 再用一堆 DHooks 补丁修复 5+ 人触发的引擎 Bug。

### 依赖栈

Metamod:Source + SourceMod（SourcePawn 编译的 .smx 插件） + Left4DHooks/DHooks + l4dtoolz 扩展；源码语言是 SourcePawn（`.sp`）。

## 四、重要提示

- 教程明确标注若干"不建議安裝"的插件（会导致服务器崩溃、地图卡关等），已原样保留在 README 中。
- 这是游戏私服插件生态，仅供学习其技术实现思路；实际部署请遵守游戏及平台相关条款。
