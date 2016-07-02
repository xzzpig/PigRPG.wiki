### 命令帮助

***
#### 总命令:`PigRPG` **`pigrpg.command.*`**
#### 好友系统:`pr``friend` **`pigrpg.command.friend.*`**
- `pr` `friend` `list` _打开好友列表_ **pigrpg.command.friend.list**
- `pr` `friend` `del` _处理好友删除请求_ **pigrpg.command.friend.other**
  - `pr` `friend` `del` `accept` _接受好友删除请求_ **pigrpg.command.friend.other**
  - `pr` `friend` `del` `deny` _拒绝好友删除请求_ **pigrpg.command.friend.other**
- `pr` `friend` `accept` _接受好友请求_ **pigrpg.command.friend.other**
- `pr` `friend` `deny` _拒绝好友请求_ **pigrpg.command.friend.other**

#### 交易系统:`pr` `trade` **`pigrpg.command.trade`**
- `pr` `trade` `accept` _接受交易请求_ **pigrpg.command.trade**
- `pr` `trade` `deny` _拒绝交易请求_ **pigrpg.command.trade**

#### 拍卖系统:`pr` `sale` **`pigrpg.command.sale.*`**
- `pr` `sale` `list` _打开拍卖行_ **pigrpg.command.sale.list**
- `pr` `sale` `sell` _ 出售手中物品到拍卖行_ **pigrpg.command.sale.sell**

#### 传送系统:`pr` `tel` **`pigrpg.command.teleport.*`**
- `pr` `tel` `list` _打开传送列表_ **pigrpg.command.teleport.list**
- `pr` `tel` `setwarp` _ 设置warp_ **pigrpg.command.teleport.setwarp**

#### 计分板系统:`pr` `score` **`pigrpg.command.score.*`**
- `pr` `score` `show` _设置是否显示计分板_ **pigrpg.command.score.show.self & pigrpg.command.score.show.other**
#### 签到系统:`pr` `sign` **`pigrpg.command.sign.*`**
- `pr` `sign` `signin` _今日签到_ **`pigrpg.command.sign.signin`**
- `pr` `sign` `list` _打开签到GUI_ **`pigrpg.command.sign.list`**
- `pr` `sign` `gift` _领取签到奖励_ **`pigrpg.command.sign.gift`**