###Config.yml文件说明
######注意:请不要直接复制，由于显示问题，这里的＜、／、／、＞等符号为全角符号
***
pigrpg:  
　　debuger:false`是否显示Debug信息`  
　　enable:`选择启用的系统`  
　　　　RCList: true`右键菜单`  
　　　　Friend: true`好友系统`  
　　　　Trade: true`玩家交易系统`  
　　　　Sale: true`拍卖行系统`  
　　　　Teleport: true`传送系统`  
　　　　Score: true`计分板系统`  
　　rclist:`右键菜单设置`  
　　　　cancel: true`右键时是否取消其他动作(如 丢鸡蛋)`  
　　playerinfo:`设置显示的玩家信息(如在右键菜单中)`  
　　　　type: auto`可选 auto -插件自动生成;custom -自定义`  
　　　　custom:`自定义玩家信息,变量可在页面`[Vars](https://github.com/xzzpig/PigRPG/wiki/Vars)`中查询`  
　　　　- 名称:＜／id／＞  
　　　　- 位置:＜／world／＞(＜／x／＞,＜／y／＞,＜／z／＞)  
　　　　- 等级:＜／level／＞  
　　　　- OP:＜／op／＞  
　　　　- 允许飞行:＜／fly／＞  
　　teleport:`传送系统设置`  
　　　　warp:  
　　　　　　enable: true`允许warp传送`  
　　　　friend:`好友传送`  
　　　　　　enable: true`允许好友传送`  
　　　　　　overworld: true`允许好友传送跨世界`  
　　　　　　allworld: true`允许所有世界的好友传送`  
　　　　　　enableworld:`允许指定世界的好友传送(好友所在世界)`  
　　　　　　- world  
　　　　cooldown: 5000`传送冷却时间`  
　　score:`计分板系统设置`  
　　　　autofresh: true`自动刷新计分板`  
　　　　freshtime: 1000`自动刷新频率(毫秒)`  
　　　　head: §6§l[PigRPG]`计分板标题`  
　　　　scores:`计分板内容`  
　　　　- '&4&lHP:＜／currenthealth／＞/＜／maxhealth／＞'  
　　　　- '&3Level:＜／level／＞'  
　　　　- '&3EXP:＜／exp／＞'  