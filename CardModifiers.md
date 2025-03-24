# 概述

CardModifiers（卡牌修改器）是可以直接附加到卡牌上以修改其属性的功能。它们与"能力"（Powers）的工作方式类似，都继承自一个抽象类，并提供多个钩子函数支持各种操作。CardModifiers的结构设计让你在扩展类时拥有极大的控制权，既可以实现简单的"+2伤害"效果，也能完成复杂的"消耗金币而非能量"或"下两次打出时造成双倍伤害"等机制。

一个卡牌修改器必须继承`AbstractCardModifier`抽象类，并必须重写`makeCopy()`方法（该方法需返回自身的新实例）。

要为卡牌添加修改器，需使用`CardModifierManager`中的`addModifier()`方法。`CardModifierManager`位于BaseMod的`helpers`包中。

示例：一张卡牌在打出时给自己添加修改器：
```java
	@Override
	public void use(AbstractPlayer p, AbstractMonster m) {
		CardModifierManager.addModifier(this, new ExampleModifier());
	}
```

### 辅助方法文档
完整的方法列表请参阅[CardModifierManager](https://github.com/Linzeyo/BaseMod/blob/master/mod/src/main/java/basemod/helpers/CardModifierManager.java)中的具体方法文档。

### 钩子函数文档
完整钩子函数文档请查看[AbstractCardModifier](https://github.com/Linzeyo/BaseMod/blob/master/mod/src/main/java/basemod/abstracts/AbstractCardModifier.java)页面。

# 标识字符串

与能力、卡牌或遗物不同，CardModifiers在ID字符串处理上有独特设计。由于其开放式的结构，我将唯一标识字符串设为完全可选，甚至通过特定方法支持更动态的实现方式，这取决于程序员的偏好。

基础实现方式是重写`identifier()`方法，然后配合`hasModifier()`和`getModifiers()`方法使用。具体应用场景由你决定。

# 固有修改器

`AbstractCardModifier`提供的某些特性可能更适合作为卡牌固有属性，因为用其他方式实现会比较困难。例如，若想让卡牌在能量不足时始终能用生命值施放，可以使用CardModifier功能，但该修改器需要重写`isInherent()`并返回true，以防止修改器被复制、移除或其他操作。假设在卡牌构造函数中添加的非固有修改器，每次战斗开始时该卡牌加入牌组时都会导致修改器被复制！

# 优先级

与能力系统类似，CardModifiers实现了优先级机制。优先级以整型存储，所有计算都遵循从小到大的优先级顺序。

例如：一个优先级0的修改器在描述中添加"foo"，另一个优先级1的修改器添加"bar"，最终描述将显示为"foobar"。

# 卡牌描述

特别强大的功能是能动态修改描述文本，且不影响卡牌原有的描述处理逻辑。

当调用CardModifier的`modifyDescription()`方法时，会传入卡牌当前的`rawDescription`。你返回的字符串将被游戏用作最终的`rawDescription`并通过`initializeDescription()`解析。如何修改字符串完全由你决定，但需注意常规的卡牌文本格式规则仍然适用。目前`AbstractCardModifier`不直接支持本地化，但可以利用现有的本地化系统。

# 替代消耗

注意：替代消耗功能已移至独立接口。要使用该功能，你的卡牌修改器（或遗物、能力等）需要`implements AlternateCardCostModifier`

最强大的功能之一是实现替代消耗。`AbstractCardModifier`提供多个方法支持创建各种资源消耗方式，从简单的生命值或金币，到更抽象的概念（如卡牌描述中的字母数量）。这些方法让你可以完全自由地定义资源和"消耗"资源的条件。

### getAlternateResource
该方法用于判断卡牌是否能用替代资源施放，以及可用资源量（以能量当量计算）。默认返回-1表示无替代资源。

示例：替代资源是生命值，2点生命值等价1能量，且玩家不会因施放卡牌而死亡：
```java
    @Override
    public int getAlternateResource(AbstractCard card) {
        return (AbstractDungeon.player.currentHealth - 1) / 2;
    }
```

### prioritizeAlternateCost
该方法决定游戏是否优先尝试消耗替代资源。返回true表示优先使用替代资源。

示例：替代资源是名为"notEnergy"的能力层数，因此程序员希望优先消耗它：
```java
    @Override
public boolean prioritizeAlternateCost(AbstractCard card) {
    return true;
}
```
### canSplitCost

该方法用于判定该资源是否支持部分消耗。返回true表示允许与能量或其他可分拆资源混合支付。注意此功能可与其他替代资源协同工作。例如：假设存在两个修改器，一个允许在能量前以100金币/能量支付，另一个允许在能量后以10生命值/能量支付。对于消耗3能量的卡牌，若玩家拥有1点能量、150金币和15点生命值，则可以组合支付1能量+100金币+10生命值，而非必须支付3能量、或300金币、或30生命值。

### spendAlternateCost

这是替代消耗系统的核心方法，需在此处理资源"消耗"逻辑。该方法的核心目标是尽可能多地消耗资源（不超过传入的int参数值），然后返回未能支付的剩余成本。**_必须根据传入的int值来消耗资源，而非基于card.costForTurn，因为其他CardModifiers可能已支付了部分所需能量。_**

完成最大支付后，_**必须返回未能支付的剩余能量值**_，以便其他CardModifiers继续完成支付。

示例：替代资源是脆弱层数超过5的部分：
```java
    @Override
    public int spendAlternateCost(AbstractCard card, int costToSpend) {
        int resource = -1;
        if (AbstractDungeon.player.hasPower(VulnerablePower.POWER_ID)) {
            if (AbstractDungeon.player.getPower(VulnerablePower.POWER_ID).amount > 5) {
                resource = AbstractDungeon.player.getPower(VulnerablePower.POWER_ID).amount - 5;
            }
        }
        if (resource > costToSpend) {
            AbstractDungeon.actionManager.addToBottom(new ReducePowerAction(AbstractDungeon.player, AbstractDungeon.player, VulnerablePower.POWER_ID, costToSpend));
            costToSpend = 0;
        } else if (resource > 0) {
            AbstractDungeon.actionManager.addToBottom(new ReducePowerAction(AbstractDungeon.player, AbstractDungeon.player, VulnerablePower.POWER_ID, resource));
            costToSpend -= resource;
        }
        return costToSpend;
    }
```

# 卡牌修改器示例

## 临时伤害增益修改器
（使卡牌在后续若干次打出时获得额外伤害）
```java
package examplemod.cardmodifiers;

import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.cards.DamageInfo;
import com.megacrit.cardcrawl.monsters.AbstractMonster;

public class TempDamageModifier extends AbstractCardModifier {
    private int uses;  //剩余生效次数
    private int damage;  //伤害加成值

    public TempDamageModifier(int uses, int damage) {
        this.uses = uses;
        this.damage = damage;
    }

    @Override
    public boolean removeOnCardPlayed(AbstractCard card) {
        --uses;
        return uses == 0;  //当剩余次数归零时移除修改器
    }
    
    @Override
    public float modifyDamage(float damage, DamageInfo.DamageType type, AbstractCard card, AbstractMonster target) {
        return damage + this.damage;  //伤害加成计算
    }

    @Override
    public AbstractCardModifier makeCopy() {
        return new TempDamageModifier(uses, damage);
    }
}
```

## 金币替代支付修改器
（允许以金币弥补能量不足，并在描述中标注该效果）
```java
package examplemod.cardmodifiers;

import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.dungeons.AbstractDungeon;

public class RipoffModifier extends AbstractCardModifier {
    private static int GOLD_COST = 100;  //每点能量对应的金币消耗

    public RipoffModifier() {
    }

    @Override
    public String modifyDescription(String rawDescription, AbstractCard card) {
        return rawDescription + " NL 可消耗金币替代不足的能量进行施放。";
    }

    @Override
    public int getAlternateResource(AbstractCard card) {
        return AbstractDungeon.player.gold / GOLD_COST;  //计算可用金币能兑换的能量值
    }

    //注：prioritizeAlternateCost默认返回false，若希望资源在能量之后消耗可不重写

    @Override
    public boolean canSplitCost(AbstractCard card) {
        return true;  //允许混合支付
    }

    @Override
    public int spendAlternateCost(AbstractCard card, int costToSpend) {
        int resource = AbstractDungeon.player.gold / GOLD_COST;
        if (resource > costToSpend) {
            AbstractDungeon.player.loseGold(costToSpend * GOLD_COST);
            costToSpend = 0;
        } else if (resource > 0) {
            AbstractDungeon.player.loseGold(resource * GOLD_COST);
            costToSpend -= resource;
        }
        return costToSpend;  //返回剩余未支付的能耗
    }

    @Override
    public AbstractCardModifier makeCopy() {
        return new RipoffModifier();
    }
}
```