Ink 脚本的使用方法参考[官方教程（英文）](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md)。  
本文主要介绍和游戏内元素的集成。  

# 外部函数
在 Ink 脚本的头部使用 `EXTERNAL <函数签名>` 来定义外部函数，外部函数分为系统函数（用于操作游戏引擎）和游戏函数（用于操作游戏世界），并在脚本内调用。在 Inkraft 中，外部函数用于控制游戏内元素，函数名使用 camelCase。  

## 系统函数列表

| 函数签名                                        | 函数说明                                               | 参数说明                                                     | 返回值说明                     |
| ----------------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------ |
| isDebug()                                       | 指示当前正在运行的脚本是否以 Debug 模式运行。          |                                                              | bool，true 代表是 Debug 模式。 |
| isInStory(name)                                 | 【未实装】指示当前执行脚本的玩家是否还在其他故事流中。 | name：代表故事流名称的字符串。                               | bool，true代表是。             |
| setAutoContinue(auto)                           | 当不需要玩家进行选择的时候让故事自动继续。             | auto：true代表自动继续。                                     | bool，true代表成功。           |
| setAutoContinueSpeed(speed)                     | 故事自动继续的速度。                                   | speed：以游戏刻为单位的时间长度。                            | bool，true代表成功。           |
| showVariable(variableName, displayName, isShow) | 显示/隐藏脚本变量。                                    | variableName：变量名字符串；<br />displayName：变量显示名字符串；<br />isShow：true代表显示变量。 | bool，true代表成功。           |

## 游戏函数列表

| 函数签名            | 函数说明                         | 参数说明                                                     | 返回值说明                     |
| ------------------- | -------------------------------- | ------------------------------------------------------------ | ------------------------------ |
| getPlayerName()     | 获取玩家名称。                   |                                                              | string，玩家名称。             |
| runCommand(command) | 以玩家身份无视权限执行游戏命令。 | command：命令字符串。                                        | bool，true代表命令执行成功。   |
| giveItem(id, count) | 给予玩家物品（不支持NBT）。      | id：物品的注册ResourceLocation；<br />count：物品的数量，1 ~ 64的整数。 | bool，true代表物品给予成功。   |
| giveItemStack(tag)  | 给予玩家物品（支持NBT）。        | tag：物品的NBT标签字符串。                                   | bool，true代表物品给予成功。   |
| hasItemStack(tag)   | 检查玩家是否拥有某物品。         | tag：物品的NBT标签字符串。                                   | bool，true代表玩家拥有该物品。 |
| countItemStack(tag) | 检查玩家持有某物品的数量。       | tag：物品的NBT标签字符串。                                   | int，玩家拥有该物品的数量。    |
| takeItemStack(tag)  | 从玩家身上拿走某物品。           | tag：物品的NBT标签字符串。                                   | bool，true代表操作成功执行。   |

**NBT 标签字符串使用时应注意双引号使用反斜杠`\`转义。**

# Tag 命令
已弃用。
