# Jueseka · SillyTavern 角色卡热更新仓库

本仓库用于托管 SillyTavern 角色卡的**远程热更新清单与更新包**，每张角色卡独立存放在各自的子目录中，互不覆盖。

## 角色卡目录

| 角色卡 | 子目录 | 酒馆内更新源填写 | 当前版本 | 当前文件 |
| --- | --- | --- | --- | --- |
| 《苍垣纪》 | `cangyuanji/` | `yiyinan195-png/jueseka/cangyuanji` | `v2.4.2` | `update-manifest.json`、`update-bundle.json`、`assets/`（1 张舆图 + 28 真人 + 28 动漫立绘兜底镜像） |

## 玩家更新说明

1. 在 SillyTavern 打开《苍垣纪》状态终端，点击右上角「更新」按钮。
2. 轨道 A 保持默认源 `yiyinan195-png/jueseka/cangyuanji`（程序会自动展开 4 条加速镜像线路并校对 SHA-256 完整性，保留全部旧聊天记录）。
3. 点击「检查远程更新」→ 若检测到新版，点击「拉取并应用热更新」即可完成升级。
4. `cangyuanji/assets/` 为 57 张双画风立绘与全界舆图的公开加速镜像兜底目录：重导最新版 PNG 角色卡后优先走卡内离线资源包（免梯子秒开），仅在老卡热更新缺图时自动按需拉取镜像。
