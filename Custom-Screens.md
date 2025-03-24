# API

## Basemod.
* `addCustomScreen(CustomScreen screen)`
  * 注册一个新的屏幕。在 `receivePostInitialize` 中调用此方法。
* `getCustomScreen(AbstractDungeon.CurrentScreen screen)`
  * 如果你想获取你的屏幕的实例。

* `openCustomScreen(AbstractDungeon.CurrentScreen screen, Object... args)`
  * 当你想打开你的屏幕时调用。传递的参数将尝试传递给屏幕类的 `open` 方法。

## CustomScreen
* `curScreen()`
  * 返回你的屏幕的 CurrentScreen 枚举值。
  * 你需要使用 [SpireEnum](https://github.com/kiooeht/ModTheSpire/wiki/SpireEnum) 创建一个新的 CurrentScreen 枚举值。
  * 这也是你需要在 `getCustomScreen` 和 `openCustomScreen` 中使用的值，以获取/打开你的屏幕。
* `open(...)`
  * 当你的屏幕被打开时调用。你可以用任何你想要的参数定义它，但它们必须与调用 `openCustomScreen` 时匹配。
  * 你也可以重写 `open(Object... args)` 来完全控制参数的传递方式。
* `reopen()`
  * 当你的屏幕重新打开时调用，例如如果你的屏幕是打开的，然后设置屏幕被打开，然后设置被关闭，你的屏幕就会被“重新打开”。
* `close()`
  * 当 `AbstractDungeon.closeCurrentScreen` 被调用且你的屏幕是打开时调用。
* `update()`
  * 每帧调用一次以更新你的屏幕。
* `render(SpriteBatch sb)`
  * 每帧调用一次以渲染你的屏幕。
* `allowOpenDeck()`
  * 返回是否允许在你的屏幕打开时打开主卡组屏幕。默认值为 false。
* `allowOpenMap()`
  * 返回是否允许在你的屏幕打开时打开地图屏幕。默认值为 false。
* `openingSettings()`
  * 当设置屏幕在你的屏幕打开时被打开时调用。
* `openingDeck()`
  * 当主卡组屏幕在你的屏幕打开时被打开时调用。首先需要你从 `allowOpenDeck()` 返回 true。
* `openingMap()`
  * 当地图屏幕在你的屏幕打开时被打开时调用。首先需要你从 `allowOpenMap()` 返回 true。

# 示例

```java
public class MyScreen extends CustomScreen
{
	public static class Enum
	{
		@SpireEnum
		public static AbstractDungeon.CurrentScreen MY_SCREEN;
	}
	
	@Override
	public AbstractDungeon.CurrentScreen curScreen()
	{
		return Enum.MY_SCREEN;
	}
	
	// 请注意，这可以是私有的并且可以接受任何你想要的参数。
	// 当你调用 openCustomScreen 时，它会找到第一个名为 "open" 的方法
	// 并使用传递给它的任何参数调用它。
	private void open(String foo, AbstractCard bar)
	{
                if (AbstractDungeon.screen != AbstractDungeon.CurrentScreen.NONE)
                        AbstractDungeon.previousScreen = AbstractDungeon.screen;
		// 在此示例中调用 reopen，因为
		// 设置当前屏幕的基本操作在两者之间是相同的
		reopen();
	}
	
	@Override
	public void reopen()
	{
		AbstractDungeon.screen = curScreen();
		AbstractDungeon.isScreenUp = true;
	}
	
	@Override
	public void openingSettings()
	{
		// 如果你想在设置屏幕关闭时重新打开你的屏幕，这是必需的
		AbstractDungeon.previousScreen = curScreen();
	}
	
	// ...
}
```
```java
// 注册
BaseMod.addCustomScreen(new MyScreen());

// 打开
        BaseMod.openCustomScreen(MyScreen.Enum.MY_SCREEN, "foobar", new Shiv());
```