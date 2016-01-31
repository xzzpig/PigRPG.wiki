### 聊天系统
-------

- 聊天频道
  - 说明:允许玩家设置所处 `聊天频道` 和接受某 `聊天频道` 内容
  - 频道内容:
    - 全体
    - 世界
    -  ~~队伍~~ 
    - 好友
    - 私聊
      > 在聊天栏中以 **@`玩家` ** 开头发起与该玩家的 `私聊` ( **非命令** )
		
- 聊天限制
  - 屏蔽关键字
    - 相关命令: `pr`   `chat`   `mute`   `ban`  [关键字]
- 玩家禁言
  - 相关命令: `pr`   `chat`   `mute`  [玩家] < `true` | `false` >
- 全体禁言
  - 相关命令: `pr`   `chat`   `muteall`  < `true` | `false` >
- 相关命令
  -  `pr`   `chat`   `setaccept`  打开设置接受聊天频道列表
  -  `pr`   `chat`   `change`     打开选择聊天频道列表
  -  `pr`   `chat`   `self`       进入私聊频道
  -  `pr`   `chat`   `ban`  [关键字] 屏蔽含 `关键字` 聊天
  -  `pr`   `chat`   `mute`  [玩家] < `true` | `false` > 设置 `玩家` 禁言
  -  `pr`   `chat`   `muteall`  < `true` | `false` > 设置群体玩家禁言
  -  `pr`   `chat`   `broad`  [公告] 用Boss血条发送广播
    > 空格用 _ 替代
