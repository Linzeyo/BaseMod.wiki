一个模组可能会有一个与之关联的配置面板。这个面板通过注册一个 `ModPanel` 来实现，并附带一个显示在游戏内模组菜单中的[徽章](https://github.com/Linzeyo/BaseMod/wiki/Mod-Badges)图像。

在主模组文件中添加 `PostInitializeSubscriber` 后，在 `receivePostInitialize` 中调用 `BaseMod.registerModBadge` 来注册徽章。如果还没有，可以在[这里](https://github.com/Linzeyo/BaseMod/wiki/Mod-Badges)找到更多关于徽章的详细信息。

# EasyConfigPanel
如果你只需要一个简单的配置菜单，可以使用 `EasyConfigPanel`。如果你需要更复杂的配置，请参见[下面的部分](https://github.com/Linzeyo/BaseMod/wiki/Mod-Config-and-Panel#making-your-own-config-panel)。

要使用 `EasyConfigPanel`，首先创建一个扩展 `EasyConfigPanel` 的类。这个例子将使用大多数《杀戮尖塔》模组模板中常见的字段和方法。`MyMod` 将是你的主模组文件，其中 `receivePostInitialize` 会出现。

```java
public class MyModConfig extends EasyConfigPanel {
    public MyModConfig() {
        super(MyMod.modID, MyMod.makeID("MyModConfig"));
    }
}
```

接下来，在主模组文件中的 `receivePostInitialize` 中使用 `registerModBadge` 注册配置面板。以下示例中的前四个参数只是占位符。如果你的模组已经调用 `registerModBadge`，你只需将最后一个参数修改为 `new MyModConfig()`。

```java
    @Override
    public void receivePostInitialize() {
        /*
        其他代码
        */
        BaseMod.registerModBadge(badge texture, mod name, mod author, mod description, new MyModConfig());
    }
```

这将生成一个没有选项的配置面板。

`EasyConfigPanel` 支持布尔值、字符串和数值选项。要添加配置选项，只需在配置类中定义一个静态字段。

```java
public class MyModConfig extends EasyConfigPanel {
    public static boolean enableSomething = true;
    public static String nameSomething = "foo";
    public static int setSomething = 5;

    public MyModConfig() {
        super(MyMod.modID, MyMod.makeID("MyModConfig"));

        setNumberRange("setSomething", 1, 10);
    }
}
```

这些静态字段将自动用作配置选项。它们的默认值将是字段设置的值。对于数值字段，你可能需要设置一个值范围。你可以在构造函数中调用 `setNumberRange`，使用字段名称、最小值和最大值来实现这一点。

对于 `String`，你可以调用 `setupTextField` 来控制文本字段的大小、字符限制、允许的字符以及是否应该允许输入的最终检查。

这样，你的模组配置应该可以正常工作。然而，面板中的选项将没有适当的名称。为此，你需要创建一个 UIStrings 条目。

### 配置文本

如果你的模组没有 UIStrings json 文件，你需要添加一个。请参见[自定义字符串](https://github.com/Linzeyo/BaseMod/wiki/Custom-Strings)。

创建一个与构造函数的第二个参数匹配的键的新条目。在此示例中，它是

`super(MyMod.modID, > MyMod.makeID("MyModConfig") <);`

这部分 `MyMod.makeID("MyModConfig")`。

你的新条目应该类似于这样：

```json
  "${modID}:MyModConfig": {
    "TEXT_DICT": {
      "This": "Contains pairs of Strings, used to get values based on keys."
    }
  }
```

在 `TEXT_DICT` 下，创建与配置类中字段名称匹配的条目，配对的第二部分是将在配置面板中显示的内容。

```json
  "${modID}:MyModConfig": {
    "TEXT_DICT": {
      "enableSomething": "A Toggle",
      "nameSomething": "A Name:",
      "setSomething": "A Number"
    }
  }
```

### 额外功能

要使用配置字段，只需在需要的地方检查它们，例如 `if (MyModConfig.enableSomething)`。

你可以在构造函数中调用 `setPadding` 来修改面板上 UI 元素之间的间距。默认值是 `8.0f`。

你可以使用 `addUIElement` 将字段的 UI 元素设置为其类型的默认 UI 元素以外的其他内容。

当使用模组的配置面板修改配置字段时，它们将自动更新并保存。如果你自己修改这些字段（在正常的配置面板之外），你必须手动保存它们。为此，你需要在 `BaseMod.registerModBadge` 中存储注册的实例，并在其上调用 `save()`。

```java
        //receivePostInitialize
        configVariable = new MyModConfig();
        BaseMod.registerModBadge(badge texture, mod name, mod author, mod description, configVariable);

        //其他地方
        MyModConfig.enableSomething = false;
        MyMod.configVariable.save();
```

如果你想在 `EasyConfigPanel` 中使用不支持的类型而不是自己制作配置面板，你可以使用 `EasyConfigPanel.registerFieldType`。你需要提供一个 UI 元素，一个新的或已存在的类，可以支持该类型。[你可以在这里参考注册支持类型的代码。](https://github.com/Linzeyo/BaseMod/blob/master/mod/src/main/java/basemod/EasyConfigPanel.java#L256)

# 制作自己的配置面板

看看一些示例。
[BaseMod 示例](https://github.com/Linzeyo/BaseMod/wiki/Mod-Badges#example)
[Packmaster 示例](https://github.com/erasels/PackmasterCharacter/blob/main/src/main/java/thePackmaster/SpireAnniversary5Mod.java#L1238)