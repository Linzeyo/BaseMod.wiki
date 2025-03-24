**参考:** https://github.com/Linzeyo/BaseMod/wiki/Migrating-to-5.0

# 枚举

基础游戏使用 `AbstractPlayer.PlayerClass` 枚举来表示角色选项，因此要向游戏添加新角色，必须使用 `ModTheSpire` 的枚举补丁功能来补丁该枚举，并注册到 **BaseMod**。以下是一个示例：

```java
import com.evacipated.cardcrawl.modthespire.lib.SpireEnum;
import com.megacrit.cardcrawl.characters.AbstractPlayer;

public class MyPlayerClassEnum {

    @SpireEnum
    public static AbstractPlayer.PlayerClass MY_PLAYER_CLASS;
    
}
```

# 要求
1. (前提条件) 使用 BaseMod 为玩家注册新的自定义颜色 - 请查看这里了解如何操作 (https://github.com/Linzeyo/BaseMod/wiki/Custom-Colors)
2. 定义一个具有公共静态 CharSelectInfo getLoadout() 方法的自定义玩家类
3. 使用 BaseMod 注册自定义玩家

# API
请注意，`addCharacter` 应仅在 `EditCharactersSubscriber` 的 `receiveEditCharacters` 回调中调用。

`addCharacter(Class characterClass, String titleString, String classString, String color, String selectText, String selectButton, String portrait, String characterID)`
* `character` - 你的角色的实例
* `color` - 该角色的自定义颜色的名称，例如 `MY_CUSTOM_COLOR.toString()`，其中 `MY_CUSTOM_COLOR` 是该角色颜色的枚举值
* `selectButtonPath` - 选择按钮纹理的路径（从你的 jar 的根目录开始）
* `portraitPath` - 你的角色选择肖像纹理的路径（从你的 jar 的根目录开始）（尺寸：1920px x 1200px）
* `characterID` - 应为 `MY_PLAYER_CLASS`，其中 `MY_PLAYER_CLASS` 是该角色类的枚举值

# 示例

要添加自定义玩家，你必须执行两个步骤 - 定义自定义玩家并将其注册到 **BaseMod**。

## 定义自定义玩家

```java
import java.util.ArrayList;

import com.badlogic.gdx.math.MathUtils;
import com.esotericsoftware.spine.AnimationState;
import com.megacrit.cardcrawl.actions.utility.ExhaustAllEtherealAction;
import com.megacrit.cardcrawl.characters.AbstractPlayer;
import com.megacrit.cardcrawl.core.EnergyManager;
import com.megacrit.cardcrawl.core.Settings;
import com.megacrit.cardcrawl.dungeons.AbstractDungeon;
import com.megacrit.cardcrawl.powers.AbstractPower;
import com.megacrit.cardcrawl.screens.CharSelectInfo;
import com.megacrit.cardcrawl.unlock.UnlockTracker;

public class MyCharacter extends CustomPlayer {
    public static final int ENERGY_PER_TURN = 3; // 每回合获得的能量数量
    public static final String MY_CHARACTER_SHOULDER_2 = "img/char/shoulder2.png"; // 篝火姿势
    public static final String MY_CHARACTER_SHOULDER_1 = "img/char/shoulder1.png"; // 另一个篝火姿势
    public static final String MY_CHARACTER_CORPSE = "img/char/corpse.png"; // 死亡尸体
    public static final String MY_CHARACTER_SKELETON_ATLAS = "img/char/skeleton.atlas"; // 脊椎动画图集
    public static final String MY_CHARACTER_SKELETON_JSON = "img/char/skeleton.json"; // 脊椎动画 JSON

    public MyCharacter (String name) {
        super(name, MyPlayerClassEnum.MY_PLAYER_CLASS);
        
        this.dialogX = (this.drawX + 0.0F * Settings.scale); // 设置文本气泡的位置
        this.dialogY = (this.drawY + 220.0F * Settings.scale); // 你可以直接复制这些值
        
        initializeClass(null, MY_CHARACTER_SHOULDER_2, // 加载纹理并设置能量/装备的必要调用
                MY_CHARACTER_SHOULDER_1,
                MY_CHARACTER_CORPSE, 
                getLoadout(), 20.0F, -10.0F, 220.0F, 290.0F, new EnergyManager(ENERGY_PER_TURN));
        
        loadAnimation(MY_CHARACTER_SKELETON_ATLAS, MY_CHARACTER_SKELETON_JSON, 1.0F); // 如果你使用的是基础游戏动画的修改版本或在 Spine 中制作的动画，请确保包含此位和以下行
        
        AnimationState.TrackEntry e = this.state.setAnimation(0, "animation", true);
        e.setTime(e.getEndTime() * MathUtils.random());
    }

    public static ArrayList<String> getStartingDeck() { // 起始牌组
        ArrayList<String> retVal = new ArrayList<>();
        retVal.add("MyCard0");
        retVal.add("MyCard0");
        retVal.add("MyCard0");
        retVal.add("MyCard0");
        retVal.add("MyCard1");
        retVal.add("MyCard1");
        retVal.add("MyCard1");
        retVal.add("MyCard1");
        retVal.add("MyCard2");
        return retVal;
    }
    
    public static ArrayList<String> getStartingRelics() { // 起始遗物
        ArrayList<String> retVal = new ArrayList<>();
        retVal.add("MyRelic");
        UnlockTracker.markRelicAsSeen("MyRelic");
        return retVal;
    }
    
    public static final int STARTING_HP = 75;
    public static final int MAX_HP = 75;
    public static final int STARTING_GOLD = 99;
    public static final int HAND_SIZE = 5;

    public static CharSelectInfo getLoadout() { // 角色选择信息，包括角色选择屏幕信息、HP 和起始金币
        return new CharSelectInfo("My Character", "我的角色是来自外界的人物。他能使魔法事件发生。",
                STARTING_HP, MAX_HP, ORB_SLOTS, STARTING_GOLD, HAND_SIZE,
            this, getStartingRelics(), getStartingDeck(), false);
    }
    
}
```

## 添加到 BaseMod

请注意，为使其工作，你的 mod 必须为角色添加必要的自定义颜色，如 Wiki 页面上的自定义颜色所述。

```java
@SpireInitializer
public class MyMod implements EditCharactersSubscriber {

    public MyMod() {
        BaseMod.subscribeToEditCharacters(this);
    }

    public static void initialize() {
        MyMod mod = new MyMod();
    }

    @Override
    public void receiveEditCharacters() {
        logger.info("开始编辑角色");

        logger.info("添加 " + MyPlayerClassEnum.MY_PLAYER_CLASS.toString());
        BaseMod.addCharacter(new MyCharcter(CardCrawlGame.playerName),
                MY_CHARACTER_BUTTON,
                MY_CHARACTER_PORTRAIT,
                MyPlayerClassEnum.MY_PLAYER_CLASS);

        logger.info("完成编辑角色");
    }

}
```