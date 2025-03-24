# 动态变量
在基础游戏中，卡牌使用 !D! 或 !M! 等值在卡牌上显示数字。如果您希望将数字放置在您的卡牌上，但基础游戏中的动态变量（!D!，!M!，!B!）不适合您或已被使用，那么您可以创建自己的动态变量。

# 示例
```java
public class MyVariable extends DynamicVariable
{
    @Override
    public String key()
    {
        return "myKey"; 
        // 您在本地化文件中放置在 ! 之间以显示您的值的内容。例如，!myKey!。
    }

    @Override
    public boolean isModified(AbstractCard card)
    {
        return myBoolean;
        // 如果值与基础值不同，则设置为 true。
    }

    @Override
    public void setIsModified(AbstractCard card, boolean v)
    {
        // 做一些事情以便 isModified 方法返回值 v。
        // 如果您希望 smith 升级预览正常工作，则此方法是必要的。
    }

    @Override
    public int value(AbstractCard card)
    {
        return myInt;
        // 动态变量将在您的卡牌上设置的值。通常使用您在卡牌上存储的某种 int。
    }

    @Override
    public int baseValue(AbstractCard card)
    {
        return myInt;
        // 通常应该只是上面的值。
    }

    @Override
    public boolean upgraded(AbstractCard card)
    {
        return myBoolean;
        // 如果卡牌升级且值已更改，则应返回 true。
    }
```

然后在 `receiveEditCards` 中注册此变量。

`BaseMod.addDynamicVariable(new MyVariable());`