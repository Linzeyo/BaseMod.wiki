# 自定义可保存

当你需要在卡牌或遗物上存储一个值，在运行中进行保存和加载时，该值不是遗物的 `counter` 值或卡牌的 `misc` 值时，你可以使用自定义可保存来完成此操作。

# API

`CustomSavable<Object>` - 在你希望保存值的类中实现此接口，并指定你想要保存的对象类型。

# 示例

```java
public class MyCustomBottleRelic extends CustomRelic implements CustomBottleRelic, CustomSavable<Integer>
{
    private AbstractCard card;
    // 你希望保存的字段值。

    @Override
    public Integer onSave()
    {
        return AbstractDungeon.player.masterDeck.group.indexOf(card);
        // 返回卡牌在你牌组中的位置。AbstractCard 不能被序列化，所以我们使用 Integer 代替。
    }

     @Override
    public void onLoad(Integer cardIndex)
    {
    // onLoad 会在加载游戏时自动获取在 onSave 中保存的 Integer。

        if (cardIndex == null) {
            return;
        }
        if (cardIndex >= 0 && cardIndex < AbstractDungeon.player.masterDeck.group.size()) {
            card = AbstractDungeon.player.masterDeck.group.get(cardIndex);
            if (card != null) {
                MyCustomBottledField.inCustomBottle.set(card, true);
                setDescriptionAfterLoading();
            }
        }
        // 使用之前保存的卡牌索引在牌组中搜索卡牌，并将其放入自定义的 SpireField 中。
    }
}
```
如果这些方法没有被调用，尝试将此方法添加到遗物/卡牌代码中：
```java
@Override
public Type savedType()
{
    return new TypeToken</*yourTypeHere*/>(){}.getType();
}
```
如果你的可保存对象不是卡牌、遗物或药水，你必须通过调用 `BaseMod.addSaveField(String key, CustomSavableRaw saveField)` 来注册它。