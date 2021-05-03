# 配置文件
本插件自 `v1.0.5` 起开始带有单独的配置文件

自 `v1.0.6` 起配置方式发生了一些变化

可以通过调整配置文件修改一些插件中可调的数据

配置文件位于: `${服务器根目录}/plugins/UltimateGenerators/config.properties`

## 旧版配置文件

`v1.0.5` 版本的配置文件的配置方式和传统的 spigot插件 配置文件配置方式出入不大

唯一的区别是: 配置文件的格式是 `properties` 而不是 `yaml`

## 新版配置文件

`v1.0.6` 及以后版本的配置文件的配置方式异于传统 spigot插件 配置文件配置方式

新的配置文件加载原理是: 

1. 在 `config.properties` 中检索配置项, 如果找到有效的配置就使用该配置
2. 如果在 `config.properties` 中找不到指定的配置项, 会读取默认配置

因此只需要参照下表将配置写进 `config.properties` 即可

添加进配置文件的配置项及内容会覆盖插件内部的默认配置

## 普通配置项

| 配置项                                            | 介绍                                                         | 数据类型 | 默认值 |
| ------------------------------------------------- | ------------------------------------------------------------ | -------- | ------ |
| enable-update-notification                        | 是否在插件启动时检查更新                                     | boolean  | false  |
| update-check-timeout                              | 联网检查更新的超时时长 (单位: ms)                            | int      | 9000   |
| show-machine-indicator                            | 是否在机器面板中显示机器信息                                 | boolean  | true   |
| magnesium-salt-require-zinc-dust                  | 合成 `镁盐` 是否需要 `锌粉`                                  | boolean  | false  |
| generation-per-crystal                            | `末影水晶发电机` 每多连接一个水晶增加的发电量                | int      | 128    |
| warning-crystal-number                            | 使 `末影水晶发电机` 正常工作的最大水晶连接数                 | int      | 9      |
| reinforced-rainbow-glass-twinkling-delay-in-ticks | `强化彩虹玻璃` 闪烁的频率 (单位: tick)                       | int      | 40     |
| reinforced-rainbow-glass-twinkling-randomly       | 是否开启 `强化染色玻璃` 的随机闪烁 (如果插件产生lag, 请优先考虑关闭此项) | boolean  | true   |
| reinforced-rainbow-glass-crafting-number-on-once  | 一次能合成的 `强化染色玻璃` 个数, 增加此项来减少 `彩虹反应器` 的建造难度, 请勿设为小于 0 的数 | int      | 1      |
| glass-electricity-transmitter-crafting-number-on-once | 一次能合成的 `电力传递器` 个数, 增加此项来减少 `电力传递器` 的大量制作难度, 请勿设为小于 0 的数 | int | 12 |

## 隐藏配置项

> 此功能在 `v1.0.6` 及以后版本中由于配置文件加载方式改变而变得无用, 因此可以将 `隐藏配置项` 看作 `普通配置项`

| 配置项                       | 介绍                                                 | 数据类型 | 内部默认值 |
| ---------------------------- | ---------------------------------------------------- | -------- | ---------- |
| hide-author-name-in-category | 是否关闭在粘液科技指南书中分类图标上的作者署名的显示 | boolean  | false      |

