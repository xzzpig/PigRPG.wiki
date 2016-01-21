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
