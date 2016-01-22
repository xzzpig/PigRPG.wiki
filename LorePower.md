### Lore效果
| 效果 		| 效果名称 	| 参数 						| 参数是否必须 	| PS 					|
|:----------:|:----------:|:----------:|:----------:|:----------:|
| Arrow 	| 发射箭矢 	| amount: [整数_发射数目] 	| 否 			| 默认1 				|
|			|			| range: [整数_发射几率] 		| 否 			| 默认100,无需加% 		|
| Command 	| 执行命令 	| command: [文本_命令] 		| 是 			| 可用 </player/>代替使用玩家ID,无需加/ |
|			|			| op:[true/false] 			| 否 			| 是否让玩家以op身份执行 	|
|			|			| temppremission: [文本_权限] | 否 			| 在执行时添加零时权限 	|
| Consume 	| 使用消耗 	| consume: 0 				| 是 			| 必须添加该参数 			|
| Cooldown 	| 使用冷却 	| time: [整数_时间] 			| 是 			| time单位:毫秒 			|
| Effect 	| 粒子效果 	| effect: [文本_粒子效果] 	| 是 			| effect可用/pr list effect 获取 |
| Fireball 	| 发射火焰弹 | amount: [整数_发射数目] 	| 否 			| 默认1 				|
|			|			| range: [整数_发射几率] 		| 否 			| 默认100,无需加% 		|
| Flame 	| 点燃目标 	| target: [point/self] 		| 否 			| 默认target,point:准星指向的生物,self:自己 |
|			|			| time: [整数_点燃时间] 		| 是 			| 单位:毫秒 				|
|			|			| chance: [整数_点燃几率] 	| 否 			| 默认100 				|
|			|			| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Knockup 	| 击飞 		| power: [整数_力度] 		| 是 			|						|
|			|			| chance: [整数_点燃几率] 	| 否 			| 默认100 				|
|			|			| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Lightning | 落雷 		| target: [point/self] 		| 否 			| 默认point,point:准星指向的生物,self:自己 |
|			|			| chance: [整数_落雷几率] 	| 否 			| 默认100 				|
|			|			| distance: [整数_point距离]	| 否 			| 默认10,point生物最远距离 |
| Potion 	| 药水效果 	| target: [point/self] 		| 否 			| 默认self 				|
|			|			| time: [整数_效果时间] 		| 是 			| 单位:毫秒 				|
|			|			| level: [整数_效果等级] 		| 是 			|						|
|			|			| chance: [整数_几率] 		| 否 			| 默认100 				|
|			|			| distance: [整数_point距离]	| 否 			| 默认10 				|
| Rumble 	| 击飞 		| power: [整数_力度] 		| 是 			|						|
|			|			| distance: [整数_距离] 		| 否 			| 默认10 				|
|			|			| chance: [整数_几率] 		| 否 			| 默认100 				|
| Sound 	| 播放音效 	| target: [point/self] 		| 否 			| 默认self 				|
|			|			| sound: [文本_音效] 		| 是 			| 可用/pr list sound 获取 |
|			|			| distance: [整数_point距离]	| 否 			| 默认10 				|
| Teleport 	| 传送 		| target: [point/self] 		| 否 			| 默认self 				|

