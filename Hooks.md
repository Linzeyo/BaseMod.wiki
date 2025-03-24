# Hooks

## 订阅模型
BaseMod 使用订阅模型来处理钩子。如果你想接收特定的钩子，你需要`subscribeTo`它。
如果你想停止接收事件，你需要`unsubscribeFrom`它。

你一般应该只在你的主 mod 文件（带有 @SpireInitialize 的文件）中使用 BaseMod 订阅者，然后从主 mod 文件中的订阅者方法调用所需的方法。这是为了防止相同实例多次订阅且从未取消订阅。

### 新订阅示例
* `BaseMod.subscribe(this)`
  * 其中 `this` 是某个订阅者的实例
  * `this` 应该是 `SpireInitializer` 实例
  * 此方法将 `this` 订阅到它实现订阅者的 __所有__ 钩子
* `BaseMod.unsubscribe(this)`
  * 此方法将 `this` 从它实现订阅者的 __所有__ 钩子中取消订阅
* `BaseMod.subscribe(this, Class<? extends ISubscriber> toAddClass>)`
  * 此方法将 `this` 仅订阅到 `toAddClass` 钩子
* `BaseMod.unsubscribe(this, Class<? extends ISubscriber> toRemoveClass)`
  * 此方法将 `this` 仅从 `toRemoveClass` 钩子中取消订阅

### 旧订阅示例（已弃用 API）
* `BaseMod.subscribeTo...(this)`
* `BaseMod.unsubscribeFrom...(this)`

### UnsubscribeLater
有时你需要在事件触发一次后取消订阅某个事件。可能你只想监听事件第一次触发时。

在这种情况下，你需要在钩子的回调方法中 `unsubscribe` 该钩子。
但是，如果你在 `recieve...` 方法中直接调用 `BaseMod.unsubscribe`，你将抛出一个 `ConcurrentModificationException`，这是在 Java 中尝试在迭代列表的同时修改列表时发生的异常。

为了避免此异常，你需要使用 `BaseMod.unsubscribeLater`，这将注册你的订阅者在可能抛出异常的代码段之后取消订阅。

---

## 概述
* 你可以通过 Name+`Subscriber` 获取接口，通过 `receive`+Name 获取方法。
  * 异常会被写出。
* 发生顺序：Before --> Pre --> Post --> After
  * Pre & Post 允许你修改事件对象

### Adder
* 你可以在这里添加自定义内容到游戏中。
* 内容不应该添加到其他地方。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|AddAudio| | |在这里注册音频。|使用 `BaseMod.addAudio`。<br/>稍后可以使用 `SFXAction`。|
|AddCustomModeMods|`List<CustomMod> modList`| |在这里注册 CustomMods。|使用 `customMods.add`。<br/>通过 `AbstractPlayer.customMods.contains` 检查激活的 mods|
|EditCards| | |在这里注册卡牌。|使用 `BaseMod.addCard`。|
|EditCharacters| | |在这里注册角色。|使用 `BaseMod.addCharacter`。|
|EditKeywords| | |在这里注册关键词。|使用 `BaseMod.addKeyword`。|
|EditRelics| | |在这里注册遗物。|使用 `BaseMod.addRelic`。|
|EditStrings| | |在这里注册字符串文件。|使用 `BaseMod.loadCustomStringsFile`。<br/>集中/本地化文本的 json 文件。|
|SetUnlocks| | |在这里注册解锁项。|???|
|PostInitialize| | |游戏初始化完成。|在所有 Adder-hooks 之后调用。|
---
### Before (Pre)
* 在事件之前调用。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|PreStartGame| | |在开始或继续游戏之前。|在生成/加载玩家之前。|
|OnPlayerTurnStart| | |在回合开始时。|在 `GameActionManager.turn` 增加之前。|
|OnPlayerTurnStartPostDraw| | |在回合开始后，抽牌动作排队之后。| |

#### Pre
* 在事件之前。
* 可以修改事件参数和对象。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|PostCampfire| |`boolean`|使用篝火动作时。<br/>返回 false 允许另一个篝火动作。|在篝火动作效果发生之前。<br/>-不要被 `Post`Campfire 混淆。<br/>取消动作会再次调用钩子。|
|MaxHpChange|`int amount`|`int`|玩家的最大生命值变化。<br/>返回值覆盖该数值。||
|OnCardUse|`AbstractCard card`| |使用卡牌时。| |
|OnCreateDescription|`String rawDescription`<br/>`AbstractCard card`|`String`|为卡牌创建描述。<br/>返回值覆盖该卡牌的描述。| |
|OnPlayerDamaged|`int amount`<br/>`DamageInfo info`|`int`|玩家受到伤害。<br/>返回值覆盖该数值。|在考虑护甲之前调用。|
|OnPlayerLoseBlock|`int amount`|`int`|玩家在回合结束时失去护甲。（对于 Barricade/Caliper 类效果）<br/>返回值覆盖该数值。|
|PreMonsterTurn|`AbstractMonster monster`|`boolean`|在怪物开始其回合之前。<br/>返回 false 跳过怪物回合。|为每个怪物单独触发。<br/>跳过时怪物保持动作。|
|PrePotionUse|`AbstractPotion potion`| |使用药水时。|在目标弹出后触发。|
---
### After (Post)
* 在事件之后调用。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|OnPowersModified| | |一个力量被修改。|应用、增加/减少、移除<br/>__不要模仿__: 在基础游戏中，有时 `onModifyPower` 被调用以补偿手动应用力量。|
|PostDeath| | |玩家死亡。|也会在 `Abandon Run` 时触发。|
|PostDungeonInitialize| | |地下城初始化。| |
|PostEnergyRecharge| | |能量已充满。| |
|StartAct| | |开始新章节。|玩家开始新游戏或在章节之间过渡。|
|StartGame| | |开始或继续游戏时。|在生成/加载玩家之后。<br/>在地下城生成之前。|

#### Post
* 在事件之后调用。
* 事件对象仍然可以被修改。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|OnStartBattle|`AbstractRoom room`| |战斗开始。||
|PostBattle|`AbstractRoom room`| |战斗结束。|在战斗失败时不触发。|
|PostCreateShopPotion|`ArrayList<StorePotion> storePotions`<br/>`ShopScreen screenInstance`| |商店药水创建时。|一次为所有商店药水调用。<br/>仅在初始化时调用。<br/>- 例如 `The Courier` 不会触发。|
|PostCreateShopRelic|`ArrayList<StoreRelic> storeRelics`<br/>`ShopScreen screenInstance`| |商店遗物创建时。|一次为所有商店药水调用。<br/>仅在初始化时调用。<br/>- 例如 `The Courier` 不会触发。|
|PostCreateStartingDeck|`PlayerClass chosenClass`<br/>`CardGroup cardGroup`| |起始卡组创建时。|CustomMods 可以有不同的影响：<br/>1) cardGroup 仍然是标准卡组。<br/>2) cardGroup 被清空。<br/>3) cardGroup 被编辑。<br/><br/>CustomMods 可以稍后添加/移除卡牌。|
|PostCreateStartingRelics|`PlayerClass chosenClass`<br/>`ArrayList<String> startingRelics`| |起始遗物创建时。<br/>遗物 ID 列表。|CustomMods 可以有不同的影响：<br/>1) 遗物列表仍然是标准遗物。<br/>2) 遗物列表被清空。<br/>3) 遗物列表被编辑。<br/>CustomMods 可以稍后添加/移除遗物。|
|PostDraw|`AbstractCard card`| |抽牌之后。|卡牌和力量抽牌效果在之前触发。<br/>遗物抽牌效果在之后触发。|
|PostExhaust|`AbstractCard card`| |卡牌被消耗。|卡牌仍在手中。<br/>- 在卡牌消耗效果触发之前。<br/>在遗物和力量消耗效果触发之后。|
|PostPotionUse|`AbstractPotion potion`||药水已使用。| |
|PostPowerApply|`AbstractPower power`<br/>`AbstractCreature target`<br/>`AbstractCreature source`| |一个力量被应用。|当使用 `ApplyPowerAction` 时。<br/>所以有时力量可以增加其计数而不触发。<br/>- 如 `Deva`|
|PotionGet|`AbstractPotion potion`| |玩家获得药水。| |
|RelicGet|`AbstractRelic relic`| |玩家获得遗物。|不适用于起始遗物。|
---
### Render
* 游戏渲染图像。
* 每帧调用一次。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|ModelRender|`ModelBatch batch`<br/>`Environment env`||在图像渲染之前。|与 receiveCameraRender 一起使用|
|PostRender|`SpriteBatch sb`| |在所有渲染之后。|高于一切。|
|PreRender<br/>receiveCameraRender|`OrthographicCamera camera`| |在图像渲染之前。| |
|PreRoomRender|`SpriteBatch sb`| |在房间渲染之前。|在玩家和怪物之下，在背景之上。|
|Render|`SpriteBatch sb`| |在一切渲染之前。|在提示和光标之下，高于一切。确保在绘制任何内容之前调用 `spritebatch.setColor(Color.WHITE);`，否则它将不会出现。|

### Update
* 游戏更新某些内容。
* 每帧调用一次。

|名称|参数|返回|描述|备注|
|---|---|---|---|---|
|PostDungeonUpdate| | |地下城已更新。| |
|PostPlayerUpdate| | |玩家已更新。| |
|PostUpdate| | |一切已更新。|在输入处理之前立即调用。|
|PreDungeonUpdate| | |在地下城更新之前。| |
|PrePlayerUpdate| | |在玩家更新之前。| |
|PreUpdate| | |在任何更新之前。|在读取输入之后立即调用。|

---

## 顺序

### 更新 & 渲染
1) PreRenderSubscriber
2) ModelRenderSubscriber
3) __读取输入__
4) PreUpdateSubscriber
5) PreDungeonUpdateSubscriber
6) PrePlayerUpdateSubscriber
7) PostPlayerUpdateSubscriber
8) PostDungeonUpdateSubscriber
9) PostUpdateSubscriber
10) __处理输入__
11) PreRoomRenderSubscriber
12) RenderSubscriber
13) PostRenderSubscriber

### Adder（初始化）
1) EditStringsSubscriber
2) AddAudioSubscriber
3) EditKeywordsSubscriber
4) SetUnlocksSubscriber
5) EditCardsSubscriber
6) EditRelicsSubscriber
7) PostCreateStartingRelicsSubscriber
8) EditCharactersSubscriber
9) PostInitializeSubscriber