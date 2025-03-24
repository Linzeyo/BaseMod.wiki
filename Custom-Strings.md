# 自定义字符串
为了将所有卡牌、遗物、能力、事件、UI等文本集中到一个地方，方便其他模组制作者阅读，或方便将你的模组翻译成游戏加载的字符串，你需要从一个JSON文件中加载字符串。

# API
`loadCustomStringsFile(Class class, String filePath)` - 只在`EditStringsSubscriber`中获取的`receiveEditStrings`回调中调用此方法，否则你的关键字可能无法正确初始化。

`class` - 应该是你正在使用的字符串类型的类文件。完整的字符串列表可以在下面找到。

`filePath` - 你的JSON文件的路径。

然后，你可以通过调用`CardCrawlGame.languagePack.get(StringType)(myKey)`来获取包含你的字符串的对象。
将(StringType)替换为正确的类型。

# 字符串类型列表

```
MonsterStrings
PowerStrings
CardStrings
RelicStrings
EventStrings
PotionStrings
CreditStrings
TutorialStrings
KeywordStrings
ScoreBonusStrings
CharacterStrings
UIStrings
OrbStrings
RunModStrings
BlightStrings
AchievementStrings
```

# 示例

```java
@Override
public void receiveEditStrings() {
    BaseMod.loadCustomStringsFile(RelicStrings.class, "example_mod/localization/ExampleModRelicStrings.json");
    // 加载包含你的遗物名称、描述和风味文本的字符串。
}
```

```java
private static CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(myCardID);
// 通过卡牌ID从你的CardStrings获取卡牌的名称和描述。
```