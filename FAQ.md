# 如何设置我的模组以使用 BaseMod？

这里假设你使用的是 Eclipse，但这些思路适用于任何其他的 IDE。在你按照安装说明将 **BaseMod** 设置到 **SlayTheSpire** 以将工作区设置为使用 **BaseMod** 之后，你需要将 `BaseMod.jar` 和 `ModTheSpire.jar` 都添加到你的项目的 Java Build Path 中。这将允许项目发现并使用其中包含的代码。此外，你还需要将 **SlayTheSpire** 游戏的 jar 添加到 Java Build Path 中。该 jar 的名称目前是 `desktop-1.0.jar`，你可以在 **SlayTheSpire** 文件夹中找到它。

# BaseMod 和 ModTheSpire 之间有什么区别？我应该使用哪个？

实际上你应该同时使用这两个！**BaseMod** 是建立在 **ModTheSpire** 提供的功能基础上的。**ModTheSpire** 允许我们修改基础游戏以注入补丁。而 **BaseMod** 旨在通过提供对基础游戏的 API 钩子来简化模组制作过程，而不是每个模组都需要单独创建补丁。它应当可以减少模组制作的工作量，并允许更好的代码重用。