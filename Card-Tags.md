卡牌可以通过添加任意标签来跟踪卡牌上的标记。

要给卡牌添加标签，请使用 `card.tags.add(TAG)`。  
你可以使用 `card.hasTag(TAG)` 来检查卡牌是否拥有某个标签。

**自从 Slay the Spire 版本 10-04-2018 开始，游戏本体自带了卡牌标签系统。如果你之前在此时间点以前使用了 BaseMod 系统，则需要进行转换。旧的 BaseMod 卡牌标签系统仍可向后兼容。**

## 默认标签
Slay the Spire 默认包含以下标签：
• `AbstractCard.CardTags.BASIC_STRIKE`  
• 标有此标签的卡牌在某些事件中（比如 The Vampires 和 Back to Basics）被视作基础 “Strike（打击）” 卡牌。  
• 如果你想让自己的基础打击カード同时兼容 Perfected Strike，那么它应该同时拥有 `BASIC_STRIKE` 和 `STRIKE` 标签。

• `AbstractCard.CardTags.BASIC_DEFEND`  
• 标有此标签的卡牌在诸如 Back to Basics 等事件中被视作基础 “Defend（防御）” 卡牌。

• `AbstractCard.CardTags.STRIKE`  
• 标有此标签的卡牌在 Perfected Strike 中被视作 “Strike”。  
• 如果你想让自己的基础打击卡兼容 Perfected Strike，它应同时拥有 `BASIC_STRIKE` 和 `STRIKE` 标签。

• `AbstractCard.CardTags.HEALING`  
• 标有此标签的卡牌不会在战斗中被随机生成，其目的是防止玩家在对战时通过随机生成治疗或其他形式的元级增益来拖延游戏。

BaseMod 默认包含以下标签：
• `BaseModCardTags.FORM`  
• 标有此标签的卡牌在 “My True Form” 自定义修饰器中会被视作 Demon Form、Wraith Form 和 Echo Form。

```Java
public TestStrike()
{
    super(ID, NAME, IMG, COST, DESCRIPTION, CardType.ATTACK, CardColor.RED, CardRarity.RARE, CardTarget.ENEMY);

    tags.add(CardTags.STRIKE);
    tags.add(CardTags.BASIC_STRIKE);
    ...
}
```

## 自定义标签
你可以像下面这样定义自定义标签：
```Java
public class CustomTags
{
  @SpireEnum public static AbstractCard.CardTags MY_TAG;
  @SpireEnum public static AbstractCard.CardTags MY_OTHER_TAG;
  @SpireEnum public static AbstractCard.CardTags LOOK_AT_ME;
}

// 在某张卡牌中：
tags.add(CustomTags.MY_TAG);
```