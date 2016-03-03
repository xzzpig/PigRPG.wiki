### RPG系统
-------

#####RPG地图
- 说明:类似于RPG游戏中野外
- 可在`rpgworld.yml`-`enableworld`设置开启世界
- RPG区域
  - 在RPG地图中自动生成不同等级区域
  - 离出生点(spawn)越远,等级越高
  - 区域内会随机自动生成对应等级的RPG怪物
  - 区域群系名称可在`rpgworld.yml`-`biomename`设置
  - 等级间隔可在`rpgworld.yml`-`levelpart`设置

#####RPG等级
- 经验获取模式
  - normal:获取全部杀怪获得的经验
  - single:单独设置杀死生物所造成的经验,设置后重启会自动生成
- 可设置等级差大于何值时经验减半|无经验(-1为不限制)

#####RPG职业
- 说明:同多数RPG游戏中的职业(自定义)
- 默认职业default(无)
- 可设置不同等级段的HP,MP,物理攻击、防御,魔法攻击、防御
- 可设置最大等级,前置职业
- 可自行添加新职业

#####RPG怪物
- 说明:可自定义生物
- 内容
  - 名称
  - 品质
    - 说明:区分生物不同品质
    - 内容
      - 名称
      - 显示颜色
      - 特殊效果个数
    - 可通过`mob.yml`-`mobquality`添加|更改
    - 默认

> mobquality:  
> __BOSS:  
> ____name: BOSS  
> ____color: d  
> ____powernumber: 5  
> __Ghost:  
> ____name: "\u901a\u7075"  
> ____color: c  
> ____powernumber: 4  
> __Damond:  
> ____name: "\u94bb\u77f3"  
> ____color: '9'  
> ____powernumber: 3  
> __Gold:  
> ____name: "\u9ec4\u91d1"  
> ____color: '6'  
> ____powernumber: 2  
> __Cream:  
> ____name: "\u7cbe\u82f1"  
> ____color: a  
> ____powernumber: 1  
> __Common:  
> ____name: "\u666e\u901a"  
> ____color: f  
> ____powernumber: 0  

  - 攻击
  - 防御
  - ~~特殊效果~~
- 随机怪物
  - 说明:RPG地图中随机生成的RPG怪物
  - 内容
    - 等级:所在`RPG区域`等级+0~5以内的随机值
    - 名称:默认[品质]怪物名称-Lv<等级>,可在`mob.yml`-`custom_displayname`设置
    - HP、攻击力、防御力:`mob.yml`-`calculate`设置