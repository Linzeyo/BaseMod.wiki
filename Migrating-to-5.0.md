```Java
@Override
public String getTitle(PlayerClass playerClass) {}
```
应该返回游戏中显示在玩家名称旁边的职业名称。

```Java
@Override
public AbstractCard.CardColor getCardColor() {}
```
应该返回与角色关联的卡片颜色枚举。

```Java
@Override
public AbstractCard getStartCardForEvent() {}
```
应该返回一个基本稀有度卡片实例，用于"小恶魔对战"事件中。

```Java
@Override
public Color getCardTrailColor() {}
```
应该返回一个颜色对象，用于为移动卡片的轨迹上色。

```Java
@Override
public int getAscensionMaxHPLoss() {}
```
应该返回在14层或更高层难度时开始游戏时最大HP减少的数值。（铁血战士减少5，缺陷者和潜行者分别减少4）。

```Java
@Override
public BitmapFont getEnergyNumFont() {}
```
应该返回一个BitmapFont对象，可以用于自定义能量球中的能量显示方式。

```Java
@Override
public void doCharSelectScreenSelectEffect() {}
```
在角色选择界面中点击角色按钮时调用的方法。铁血战士的示例：
```Java
CardCrawlGame.sound.playA("ATTACK_HEAVY", MathUtils.random(-0.2f, 0.2f));
CardCrawlGame.screenShake.shake(ScreenShake.ShakeIntensity.MED, ScreenShake.ShakeDur.SHORT, true);
```

```Java
@Override
public String getCustomModeCharacterButtonSoundKey() {}
```
应该返回一个字符串，作为在自定义模式屏幕中点击角色按钮时播放的音效的键。键指向哈希地图 `CardCrawlGame.sound.map`。

```Java
@Override
public String getLocalizedCharacterName() {}
```
应该返回在运行历史记录屏幕中显示的职业名称。

```Java
@Override
public AbstractPlayer newInstance() {}
```
应该返回角色的新实例，发送 `this.name` 作为其名称参数。

```Java
@Override
public String getSpireHeartText() {}
```
应该返回一个字符串，包含角色在攻击心脏时显示的文本。例如，缺陷者的文本是："NL 你将核心充能到最大..."

```Java
@Override
public Color getSlashAttackColor() {}
```
应该返回一个颜色对象，用于角色攻击心脏时的屏幕染色效果。

```Java
@Override
public String getVampireText() {}
```
吸血鬼事件将基础游戏角色分别称为 "兄弟"、"姐妹" 和 "破碎者"。此方法应该返回一个字符串，包含吸血鬼事件第一屏幕显示的全文。本例中，铁血战士返回：
```"在一条昏暗的街道上，你遇到几个人正进行某种黑暗仪式。你走近时，他们整齐地转向你。最高的那个人露出尖牙，伸出一只苍白的长手对你说：NL ~\"加入我们吧，兄弟，感受尖塔的温暖。\"~"```

```Java
@Override
public Color getCardRenderColor() {}
```
应该返回一个颜色对象，用于在运行历史中为迷你卡片图像上色。

```Java
@Override
public AbstractGameAction.AttackEffect[] getSpireHeartSlashEffect() {}
```
应该返回一个大小大于0的AttackEffect数组。这些效果将按顺序播放，作为角色对心脏的终结连击。攻击效果与伤害动作等中使用的效果相同。

```Java
@Override
public ArrayList<String> getStartingDeck() {}, public ArrayList<String> getStartingRelics() {}
```
功能与之前相同，但方法不再是静态的。

```Java
@Override
public CharSelectInfo getLoadout() {}
```
方法不再是静态的，并且应该调用 "this" 而不是类枚举作为其第8个参数。

在主mod类中：
`BaseMod.addCharacter` 有新的参数。现在需要添加类的实例，卡片颜色枚举，角色按钮的文件路径，角色肖像的文件路径，以及自定义类枚举。
示例：
```Java
BaseMod.addCharacter(
    new MyCustomCharacter(CardCrawlGame.playerName),
MyCardColorEnum.CHARACTER_COLOR,
PATH_TO_CHAR_BUTTON,
PATH_TO_CHAR_PORTRAIT,
MyCharacterEnum.CHARACTER_CLASS
);
```