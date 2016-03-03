### 玩家系统
-------

- 玩家属性
  - 说明:使玩家具有更多特殊属性
  - 内容
    - HP
    - MP
    - 物攻
    - 物防
    - 魔攻
    - 魔防
- [装备系统](https://github.com/xzzpig/PigRPG/wiki/Equip)
- 称号系统
  - 使用 [装备](https://github.com/xzzpig/PigRPG/wiki/Equip)( `称号` )实现
    - 称号名称为装备的名称
  - 使用 [装备效果](https://github.com/xzzpig/PigRPG/wiki/LorePower )( `Prefix` )实现
    - 称号名称为 `效果参数` </prefix/>
- RPG等级
  - 经验获取模式
    - normal:获取全部杀怪获得的经验
    - single:单独设置杀死生物所造成的经验,设置后重启会自动生成
  - 可设置等级差大于何值时经验减半|无经验(-1为不限制)
- 计分板系统
  - 在 `score.yml` 中配置
  - 可使用[自定义参数](https://github.com/xzzpig/PigRPG/wiki/Vars)
  - eg.  
scores:  
__HP: "&4&l< /currenthealth/>/</maxhealth/>"  
__EXP: "&3< /exp/>|</rpgexp/>"  
__Level: "&3< /level/>|</rpglevel/>"  
-  ~~技能~~ 