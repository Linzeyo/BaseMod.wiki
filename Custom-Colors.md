# 描述

在尝试为游戏开发新角色的过程中，不可避免地需要为该角色创建一种新颜色。就像The Ironclad是红色的，The Silent是绿色的，你的自定义角色也需要一种颜色，可能是青色、橙色或黄色。

# 枚举

基础游戏使用`AbstractCard.CardColor`枚举来表示颜色，因此为了向游戏添加新颜色，必须使用`ModTheSpire`的枚举补丁功能对该枚举进行补丁，并将其注册到**BaseMod**。

**你必须定义CardColor和LibraryType值，并且它们必须具有相同的名称。**

这是一个如何实现的示例：
```java
import com.evacipated.cardcrawl.modthespire.lib.SpireEnum;
import com.megacrit.cardcrawl.cards.AbstractCard;

public class AbstractCardEnum {

	@SpireEnum
	public static AbstractCard.CardColor MOD_NAME_COLOR;
	
}
```
和
```java
import com.evacipated.cardcrawl.modthespire.lib.SpireEnum;
import com.megacrit.cardcrawl.helpers.CardLibrary;

public class LibraryTypeEnum {

	@SpireEnum
	public static CardLibrary.LibraryType MOD_NAME_COLOR;
	
}
```

# 如何使用
除了定义对`CardColor`枚举的补丁之外，你还需要向BaseMod注册自定义颜色，以便它能够正确实现与该颜色相关的其他功能。例如，你需要指定energyOrb和卡背景的路径。为此，你需要在本Wiki页面的`API`部分详述的`addColor`方法。然而，**非常重要**的是，`addColor`必须在你的`@SpireInitializer`方法中调用。不要在`postInitialize`或任何其他钩子中调用它。通常，你希望用你的mod名称作为前缀，以避免与其他人使用相同颜色时出现意外的兼容性问题。

# API
```Java
addColor(AbstractCard.CardColor color, Color bgColor, Color backColor, Color frameColor, Color frameOutlineColor, Color descBoxColor, Color trailVfxColor, Color glowColor, String attackBg, String skillBg, String powerBg, String energyOrb, String attackBgPortrait, String skillBgPortrait, String powerBgPortrait, String energyOrbPortrait, String cardEnergyOrb)
```
* `color` - 这应该是`MY_CUSTOM_COLOR`
* `bgColor` - 背景颜色
* `backColor` - 背面颜色
* `frameColor` - 框架颜色
* `frameOutlineColor` - 框架轮廓颜色
* `descBoxColor` - 描述框颜色
* `trailVfx` - 视觉效果轨迹颜色
* `glowColor` - 发光颜色
* `attackBg` - 攻击背景图片的路径（路径从jar的根目录开始）
* `skillBg` - 技能背景图片的路径（路径从jar的根目录开始）
* `powerBg` - 能力背景图片的路径（路径从jar的根目录开始）
* `energyOrb` - 能量球图片的路径（路径从jar的根目录开始）
* `attackBgPortrait` - 卡片检查视图的攻击背景图片路径（路径从jar的根目录开始）
* `skillBgPortrait` - 卡片检查视图的技能背景图片路径（路径从jar的根目录开始）
* `powerBgPortrait` - 卡片检查视图的能力背景图片路径（路径从jar的根目录开始）
* `energyOrbPortrait` - 卡片检查视图的能量球图片路径（路径从jar的根目录开始）
* `cardEnergyOrb` - 卡片描述的小能量球图片路径

```Java
addColor(AbstractCard.CardColor color, Color everythingColor, String attackBg, String skillBg, String powerBg, String energyOrb, String attackBgPortrait, String skillBgPortrait, String powerBgPortrait, String energyOrbPortrait, String cardEnergyOrb)
```
* `everythingColor` - 使用相同的颜色作为前一个版本的所有颜色参数