# LastCar｜GTA VI 街车武器轮盘 · 伏特加启动器版（Vodka Continued 1.1.1）

在自由活动中开上一辆路边的普通汽车，用原来的武器轮盘键切换武器。下车后站在车旁，也能调出储备武器轮盘。无需购买车辆、打开后备箱或另设热键。

**[下载最新版安装包](https://github.com/ZZXPY7878/GTA-VI-LastCar-Vodka-Continued/releases/latest)** · 在 Assets 中选择名称以 LastCar-Vodka-Continued 开头的 ZIP，不是 GitHub 自动生成的 Source code。

## 使用范围

| 场景 | 行为 |
| --- | --- |
| 驾驶普通汽车 | 坐上驾驶位后尝试启用储备武器轮盘，乘客位不触发。 |
| 下车后 | 距车中心不超过 3 米且垂直高差小于 1.8 米时生效。长车请靠近车门，不要站在车尾外侧。 |
| 走远或换车 | 走远恢复普通轮盘；换车后只跟踪最后驾驶的合适汽车。仅路过一辆车不会触发。 |
| 任务、过场、角色切换 | 暂停并清除跟踪，回到自由活动后重新上车。 |

支持符合条件的偷来车辆。按游戏的汽车分类判断，不适用于摩托车；不保存车辆、不赠送武器，也不解除驾驶时的射击限制。

## 安装与升级

适配目标：Windows x64 · GTA VI 1.0.2.1 · **Vodka Continued 1.1.1** · VISE 0.9.10。需要启用原生插件和启动器自带的 vise-luau.asi。其他构建及多人环境未验证。

1. 完全退出游戏。打开包含 vodka-continued-launcher.exe 的文件夹。
2. 解压下载的 ZIP，将 plugins 和 scripts 两个文件夹合并到该目录。升级时同时替换下面两个同名文件，不要覆盖启动器的 README。
   - plugins/LastCar.asi
   - scripts/LastCar.luau
3. 在启动器中启用 LastCar 和 Luau 插件，重新启动游戏。进入自由活动，驾驶一辆普通街车，分别在驾驶位和下车后靠近车门时按原版武器轮盘键。

**卸载：** 退出游戏，仅删除上述两个 LastCar 文件。保留共享的 vise-luau.asi。

## 排查

打开启动器目录的 vise.log，搜索 LastCar：

- 出现 LastCar 0.5 bounded lookup 和 v0.5 lean driver 表示两个组件均已加载。只出现前者时，检查脚本路径、Luau 插件和是否多套了一层目录。
- driver wheel requested 仅表示收到驾驶位请求；driver wheel active 表示驾驶位逻辑已应用。storage wheel active 表示储备轮盘逻辑已应用。实际能否装备请以游戏画面为准。
- 出现 mismatch 时先核对游戏版本，停用其他修改同一武器轮盘的 Mod 再试。若提示 scripted car, not stolen，请换一辆普通街车。

## v0.5.0 · 首次公开打包

内部版本 0.5 lean。区分驾驶位与车旁状态，降低范围外的重复刷新频率，减少日志输出。当前组合已核对加载日志和安装包文件；本次发布未重新进游戏验证车内、车旁换枪。

非官方社区 Mod，与启动器及游戏开发方无隶属关系。基于 VISE 和 vise-luau，机制参考 [korpsicle/real-garages-vi](https://github.com/korpsicle/real-garages-vi) 的 trunk-stash 研究。开发和文档整理使用了 OpenAI Codex 辅助。安装包不含游戏本体、启动器或第三方运行库。
