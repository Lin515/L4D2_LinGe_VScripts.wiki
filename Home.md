# 指令

通过在聊天窗发送消息，以 ! 或 / 为前缀，再加指令名即可调用指令。除此之外，本系列脚本的指令还可以以 . 为前缀，以适配安装了聊天窗静默插件的服务器。

## 基础指令

* !save 或 !saveconfig 保存所有功能设定到配置文件
* !lshelp 查看所有指令的简单说明
* !teaminfo 打开或关闭玩家连接、加入阵营、闲置的聊天窗提示

## 权限管理

默认情况下，所有人都可以直接使用所有指令，若要限制权限，不希望其他人随意更改 MOD 的运行参数，则可以修改配置文件[开启权限管理](#admin)。开启后，单人游戏或者本地开房，房主仍然可直接使用所有指令，而其它玩家要使用管理员类指令需手动添加其 SteamID 到管理员列表文件中。

如需设置其他玩家为管理员，则需获取其 SteamID。在游戏中打开控制台输入 status 并回车，在回报的文本中，类似于 `STEAM_1:0:64877973` 的便是 SteamID。
将这个 ID 写入到配置文件 `left4dead2/ems/linge/admins_simple.ini` 中，游戏回合重新开始即可生效。

# 配置文件

配置文件会在你安装 MOD 后第一次启动本地房间生成，配置文件目录为 `left4dead2/ems/linge`。
正常情况下，会有如下 3 个文件生成：
*   config_xxx.tbl 功能配置文件
    所有 MOD 的功能设定都在此保存，关于其中各种选项的说明请参阅每个 MOD 的说明页。
    文件名中 xxx 为端口号，同一台服务器上不同端口号的房间可以使用不同的配置文件。本地开房时端口号默认为 27015。
*   admins_simple.ini 管理员 SteamID 列表
    它的文件名可以在 `config_xxx.tbl` 修改。文件名之所以默认为 `admins_simple.ini`，是因为可以通过创建文件软连接来直接使用 SourceMod 的管理员列表，如果你不了解 SourceMod 或者软链接，则可以忽略。
*   playerslist.tbl 加入过服务器的玩家列表
    默认不会记录加入过的玩家，如果需要请在 config_xxx.tbl 中开启。

## config_xxx.tbl 基础配置项

### Admin

* enabled 是否启用权限管理，默认关闭
  开启时仅管理员可以使用管理指令，关闭则所有人都可以使用管理指令。
* takeOverAdminSystem 是否接管 AdminSystem 的管理员判断
  若开启则让 AdminSystem 使用本 MOD 的管理员列表。
* adminsFile 管理员 SteamID 列表文件位置

### Base

* isShowTeamChange 是否显示玩家连接、加入阵营、闲置的聊天窗提示
* recordPlayerInfo 是否记录加入过服务器玩家的 SteamID，默认关闭
  所记录的信息会保存到 playerslist.tbl。

# 辅助插件

辅助插件不是必须的，它提供了两个功能，如果对于你来说用不到可以不安装插件。

1.  为 HUD 提供世界时间
    HUD 上默认显示本回合用时，因为求生的脚本系统没有提供能获取到世界时间的 API。安装插件后 HUD 上就会显示世界时间。
2.  玩家发出 “看” 语音指令的时候，触发主动标记
    求生默认设定下 z、x 键 可以打开人物的语音菜单，当发出 z 键菜单里 “看” 这个语音指令时，辅助插件可以捕获到这个动作，然后触发主动标记。
    这对所有人都是有效的，进入房间的其他玩家不需要绑定按键也能直接用主动标记功能。
    将控制台变量 `linge_look_ping` 设置为 0 可以单独关闭这个功能。

要安装辅助插件，请进入 [GitHub](https://github.com/Lin515/L4D2_LinGe_VScripts/releases) 或者 [Gitee](https://gitee.com/LinGe515/L4D2_LinGe_VScripts/releases) 下载 `LinGe_VScripts.zip`，将压缩包中 `addons` 下的文件解压到 `left4dead2/addons` 目录下，然后在游戏启动项中加入 `-insecure`。