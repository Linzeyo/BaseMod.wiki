# API
要添加自定义的顶部面板项目，您需要在Basemod中注册您的项目，您应该在`PostInitializeSubscriber`的`receivePostInitialize`回调中执行此操作。

* `BaseMod.addTopPanelItem(TopPanelItem topPanelItem)` - 这是您用来在Basemod中注册顶部面板项目的方法。这是Basemod将项目添加到顶部面板所需的全部内容。

# 示例
`TopPanelItem`类应被扩展以创建您的TopPanelItem。
```Java
public class TopPanelItemExample extends TopPanelItem {
    private static final Texture IMG = new Texture("yourmodresources/images/icon.png");
    public static final String ID = "yourmodname:TopPanelItemExample";

    public TopPanelItemExample() {
        super(IMG, ID);
    }

    @Override
    protected void onClick() {
        // 您的单击代码
    }
}
```