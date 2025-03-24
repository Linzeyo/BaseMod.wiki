# 反编译
反编译游戏将允许你（本质上）查看游戏的源代码。如果你只使用BaseMod的订阅系统，这并不是进行mod制作所必须的。然而，这是一个非常有用的工具，可以用于：

* 做任何超出BaseMod当前提供功能的mod制作
* 理解如何实现基本的卡牌效果
* 查看你想做的事情的示例，比如制作一个Action

有多种查看反编译源代码的方法。最流行的三种方法是：
* IntelliJ自带的反编译器（Fernflower），通过连续按下shift键四次并ctrl点击一个方法或类。对于for-each循环有问题，会显示为迭代器循环，这让初学者感到困惑
* JD-GUI，一个强大的编译器，具有最佳的搜索功能，但在switch-cases方面有问题
* Luyten，最精确的反编译器，但搜索功能最弱，没有嵌套的类结构显示，因此一般不如其他方法推荐

在本教程中，我们将介绍JD-GUI，因为它在大多数用例中最准确和有效。

# 如何安装和使用JD-GUI
按照以下步骤反编译游戏：

1. 下载[JD-GUI Java反编译器](http://jd.benow.ca/)。点击下载选项卡，然后获取`.jar`版本，看起来像`jd-gui-1.4.0.jar`
2. 使用`jd-gui.exe`启动JD-GUI，然后当它提示你找到一个要反编译的jar时，导航到你的**Slay The Spire**文件夹（对于Steam用户 - 检查`Program Files/Steam/steamapps/common`）并选择`desktop-1.0.jar`。如果它没有自动提示你，转到*文件* -> *打开文件...* ![打开文件图片](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/decompile_open.png)
3. 这将打开一个视图，你可以在其中查看反编译的源代码。

# 提示
## 在哪里查找代码
现在你可以完全访问反编译的源代码，你可能会有点不知所措。你面前有很多包，但你真正需要查看的包只有`com.megacrit.cardcrawl`。
![JDGUI StS代码包](https://user-images.githubusercontent.com/20698806/221273477-c87c1bf7-c3da-4813-91b0-18e5eaa54bb8.png)
在这个包内，你几乎可以找到制作mod所需的一切。对于制作角色的人来说，特别感兴趣的是actions、powers和cards包。这些包包含了基本游戏中几乎所有卡牌效果的代码。

## 如何有效导航
在你刚开始时，通过点击包可能会非常有帮助，让你对可以在哪里找到什么有一个很好的感觉。然而，如果你已经对你要找的东西有一个很好的想法，例如想看看`Dual Wield`是如何复制手牌中的卡牌的，那么有一个更简单的方法。

在窗口顶部，你会看到文件/编辑/导航等菜单，下面你会看到五个图标。第一个图标用于打开一个jar文件进行反编译。第二和第三个图标在这里非常重要。
第二个图标，带有两个彩色圆圈的文件夹，允许你搜索以你的输入开头的类。例如，输入`Strike`将显示以下内容：
![JDGUI 类型搜索窗口](https://user-images.githubusercontent.com/20698806/221275139-b39c5b6d-cd4b-427e-92ce-79c1e96b878f.png)
你也可以像输入框上方描述的那样添加通配符。所以如果你知道类名的末尾有`Action`，你可能想输入`*Action`。这种搜索**不**区分大小写。

第三个图标，手电筒，是一个非常强大的搜索工具，有许多选项来限制匹配和不匹配的内容。
![JDGUI 搜索](https://user-images.githubusercontent.com/20698806/221275574-b1b500b9-ba4a-4aa3-8e6d-6bc9c11e2032.png)
一些此功能可以帮助你的示例用例：
* 搜索代码中调用遗物的方法/钩子的位置
* 查找使用特定动作的卡牌
* 查找重写特定方法的类，等等。

你需要输入**完整的**方法、字段或类名来找到它。此外，你还需要在`搜索对象`组中至少选中一个框。这里最重要的是：
* 字段：用于变量
* 方法：用于方法
* 类型：用于类
* 字符串常量：主要用于编译器用变量替换的最终静态字符串（例如，如果你在遗物上定义了`public static final ID = "Chemical X";`，然后在某处访问ChemicalX.ID，反编译器将显示"Chemical X"）。

之后，你需要在`限制为`组中至少选中一个框。
声明是被创建或重写的字段、方法等。通常它们会有一个限定符和一个类型，比如`public int foo;`。
引用是声明项的使用。所以对于上面的例子，如果类在代码中某处有`if(foo > 10)`，这就是引用。

所以，这里有一些如何搜索某些事物的示例：
**搜索使用onAttacked钩子的类**
![onAttacked搜索](https://user-images.githubusercontent.com/20698806/221278105-7fa055cd-dac0-419f-a354-ee6200e1e668.png)

**搜索检查字段purgeOnUse的位置**
![purgeOnUse搜索](https://user-images.githubusercontent.com/20698806/221278333-9a6d0a8a-5e4a-4787-bf28-a76774be23da.png)

**搜索检查Chemical X的位置**
![ChemX搜索](https://user-images.githubusercontent.com/20698806/221278620-a8812873-d400-4ad5-9d6e-ee09818878de.png)
**注意**：这实际上是一个编译器替换的静态最终变量，请在代码中实际使用`ChemicalX.ID`。