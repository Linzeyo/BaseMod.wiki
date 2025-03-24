# 奖励
在基础游戏中，有几种可以获得的奖励类型，它们是“卡片”、“金币/偷来的金币”、“遗物”、“药水”、“翡翠/蓝宝石钥匙”。自定义奖励旨在让您可以给玩家提供除上述奖励之外的东西。示例将是一个让玩家获得生命值的奖励。

# API

## 注册自定义奖励
`BaseMod.registerCustomReward(RewardType type, LoadCustomReward onLoad, SaveCustomReward onSave)` - 在 `receivePostInitialize` 中调用此方法以确保您的奖励类型正确加载。

* `type` - 这应该是 `RewardType` 类型的枚举，这应该是您奖励唯一的类型，使用基础游戏类型可能会导致意外的副作用。
* `onLoad` - 一个返回新构造的 `CustomReward` 实例的 lambda 表达式
* `onSave` - 一个返回一个保存奖励数据的 RewardSave 实例的 lambda 表达式;

# 示例
要创建这个奖励，我们首先需要创建一个类来补丁 `RewardItem.RewardType` 枚举以包含我们的新 `RewardType`。
```Java
import com.evacipated.cardcrawl.modthespire.lib.SpireEnum;
import com.megacrit.cardcrawl.rewards.RewardItem;

public class HpRewardTypePatch {
    @SpireEnum
    public static RewardItem.RewardType MYMOD_HPREWARD;
}
```

然后在我们创建了新的 `RewardType` 之后，我们将创建实际的奖励类，该类扩展 `CustomReward`。
```Java
import basemod.abstracts.CustomReward;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.Texture;
import com.megacrit.cardcrawl.dungeons.AbstractDungeon;

public class HpReward extends CustomReward {
    private static final Texture ICON = new Texture(Gdx.files.internal("[pathtotexturefile]"));
    
    public int amount;

    public HpReward(int amount) {
        super(ICON, "Heal " + amount + " hp.", HpRewardTypePatch.MYMOD_HPREWARD);
        this.amount = amount;
    }

    @Override
    public boolean claimReward() {
        AbstractDungeon.player.heal(this.amount);
        return true;
    }
}
```

剩下要做的就是在您的初始化类中使用 `BaseMod.registerCustomReward` 注册这个新奖励。
```Java
...
@Override
public void receivePostInitialize() {
    BaseMod.registerCustomReward(
            HpRewardTypePatch.MYMOD_HPREWARD,
            (rewardSave) -> { // 这处理了加载此任务类型时的操作。
                return new HpReward(rewardSave.amount);
            },
            (customReward) -> { // 这处理了保存此任务类型时的操作。
                return new RewardSave(customReward.type.toString(), null, ((HpReward)customReward).amount, 0);
            });
}
...
```