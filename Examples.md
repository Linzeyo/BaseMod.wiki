# 修改Ironclad的初始遗物，使其以`Black Blood`代替`Burning Blood`的完整示例

```java
import java.util.ArrayList;

import basemod.ModLabel;
import com.megacrit.cardcrawl.characters.AbstractPlayer;
import com.megacrit.cardcrawl.characters.Ironclad;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

import com.badlogic.gdx.graphics.Texture;
import com.evacipated.cardcrawl.modthespire.lib.SpireInitializer;
import com.megacrit.cardcrawl.core.Settings;
import com.megacrit.cardcrawl.unlock.UnlockTracker;
import com.megacrit.cardcrawl.characters.AbstractPlayer.PlayerClass;

import basemod.BaseMod;
import basemod.ModPanel;
import basemod.interfaces.PostCreateStartingRelicsSubscriber;
import basemod.interfaces.PostInitializeSubscriber;

@SpireInitializer // 这个注解告诉ModTheSpire查看这个类以初始化我们的mod
public class SampleMod implements PostCreateStartingRelicsSubscriber, PostInitializeSubscriber {
    public static final Logger logger = LogManager.getLogger(SampleMod.class.getName()); // 允许我们记录输出

    public static final String MODNAME = "Sample Mod"; // mod名称
    public static final String AUTHOR = "You"; // 你的名字
    public static final String DESCRIPTION = "v1.0.0 - 使Ironclad变得非常强大"; // 描述（你可以选择添加版本号）

    public SampleMod() {
        logger.info("订阅PostCreateStartingRelics和postInitialize事件");
        // 当我们的mod加载时，我们告诉BaseMod我们希望在角色开始运行时创建初始遗物时执行某些操作
        // 以及当游戏完成初始化时。这些在上面定义（在implements中）
        BaseMod.subscribe(this);
    }

    public static void initialize() { // 由于我们在类定义顶部添加的注解，ModTheSpire将调用此方法进行初始化
        @SuppressWarnings("unused")
        SampleMod mod = new SampleMod();
    }

    @Override
    public void receivePostInitialize() {
        // Mod徽章
        Texture badgeTexture = new Texture("badge_img.png");
        ModPanel settingsPanel = new ModPanel();
        ModLabel label = new ModLabel("我的mod还没有任何设置（暂时）！", 400.0f, 700.0f, settingsPanel, (me) -> {});
        settingsPanel.addUIElement(label);
        BaseMod.registerModBadge(badgeTexture, MODNAME, AUTHOR, DESCRIPTION, settingsPanel); // 一旦游戏完成初始化，我们希望设置一个**mod徽章**，这是主菜单屏幕上的一个小图标，告诉用户我们的mod已加载
    }

    @Override
    public void receivePostCreateStartingRelics(PlayerClass playerClass, ArrayList<String> relicsToAdd) {
        if (playerClass == PlayerClass.IRONCLAD) { // 只有当角色是ironclad时才给予遗物
            relicsToAdd.add("Black Blood"); // 在这里，我们只是给玩家Black Blood，除了他们的其他初始遗物
            UnlockTracker.markRelicAsSeen("Black Blood");
        }
    }

}
```

# 一些使用BaseMod的mods
* (https://github.com/Gremious/StS-DefaultModBase) - 强烈推荐这个Mod。请将其作为一个优秀的起点，其中包含示例和良好的实践！下面的其他一些已经过时。
* (https://github.com/gskleres/FruityMod-StS)
* (https://github.com/Linzeyo/CustomClimb)
* (https://github.com/ShikiSeiren/NecroMod)
* (https://github.com/t-larson/ColoredMap)
* (https://github.com/twanvl/sts-hybrid-character)
* (https://github.com/Modernkennnern/STS_AlwaysWhale)