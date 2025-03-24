Basemod 提供了一个功能，让你可以设置“规则”来改变卡片的发光颜色。若存在多个规则，或者卡片本身的发光颜色已被修改为非标准颜色，系统会自动将发光颜色平均分配给所有颜色，从而使玩家能够看到所有效果。

这些规则是非托管的。一旦你将它们添加到列表中，它们就会一直存在于游戏中，直到你自己将它们从列表中移除，或者重新启动游戏。

要添加规则，只需将一个 `GlowInfo` 的实例传递给 `CardBorderGlowManager.addGlowInfo`。可以通过 lambda 表达式轻松完成，如下所示：

```java
CardBorderGlowManager.addGlowInfo(new CardBorderGlowManager.GlowInfo() {
    @Override
    public boolean test(AbstractCard card) {
        // 如果卡片满足此规则则返回 true，否则返回 false
    }

    @Override
    public Color getColor(AbstractCard card) {
        // 返回一个用于着色的 Color 实例，例如 Color.WHITE.cpy().
    }

    @Override
    public String glowID() {
        // 返回一个用于标识此发光效果的唯一字符串
        // 建议遵循常见的模组命名规范，比如 "modname:name"
    }
});
```

除了这些方法之外，该类还提供了一个名为 `priority` 的变量，会影响不同颜色在卡片上出现的顺序。

由于添加发光效果是永久性的，因此对于如何处理需要权衡。对于一般的规则类效果（例如，你有一种特殊的卡片类型，当满足特定条件时会发出粉色光），你可以在模组初始化后调用 `.addGlowInfo`。

对于任何临时发光效果，则需要在之后调用 `CardBorderGlowManager.removeGlowInfo`。此方法接收一个 `GlowInfo` 实例来直接移除对应实例，或者接收一个 ID 来移除对应信息（如果存在）。

你还可以通过调用 `CardBorderGlowManager.getGlowInfo` 来获取一个已存在的规则信息。