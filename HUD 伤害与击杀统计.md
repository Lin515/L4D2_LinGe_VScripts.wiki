# MOD说明

实现了各种伤害数据与击杀的统计。HUD 会在所有人的屏幕上显示排行榜，以及时间、服务器名(hostname)、玩家人数等。
HUD 默认显示当前回合时间，要显示世界时间需要安装辅助插件。

## 指令

* !save hud 或者 !saveconfig hud
  保存 HUD MOD 的功能设定到配置文件。
* !hud 或者 !hud all 打开/关闭所有 HUD
  !hud time 打开/关闭时间显示
  !hud players 打开/关闭人数统计显示
  !hud hostname 打开/关闭服务器名显示
* !rank n 设置 HUD 排行榜显示 n 人
  最多显示 8 人，如需关闭则使用 !rank 0。
* !hd 立即输出排行榜
* !hd auto n 每隔 n 秒自动输出一次排行榜
  若 n=0，则只在回合结束时自动输出；若 n<0，则彻底关闭自动输出。
* !hd player n 聊天窗排行榜最多显示 n 人
  该设置同时影响 Tank 的伤害统计。 若 n<=0，则会彻底关闭聊天窗排行榜、Tank 伤害统计的显示。
* !thi n 设置友伤即时提示
  0:关闭 1:服务器公开式 2:仅双方可见

## 配置

* HUDShow
  * all 所有 HUD 元素显示的总开关
  * time 是否显示时间
  * hostname 是否显示服务器名
  * versusNoHUDRank 对抗模式下是否永远不显示排行榜
  * players 是否显示人数统计
  * playersStyle 人数统计的显示风格
    0:根据当前游戏模式自动选择普通或对抗风格
    1:普通风格 活跃：x 摸鱼：x 空位：x
    2:对抗风格 生还：x vs 特感：x
* hurt
  * teamHurtInfo 友伤即时提示
  * autoPrint 每间隔多少秒输出一次聊天窗排行榜
  * HUDRank HUD 排行榜最多显示多少人，范围0~8
    HUD 排行榜不显示 BOT 数据。
  * chatRank 聊天窗排行榜最多显示多少人，无上限
    聊天窗排行榜显示 BOT 数据。
  * rankTitle HUD 排行榜的标题
  * rankStyle/chatStyle 设置 HUD 排行榜、聊天窗排行榜的内容
    rankStyle 默认为 `{ksi}/{kci}`
    chatStyle 默认为 `特:{ksi}({si}伤害) 尸:{kci} 黑:{atk} 被黑:{vct}`
    将以下关键字以 `{ }` 包裹，其字段就会被自动替换为对应的数据。
    * si 对特感伤害
    * atk 累计友伤
    * vct 受到的累计友伤
    * ksi 击杀的特感数量
    * kci 击杀的小丧尸数量
* textHeight HUD 中一行文字的高度
* position 设置各 HUD 模块的相对左上的显示位置
  * players_x,y 玩家数量的坐标
  * hostname_x,y 服务器名的坐标
  * time_x,y 时间的坐标
  * rank_x,y 排行榜的坐标