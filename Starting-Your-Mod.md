恭喜！如果你已经读到这里，你已经完成了开发环境的设置，并且可以开始开发你的mod了。在继续之前，我们将介绍一些ModTheSpire和BaseMod的基本原理，这样你就可以使用它们来制作你的mod。ModTheSpire是《杀戮尖塔》的mod加载器，它允许你直接修改游戏的代码。这个过程有点繁琐，并且**每次**《杀戮尖塔》更新时都可能需要更改，但对于一些特别复杂的功能，mod可能需要这样做。BaseMod提供了一个更方便的**API**，因此mod大部分情况下可以避免直接修改游戏的代码。因此，你可能会在mod项目中结合使用BaseMod和ModTheSpire。BaseMod的**API**围绕触发事件并让mod订阅/监听这些事件的想法。例如，如果你想制作一个在每次卡片被消耗时为玩家恢复5点生命值的mod，你可以使用BaseMod订阅`PostExhaust`事件，然后你可以使用事件处理程序来监听该事件。在这个例子中，我们将创建一个简单的mod，展示如何使用BaseMod的订阅系统。将来可能会有教程展示如何使用自定义角色系统和GUI，但目前如果你想使用这些系统，请查看wiki上的文档和其他已经使用它们的mod。

## 添加你的Mod信息

在开始你的mod之前，确保添加mod信息，以便MTS可以看到它。该文件放入你的`src/main/resources`文件夹的根目录，你可以在[这里](https://github.com/kiooeht/ModTheSpire/wiki/ModInfo)查看文件格式。

## @SpireInitializer
要制作一个与BaseMod配合使用的mod，你需要从一些样板代码开始。

```Java
package example_mod;

import com.evacipated.cardcrawl.modthespire.lib.SpireInitializer;

@SpireInitializer
public class ExampleMod {

    public ExampleMod() {
        // TODO: make an awesome mod!
    }

    public static void initialize() {
        new ExampleMod();
    }

}
```

注意：如果Eclipse找不到`@SpireInitializer`，你可能需要再次进行**Dependencies**步骤，因为Eclipse似乎在你更改源文件夹时会重置它。

上面的代码告诉ModTheSpire我们有一个叫做`ExampleMod`的类，该类有一个叫做`initialize`的方法，我们希望在mod加载后但**在**游戏启动之前调用该方法。在`initialize`方法中，我们创建了一个mod的实例，并在该实例中告诉BaseMod我们想要监听的不同事件。

## ISubscriber
在这个例子中，我们将统计每场战斗中卡片被消耗的次数，然后将该值记录到日志中。我们还将跟踪每个章节中总共消耗的卡片数量，并在每场战斗后报告该值。基本上，这个mod可以计算出玩家在第1场战斗中消耗了2张卡片，然后在第2场战斗中消耗了3张卡片，总共消耗了5张卡片，以此类推。为此，我们需要使用BaseMod提供的三个事件：`PostExhaust`、`PostBattle`、`PostDungeonInitialize`。

我们将按如下方式使用这些钩子。在`PostDungeonInitialize`中，我们将章节中卡片消耗的数量设置为0。在`PostBattle`中，我们将打印总共消耗的卡片数量和本场战斗中消耗的卡片数量。在`PostExhaust`中，我们将统计消耗的卡片数量。

要设置我们的mod订阅这些事件，我们需要让`ExampleMod`类实现相应的接口：`PostExhaustSubscriber`、`PostBattleSubscriber`、`PostDungeonInitializeSubscriber`。（你可以在[Hooks页面](https://github.com/Linzeyo/BaseMod/wiki/Hooks)找到这些接口的完整列表。）然后，我们通过使用`BaseMod.subscribe(this)`告诉BaseMod我们想要监听这些事件。

```Java
package example_mod;

import com.evacipated.cardcrawl.modthespire.lib.SpireInitializer;
import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.rooms.AbstractRoom;

import basemod.BaseMod;
import basemod.interfaces.PostBattleSubscriber;
import basemod.interfaces.PostDungeonInitializeSubscriber;
import basemod.interfaces.PostExhaustSubscriber;

@SpireInitializer
public class ExampleMod implements PostExhaustSubscriber,
	PostBattleSubscriber, PostDungeonInitializeSubscriber {

	public ExampleMod() {
		BaseMod.subscribe(this);
	}
	
	public static void initialize() {
		new ExampleMod();
	}
	
	@Override
	public void receivePostExhaust(AbstractCard c) {

	}
	
	@Override
	public void receivePostBattle(AbstractRoom r) {
		
	}
	
	@Override
	public void receivePostDungeonInitialize() {
		
	}
	
}
```

## Mod逻辑

```Java
package example_mod;

import com.evacipated.cardcrawl.modthespire.lib.SpireInitializer;
import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.rooms.AbstractRoom;

import basemod.BaseMod;
import basemod.interfaces.PostBattleSubscriber;
import basemod.interfaces.PostDungeonInitializeSubscriber;
import basemod.interfaces.PostExhaustSubscriber;

@SpireInitializer
public class ExampleMod implements PostExhaustSubscriber,
        PostBattleSubscriber, PostDungeonInitializeSubscriber {

    private int count, totalCount;

    private void resetCounts() {
        totalCount = count = 0;
    }

    public ExampleMod() {
        BaseMod.subscribe(this);
        resetCounts();
    }

    public static void initialize() {
        new ExampleMod();
    }

    @Override
    public void receivePostExhaust(AbstractCard c) {
        count++;
        totalCount++;
    }

    @Override
    public void receivePostBattle(AbstractRoom r) {
        System.out.println(count + " 张卡片在本场战斗中被消耗，总共 " +
                totalCount + " 张卡片在本章节中被消耗。");
        count = 0;
    }

    @Override
    public void receivePostDungeonInitialize() {
        resetCounts();
    }

}
```