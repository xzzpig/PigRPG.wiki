### Lore效果
- 可通过customlore.yml自定义特殊lore
- 配置内容可见[例子](https://github.com/xzzpig/PigRPG/blob/Aide/PowerLoreExample.yml)
-  `例子说明` (见底部)
- 若同个 `装备效果` 中要同个 `效果` ，可再效果后加上 _xxx(可见 `例子说明` )

#### Lore `效果` 列表
| 效果 		| 效果名称 	| 可用runtime | 参数 						| 参数是否必须 	| PS 					|
|:----------:|:----------:|:----------:|:----------:|:----------:|:----------:|
| Arrow 	| 发射箭矢 	| Damage 		| amount: [整数_发射数目] 	| 否 			| 默认1 				|
|			|			| RightClick 	| range: [整数_发射几率] 		| 否 			| 默认100,无需加% 		|
| Chance 	| 几率取消效果| 所有 			| message: [文本_消息] 		| 是 			| 效果取消文本 (效果说明:有一点几率取消本次本特殊效果,其他效果不影响) |
|			|			|				| chance: [整数_取消几率] 	| 否 			| 默认100,支持计算式 		|
| Command 	| 执行命令 	| RightClick 	| command: [文本_命令] 		| 是 			| 可用 </player/>代替使用玩家ID,无需加/ |
|			|			| Damage,BeDamage | op:[true/false] 		| 否 			| 是否让玩家以op身份执行 	|
|			|			| CloseEC 		| temppremission: [文本_权限] | 否 			| 在执行时添加临时权限 	|
| Condition | 限制条件 	| 所有 			| left: [条件1] 			| 是 			| 可用参数:见下 `条件参数` ,data为int时支持计算式(效果说明:条件成立时允许执行后续效果) |
|			|			|				| right: [条件2] 			| 是 			| 同上 	|
|			|			|				| type: [equal/unequal/less/more] | 否 		| 默认equal,equal:等于,unequal:不等于,less:小于,more:大于 |
|			|			|				| data [str/int] 			| 否 			| 默认str,str:文本,int:整数 |
|			|			|				| message: [文本_禁止文本] 	| 是 			| 条件不成立时所发文本 	|
| Consume 	| 使用消耗 	| Damge,RightClick,BeDamage | consume: 0 	| 是 			| 必须添加该参数 			|
| Cooldown 	| 使用冷却 	| 所有 			| time: [整数_时间] 			| 是 			| time单位:毫秒 			|
| Damage 	| 造成伤害 	| Damage 		| type: [add/set/single/max]| 是 			| add:增加伤害,set:设置伤害,single:直接造成单独伤害,max最大伤害 |
|			|			| RightClick 	| damage: [整数_伤害] 		| 是 			| 增加/设置/造成/最大 的伤害,可用</damage/>代替原伤害,支持计算式(+-*/) |
|			|			| CloseEC 		| range: [整数_范围] 		| 否 			| 默认0,在damage数值基础上取随机伤害范围 |
|			|			| BeDamage 		| distance: [整数_point距离]	| 否 			| 默认10,single造成伤害次数 |
|			|			|				| times: [整数_攻击次数]		| 否 			| 默认1,single造成伤害时所指生物最远距离 |
| Defence 	| 防御 		| BeDamage 		| defence: [整数_防御]		| 是 			| 增加/设置 防御的数值,可用</defence/>代替原伤害,支持计算式 |
|			|			| RightClick 	| type: [add/set] 			| 是 			| add:增加防御,set:设置防御 |
|			|			|				| target: [point/self] 		| 否 			| 默认self 				|
|			|			|				| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| 		 	| 		 	|				| time: [整数_时间] 			| 否 			| 效果持续时间,默认-1(无限),单位:毫秒 			|
| Effect 	| 粒子效果 	| RightClick,Damage,BeDamahe,CloseEC | effect: [文本_粒子效果]| 是 	| effect可用/pr list effect 获取 |
| Fireball 	| 火焰弹  	| Damage 		| amount: [整数_发射数目] 	| 否 			| 默认1 				|
|			|			| RightClick 	| range: [整数_发射几率] 		| 否 			| 默认100,无需加% 		|
| Flame 	| 点燃目标 	| RightClick 	| target: [point/self] 		| 否 			| 默认target,point:准星指向的生物,self:自己 |
|			|			| Damage 		| time: [整数_点燃时间] 		| 是 			| 单位:毫秒 				|
|			|			| CloseEC 		| chance: [整数_点燃几率] 	| 否 			| 默认100 				|
|			|			| BeDamage 		| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Health 	| 生命  	| RightClick 	| target: [point/self] 		| 否 			| 默认self 				|
|			|			| Damage 		| type: [max/current] 		| 是 			| max:最大生命值,current:当前生命值 |
|			|			| CloseEC 		| type2: [set/add] 			| 是 			|						|
|			|			| BeDamage 		| amount: [整数_数值] 		| 否 			| 可用</health/>代替当前生命值,</maxhealth/>代替最大生命值,</damage/>代表当前伤害,支持计算式 |
| Knockup 	| 击飞 		| RightClick 	| power: [整数_力度] 		| 是 			|						|
|			|			| Damage 		| chance: [整数_点燃几率] 	| 否 			| 默认100 				|
|			|			|				| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Level 	| 等级限制 	| 所有 			| level: [整数_等级] 		| 是 			| 可用</level/>代替当前等级,支持计算式 |
|			|			|				| type: [less/more/equal] 	| 否 			| 默认less,less:低于限制等级是允许,more:高于,equal:等于 |
| Lightning | 落雷 		| RightClick 	| target: [point/self] 		| 否 			| 默认point,point:准星指向的生物,self:自己 |
|			|			| Damage 		| chance: [整数_落雷几率] 	| 否 			| 默认100 				|
|			|			|				| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Message 	| 发送消息 	| Damage,Killed | message: [文本_消息] 		| 是 			| 支持颜色代码,可用参数:见下 `条件参数` |
|			|			| CloseEC 		| target: [point/self] 		| 否 			| 默认self 				|
|			|			| RightClick	| distance: [整数_point距离]	| 否 			| 默认10 				|
| Money 	| 游戏币 	| Damage 		| amount:[整数_数目] 		| 是 			| 可用</money/>代替原金钱数,支持计算式(效果说明:需要iConomy插件) |
|			|			| RightClick	| type:[add/reduce/set/take/has] | 是 		| 默认has,add:增加金钱,reduce:减少,set:设置,take:取走,has:是否拥有(take和has返回否时将禁止这条lore执行) |
|			|			| Killed 		| target: [self/other] 		| 否 			| 默认self,self:自己,other:被攻击者(Damage)/自己(RightClick)/攻击者(BeDamage) |
|			|			| BeDamage 		| message: [文本_消息] 		| 是 			| take/has否时所发给玩家文本 |
| Potion 	| 药水效果 	| Damage 		| target: [point/self] 		| 否 			| 默认self 				|
|			|			| RightClick 	| time: [整数_效果时间] 		| 是 			| 单位:毫秒 				|
|			|			| CloseEC 		| type: [add/remove] 		| 否 			| 默认add,add:增加效果,remove:移除效果 |
|			|			| BeDamage 		| level: [整数_效果等级] 		| 是 			|						|
|			|			|				| chance: [整数_几率] 		| 否 			| 默认100 				|
|			|			|				| distance: [整数_point距离]	| 否 			| 默认10 				|
| Prefix 	| 称号 		| CloseEC 		| prefix: [文本_称号] 		| 是 			|						|
| Premission| 使用权限 	| 所有			| premission: [文本_权限] 	| 是 			| 						|
| Rumble 	| 击飞 		| Damage 		| power: [整数_力度] 		| 是 			|						|
|			|			| RightClick 	| distance: [整数_距离] 		| 否 			| 默认10 				|
|			|			|				| chance: [整数_几率] 		| 否 			| 默认100 				|
| Sound 	| 播放音效 	| Damage 		| target: [point/self] 		| 否 			| 默认self 				|
|			|			| RightClick 	| sound: [文本_音效] 		| 是 			| 可用/pr list sound 获取 |
|			|			|				| distance: [整数_point距离]	| 否 			| 默认10 				|
| Teleport 	| 传送 		| Damage 		| target: [point/self] 		| 否 			| 默认self,定义所要传送的对象 |
|			|			| RightClick 	| type: [jump/loc/entity]	| 是 			| jump:向面相方向传送,loc:传送到指定位置,entity:传送到指向的生物 |
|			|			|				| distance: [整数_距离] 		| 否 			| 默认10 				|
|			|			|				| world: [文本_世界] 		| type为loc时 是 | loc传送的世界,可用参数</world/>代替当前世界 |
|			|			|				| x: [整数_x] 				| 同world 		| loc传送的x坐标 		|
|			|			|				| y: [整数_y] 				| 同world 		| loc传送的y坐标 		|
|			|			|				| z: [整数_z] 				| 同world 		| loc传送的z坐标 		|


#### runtime内容

- RightClick  (右键)
- Damage (攻击生物)
- CloseEC (关闭 [装备栏](https://github.com/xzzpig/PigRPG/wiki/Equip)/物品栏 )
- BeDamage (被生物攻击)

#### 条件参数

- 参数已省略<//>
- Boolean有true和false，可当str使用

| 参数 | 名称 | 返回 |
|:----------:|:----------:|:----------:|
| world | 世界 | str |
| loc | 坐标 | str |
| x | x坐标 | int |
| y | y坐标 | int |
| z | z坐标 | int |
| maxhealth | 最大HP | int |
| currenthealth | 当前HP | int |
| name | 玩家ID | str |
| type | 生物类型 | str |
| fly | 允许飞行 | Boolean |
| exp | 经验值 | int |
| handid | 手中物品ID | int |
| level | 玩家等级 | int |
| gamemode | 游戏模式 | str |
| chatchannel | 聊天频道 | str |
| money | 金钱 | int |
| op | 是否op | Boolean |
| sneak | 是否潜行 | Boolean |

-------


#### 配置说明

customlore:  
  example: #新powerlore  
    matchkey: example #检测文本，即下面form必须含有的文本  
    form: example </var1/> </amount/> </chance/> </distance/> #lore的格式 </xxx/> 标示变量 可在下面show和power内使用  
    show: 这是个例子</var1/>,数目:</amount/>,几率:</chance/>,距离:</distance/> #由插件生成的说明lore  
    level: 0 #选填,默认0,决定lore执行顺序,由小到大排列执行  
    runtime:  #lore的触发时间  
      - RightClick #右键触发  
    needequip:  #触发所需装备  
      - 无  
    power:  #定义lore的特殊效果  
      Arrow:  #发射箭的power  
        amount: </amount/> #power所需的参数  
        range: </chance/>  
      Command:   
        command: deop </player/>  
        op: true  
        temppremission: pr.help  
      Command_2:#重复使用后面加编号   
        command: op </player/>  
        op: true  
        temppremission: pr.help  
      Consume:   
        consume: 0  
      Cooldown:  
        time: 1000  
      Effect:  
        effect: SMOKE  
      Fireball:  
        amount: 3  
      Flame:  
        target: point  
        time: 1000  
        chance: </chance/>  
        distance: </distance/>  
      Knockup:  
        power: 5  
        chance: </chance/>  
        distance: </distance/>  
      Lightning:  
        target: point  
        chance: </chance/>  
        distance: </distance/>  
