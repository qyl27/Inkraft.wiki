# 添加故事
用 Inky 或者其他的 ink 编辑软件编辑，然后导出到 Json，并将导出的 Json 文件放置于数据包的 `data/<命名空间>/inkraft/stories` 文件夹下，导出的 Json 文件名必须满足以 `.ink.json` 结尾。

# 游戏内使用
在游戏内使用命令开始和继续故事。

## 开始故事
`/inkraft start <Ink 文件的相对 ResourceLocation> [是否以 Debug 模式运行]`  
**Debug 模式影响 Ink 脚本获取的运行环境。**

### 强制为其他玩家开始故事
`/inkraft start <Ink 文件的相对 ResourceLocation> [玩家选择器] [是否以 Debug 模式运行]`  

## 继续故事
`/inkraft continue <继续令牌> [选项序号]`  
**继续令牌是存储在玩家身上的一个 UUID，用于防止玩家多次点击相同选项造成的混乱。**  
**选项序号从 0 开始。**

### 强制继续其他玩家的故事
`/inkraft continue <继续令牌> [玩家选择器] [选项序号]`  

## 清除故事上下文状态
`/inkraft clear [玩家]`  

## 检查 Inkraft 版本
`/inkraft version`  
