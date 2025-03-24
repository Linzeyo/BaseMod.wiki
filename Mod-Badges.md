# 描述

这些是 `32x32` 的图像，用于表示在主菜单标题下显示的模组。点击一个模组将打开该模组的设置菜单。
* `BaseMod.registerModBadge(Texture texture, String modName, String author, String description, ModPanel settingsPanel)` - 使用 **BaseMod** 注册您的模组徽章。
* `ModPanel.addButton(float x, float y, Consumer<ModButton> clickEvent)` - 向您的设置菜单添加一个按钮。
* `ModPanel.addLabel(String text, float x, float y, Consumer<ModLabel> updateEvent)` - 向您的设置菜单添加一个标签。
* 这里还有一些功能，但可能会很快更改和/或清理。

[有关制作 ModPanel 的更多详细信息，请点击这里。](https://github.com/Linzeyo/BaseMod/wiki/Mod-Config-and-Panel)

# 示例

```java
ModPanel settingsPanel = new ModPanel();
settingsPanel.addLabel("", 475.0f, 700.0f, (me) -> {
    if (me.parent.waitingOnEvent) {
        me.text = "按下键";
    } else {
        me.text = "更改控制台热键 (" + Keys.toString(DevConsole.toggleKey) + ")";
    }
});

settingsPanel.addButton(350.0f, 650.0f, (me) -> {
    me.parent.waitingOnEvent = true;
    oldInputProcessor = Gdx.input.getInputProcessor();
    Gdx.input.setInputProcessor(new InputAdapter() {
        @Override
        public boolean keyUp(int keycode) {
            DevConsole.toggleKey = keycode;
            me.parent.waitingOnEvent = false;
            Gdx.input.setInputProcessor(oldInputProcessor);
            return true;
        }
    });
});

Texture badgeTexture = new Texture(Gdx.files.internal("img/BaseModBadge.png"));
registerModBadge(badgeTexture, MODNAME, AUTHOR, DESCRIPTION, settingsPanel);
```

# 延伸阅读

查看 `basemod.BaseModInit` 以了解用于创建 **BaseMod** 模组徽章的代码。