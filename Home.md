# 指令

通过在聊天窗发送消息，以 ! 或 / 为前缀，再加指令名即可调用指令。除此之外，本系列脚本的指令还可以以 . 为前缀，以适配安装了聊天窗静默插件的服务器。

以下是一些正确调用指令的例子：

*   !hud time off 关闭 HUD 中时间的显示
*   /teaminfo 开启/关闭玩家队伍变更提示
*   .sion 4 0 15 开启多特控制并按指定参数执行功能

# 配置文件

配置文件会在你安装 MOD 后第一次启动本地房间生成，配置文件目录为 left4dead2/ems/linge。

正常情况下，会有如下 3 个文件生成：

*   config_xxx.tbl 功能配置文件
    所有 MOD 的功能设定都在此保存，关于其中各种选项的说明请参阅每个 MOD 的说明页。
    文件名中 xxx 为端口号，同一台服务器上不同端口号的房间可以使用不同的配置文件。本地开房时端口号默认为 27015。
*   admins_simple.ini 管理员 SteamID 列表
    它的文件名可以在 config_xxx.tbl 修改。
*   playerslist.tbl 加入过服务器的玩家列表
    默认不会记录加入过的玩家，如果需要请在 config_xxx.tbl 中开启。

# 权限管理

单人游戏或者本地开房，房主都可直接使用所有指令，其它玩家要使用管理员指令需手动设置。也可以在配置文件中关闭权限管理，这样任何玩家都能使用所有指令。

## 设置管理员

如需设置其他玩家为管理员，则需获取其 SteamID。在游戏中打开控制台输入 status 并回车，在回报的文本中，类似于 `STEAM_1:0:64877973` 的便是 SteamID。
将这个 ID 写入到配置文件 `left4dead2/ems/linge/admins_simple.ini` 中，游戏回合重新开始即可生效。

## 共享 Sourcemod 的管理员列表

你可以通过创建软链接来共享脚本与 Sourcemod 插件平台的管理员列表，创建前请先删除已有的 left4dead2/ems/linge/admins_simple.ini。

    # 在 left4dead2 目录下执行指令
    # Windiws 下 打开命令提示符 CMD 创建软链接
    mklink "ems/linge/admins_simple.ini" "addons/sourcemod/configs/admins_simple.ini"
    # Linux 下 Shell 创建软链接
    ln -s "addons/sourcemod/configs/admins_simple.ini" "ems/linge/admins_simple.ini"

硬链接也是可以的，只要你明白自己的需求。

**注意：对于本 MOD 而言，只要玩家 SteamID 能在该文件中搜索到，那么就会判断为是管理员**，即便这段 ID 在配置文件中被注释了（懒得写判断）。