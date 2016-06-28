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
- [职业](https://github.com/xzzpig/PigRPG/wiki/RPG)
- [RPG等级](https://github.com/xzzpig/PigRPG/wiki/RPG)
- 计分板系统[NEW]
  - 在 `config.yml` 中配置
  - 可使用[自定义参数](https://github.com/xzzpig/PigRPG/wiki/Vars)
  - eg.  
scores:  
　　HP: "&4&l< /currenthealth/>/</maxhealth/>"  
　　EXP: "&3< /exp/>|</rpgexp/>"  
　　Level: "&3< /level/>|</rpglevel/>"  
-  ~~技能~~ 