# 创建一个事件

首先，你需要创建一个继承自 AbstractEvent（或继承自 AbstractEvent 的任何抽象类）的类。

下面是一个非常简单的事件示例。

```java
public class MyFirstEvent extends AbstractImageEvent {
    public static final String ID = "My First Event";
    private static final EventStrings eventStrings = CardCrawlGame.languagePack.getEventString(ID);
    // 这些文本应该通过加载事件本地化的 JSON 文件来设置
    private static final String[] DESCRIPTIONS = eventStrings.DESCRIPTIONS;
    private static final String[] OPTIONS = eventStrings.OPTIONS;
    private static final String NAME = eventStrings.NAME;

    public MyFirstEvent() {
        super(NAME, DESCRIPTIONS[0], "img/events/eventpicture.png");
        
        // 在这里创建你的对话选项
        this.imageEventText.setDialogOption(OPTIONS[0]); // 这会将选项添加到选项列表中
    }

    @Override
    protected void buttonEffect(int buttonPressed) {
        // 最好查看基础游戏事件类中的示例，了解在这里该做什么。基本上，当你点击对话选项时，按下按钮的索引会作为 buttonPressed 传递到这里。
    }
}
```

一个更高级的自定义事件示例可以在[这里](https://github.com/GraysonnG/InfiniteSpire/blob/master/src/main/java/infinitespire/events/EmptyRestSite.java)找到。

[BaseMod 还提供了一个抽象类 `PhasedEvent`，可以简化事件的制作过程。](#phasedevent) 它还使得包含战斗的事件（如竞技场）更容易制作，因为它提供了有关奖励和战斗后事件进展的自定义功能。否则，要制作包含战斗的事件，你需要为你的事件创建补丁以使其正常工作。

# 添加事件

现在你已经创建了事件，你会想要将该事件添加到游戏的一个事件池中。值得庆幸的是，这个过程现在由 BaseMod 处理。

你只需在 receivePostInitialize 方法中调用以下方法：

`BaseMod.addEvent(String eventID, Class<? extends AbstractEvent> class, String dungeonID)`
* `eventID`：事件的 ID。这应该与你的 eventStrings.json 中的 ID 相同
* `class`：你添加的事件的类
* `dungeonID`：你想要将事件添加到的地牢的 ID。（例如 `Exordium.ID`, `TheCity.ID`, `TheBeyond.ID`）。省略此参数会将事件添加到所有池中。

使用上述方法的一个快速示例如下：

```java
@Override
public void receivePostInitialize() {
    BaseMod.addEvent(MyFirstEvent.ID, MyFirstEvent.class);
    BaseMod.addEvent(MySecondEvent.ID, MySecondEvent.class, TheCity.ID);
}
```

# 自定义事件条件

在某些情况下，你可能希望你的事件有更具体的生成条件或更改它的事件类型。为此，你应该使用以下方法：

`BaseMod.addEvent(AddEventParams params)`
* `AddEventParams`：添加事件的详细参数。这应该使用 `AddEventParams.Builder` 构建。

该方法应调用为：
`BaseMod.addEvent(new AddEventParams.Builder(eventID, eventClass).create());`

在 `create()` 调用之前，附加的方法应添加到构建器上。例如：

```java
BaseMod.addEvent(new AddEventParams.Builder(MySecondEvent.ID, MySecondEvent.class).dungeonID(TheCity.ID).create());
```

### Builder 方法：

* `dungeonID(String dungeonID)` `dungeonIDs(String... dungeonIDs)`：限制事件出现在指定的章节。如果未指定，事件可以出现在任何章节。对于一次性事件，这不起作用，因为它们在游戏开始时被全部添加到事件列表中。如果你希望限制一次性事件的章节，请使用 bonusCondition。

* `playerClass(AbstractPlayer.PlayerClass playerClass)`：限制事件出现在指定角色进行游戏时。

* `spawnCondition(Condition spawnCondition)`：这允许你实现任何条件。这将在章节开始时检查，以确定事件是否应添加到池中。

* `bonusCondition(Condition bonusCondition)`：这允许你实现任何条件。这将在随机事件被选择时检查，以确定事件当前是否可以出现。

* `overrideEvent(String overrideEventID)`：这将导致事件覆盖指定的事件。替换有两种模式：Override 和 Full Replace。

  Override 会在遇到事件时有条件地替换事件，使用 bonusCondition。如果条件失败，正常事件会发生。生成条件没有影响，因为生成基于原始事件。

  Full Replace 会在地牢实例化时执行 spawnCondition 检查，如果返回 true，则完全替换原始事件。如果返回 false，原始事件将正常出现。

  默认情况下，将使用 Override 类型。要使用 Full Replace，请使用下一个方法指定类型：

* `eventType(EventUtils.EventType eventType)`：这指定事件的类型。

  `EventType.NORMAL`：普通事件只能看到一次，无论它们可以出现在哪里。

  `EventType.ONE_TIME`：SpecialOneTimeEvents 只能看到一次，但更稀有。

  `EventType.SHRINE`：神殿每章节可以看到一次（但在保存和退出时会重新添加到列表中）。神殿事件也比普通事件更稀有。

  `EventType.OVERRIDE/EventType.FULL_REPLACE`：如 `overrideEvent` 所述。如果使用此类型但未指定覆写事件，将被视为普通事件。

* `endsWithRewardsUI(bool value)`：如果你的事件以奖励界面结束，这通常意味着事件以战斗结束，则应将值设置为 true。因此，当你点击“跳过奖励”按钮时，奖励界面不会关闭，地图界面会弹出。之后，你可以从地图界面返回奖励界面。

# PhasedEvent

https://github.com/Linzeyo/BaseMod/blob/master/mod/src/main/java/basemod/abstracts/events/PhasedEvent.java

在一个普通事件中，你通过确定基于按钮索引和当前屏幕 ID 按下了哪个按钮来在 `buttonEffect` 方法中处理输入。

`PhasedEvent` 类将每个单独的交互视为一个单独的“阶段”，每个阶段可以独立定义其属性，并由 `PhasedEvent` 类处理 `buttonEffect` 方法。

```java
public class PhasedEventExample extends PhasedEvent {
    public static final String ID = "Phased Event Example";
    // 这些 eventStrings 应该在 JSON 文件中定义并在你的主 mod 文件中加载。参见 https://github.com/Linzeyo/BaseMod/wiki/Custom-Strings
    private static final EventStrings eventStrings = CardCrawlGame.languagePack.getEventString(ID);
    private static final String[] DESCRIPTIONS = eventStrings.DESCRIPTIONS;
    private static final String[] OPTIONS = eventStrings.OPTIONS;
    private static final String title = eventStrings.NAME;

    public PhasedEventExample() {
        super(ID, title, "img/events/eventpicture.png"); // 注意，此构造函数与普通事件不同。
        
        // 在这里定义所有事件的阶段。
        registerPhase("Start", new TextPhase("Body Text").addOption("Option 1", (i)->transitionKey("Phase 2")).addOption("Option 2", (i)->transitionKey("Phase 3")));
        // 此示例注册了一个 TextPhase，这是带有一些文本和按钮的标准事件屏幕，你可以点击这些按钮。
        // 事件的文本应来自 DESCRIPTIONS 和 OPTIONS。在此示例中，它将有两个按钮，分别标记为“Option 1”和“Option 2”，将分别带你到 Phase 2 和 Phase 3。

        registerPhase("Phase 2", new TextPhase(DESCRIPTIONS[0]).addOption(OPTIONS[0], (i)->openMap()));
        // 这是另一个只有一个选项的 TextPhase，它将打开地图，结束事件。

        registerPhase("Phase 3", new CombatPhase(MonsterHelper.CULTIST_ENC)
                .addRewards(true, (room)->room.addRelicToRewards(AbstractRelic.RelicTier.RARE))
                .setNextKey("Phase 2"));
        // 这将导致玩家在 Phase 3 开始时进入战斗。
        // 战斗将有一个卡牌奖励和一个随机稀有遗物奖励。
        // 战斗结束后，它将转到 Phase 2。
        // CombatPhase 有许多自定义选项。查看类的详细信息。

        // 这设置了事件的起点。
        transitionKey("Start");
    }
}
```

此示例使用字符串作为每个键，但你可以使用任何东西。
最后一种未使用的阶段类型是 InteractionPhase。它应用于像卡牌匹配游戏这样的事情，因为它允许你以任何方式更新/渲染以处理玩家的输入。

一般来说：当一个阶段结束时，它应调用 `transitionKey` 移动到另一个阶段，或调用 `openMap` 结束事件。如果两者都没有发生，你的事件将导致软锁。

一个更复杂的示例可以在[这里](https://github.com/erasels/MtSAnniversary-BattleTowers/blob/main/BattleTowers/src/main/java/BattleTowers/events/CoolExampleEvent.java)找到。