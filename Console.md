# 开启

使用 `` ` `` 键打开控制台。控制台必须在 BaseMod 的游戏内模组配置中启用。键绑定也可以在配置中更改。

# 命令

## 卡组修改
* `deck add [id] {cardcount} {upgrades}` 将卡牌添加到卡组中（可选：整数，表示要添加此卡牌的次数）（可选：整数，表示升级次数）
* `deck remove [id]` 从卡组中移除卡牌
* `deck remove all` 从卡组中移除所有卡牌

## 战斗中
* `draw [num]` 抽牌
* `energy add [amount]` 获得能量
* `energy inf` 切换无限能量
* `energy remove [amount]` 失去能量
* `hand add [id] {cardcount} {upgrades}` 将卡牌添加到手牌中（可选：整数，表示要添加此卡牌的次数）（可选：整数，表示升级次数）
* `hand remove all` 消耗所有手牌
* `hand remove [id]` 从手牌中消耗卡牌
* `kill all` 杀死当前战斗中的所有敌人
* `kill self` 杀死你的角色
* `power [id] [amount]` 显示一个目标瞄准器，将指定数量的效果应用于玩家或敌人

## 战斗外
* `fight [name]` 与指定的敌人进入战斗
* `event [name]` 开始指定名称的事件

## 任何时候
* `gold add [amount]` 获得金币
* `gold lose [amount]` 失去金币
* `info toggle` 切换 Settings.isInfo
* `potion [pos] [id]` 在指定位置（0, 1 或 2）获得指定药水
* `hp add [amount]` 回复指定量的生命值
* `hp lose [amount]` 失去指定量的生命值
* `maxhp add [amount]` 增加最大生命值
* `maxhp remove [amount]` 减少最大生命值
* `debug [true/false]` 设置 `Settings.isDebug`
## 遗物
* `relic add [id]` 生成遗物
* `relic list` 记录所有遗物池
* `relic remove [id]` 失去遗物

## 解锁
* `unlock always` 在死亡时总是获得解锁
* `unlock level [level]` 设置获得的解锁为指定级别

## 幕
* `act boss` 将你直接带到当前幕的Boss房间
* `act [actname]` 将你带到指定幕的开始

## 通往第四幕的钥匙
* `key add [color | all]` 将对应的钥匙添加到当前运行中
* `key lose [color | all]` 从当前运行中移除对应的钥匙

## 历史
* `history random` 随机给予你当前角色的一次成功运行的遗物和卡组
* `history last` 给予你当前角色的上一次成功运行的遗物和卡组

# 添加你自己的命令
这需要两件事：一个处理你的命令的类，以及一个未占用的键来在控制台中触发它。

## Java 类
所有命令必须是抽象类 basemod.devcommands.ConsoleCommand 的扩展。该类在构造函数中有一些参数，这些参数可以处理你的命令。注意，这些参数都不是强制的，且都有默认值。
```java
public class YourCommand extends ConsoleCommand {
    public YourCommand() {
        maxExtraTokens = 2; // 可以在这个命令后面添加的额外单词数。如果未指定，maxExtraTokens = 1。
        minExtraTokens = 0; // 必须在这个命令后面添加的额外单词数。如果未指定，minExtraTokens = 0。
        requiresPlayer = true; // 如果为 true，表示此命令只能在运行期间执行。如果未指定，requiresplayer = false。
        simpleCheck = true;
        /**
         * 如果此标志为 true 并且您没有实现自己的逻辑覆盖命令语法检查函数，它会检查输入的内容是否在您指定的选项中。
         * 请注意，这仅适用于控制台的自动完成功能，对命令执行时的行为没有影响！
         * 如果未指定，simpleCheck = false。
        */

        
        followup.put("whateveryouwantmetobebaby", YourSecondCommand.class);
        /**
         * 这样做会将此单词作为当前命令的可能后续单词，并将其传递给 YourSecondCommand。
         * 您可以根据需要添加任意多个。
        */
    }
    ...
}
```

每个命令都必须包含 `void execute(String[] tokens, int depth)` 方法。
* tokens 是在 devconsole 中的整个输入，按 `/\s/`（空格）分割。
* depth 是当前在 tokens 中的位置索引。
  例如，`tokens[depth]` 是在引导命令后的第一个单词。

此方法包含命令的语法检查以及实际执行的操作。
对于过渡命令，`execute(...)` 通常只调用 `errorMsg();`

您还可以覆盖以下方法：
* `ArrayList<String> extraOptions(String[] tokens, int depth)`
* `void errorMsg(String[]? tokens)`

`extraOptions` 返回的内容将在控制台的自动完成功能中显示，以及您在构造函数中添加到 `followup` 的内容。
```java
...
    public ArrayList<String> extraOptions(String[] tokens, int depth) {
        ArrayList<String> result = new ArrayList<>();
        result.add("add");
        result.add("lose");
        
        if(tokens[depth].equals("add") || tokens[depth].equals("lose")) {
            complete = true;
            /**
             * 将 complete 设置为 true 会在自动完成窗口中显示“Command is complete”。
             * 如果构造函数中的 "simpleCheck = true" 并且您没有额外的逻辑，这不是必须的！
            */
        }
        
        return result;
    }
...
```
这将在控制台识别您想访问命令时显示 `add` 和 `lose` 的自动完成选项。

`errorMsg()` 是在 `execute(...)` 中显示错误消息的标准化方法。
与上述 `extraOptions(...)` 中显示的选项相匹配的错误消息示例如下：
```java
    @Override
    public void errorMsg() {
        DevConsole.couldNotParse();
        DevConsole.log("options are:");
        DevConsole.log("* add [amt]");
        DevConsole.log("* lose [amt]");
    }
```
请注意，此方法必须在您的 execute 中专门调用。

## 注册您的命令
在模组的主文件中，在 receivePostInitialize 中调用以下静态方法：
```java
    public void receivePostInitialize() {
        ...
        ConsoleCommand.addCommand("yourphrasehere", YourCommand.class);
        ...
    }
```
您在此处使用的关键字只能包含字母和冒号。如果关键字已被占用或无效，basemod 将不会注册您的命令并在 BaseMod 日志窗口中打印错误消息，但不会导致游戏崩溃。