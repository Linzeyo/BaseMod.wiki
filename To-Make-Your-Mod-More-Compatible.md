很多人会同时安装多个mod，因此最好让你的mod与其他mod兼容。然而，由于大多数时候你只会启用自己的mod进行测试，所以很难考虑这些事情。

本指南旨在提供大部分关于兼容性的建议。最终，遵循本指南通常就足够了，你不必担心这些问题。


## 简短摘要

如果你使用 [StS-Default Mod Base](https://github.com/Gremious/StS-DefaultModBase) 作为你的编码基础，只需将所有 `theDefault` 实例更改为你的mod名称即可。如果你没有使用它，请查看 [Mystic](https://github.com/JohnnyDevo/The-Mystic-Project) 的代码结构并遵循它。


## 防止重复的ID或路径

### 为你的ID添加前缀

每张卡牌、能量或遗物都有一个唯一的ID。它在你的代码中定义如下：
`public static final String ID = "Strike_Default"`
Slay the Spire使用此ID来区分其他卡牌、能量或遗物，这意味着如果任何两个ID发生冲突会有问题。当然，你不会制作两个具有相同ID的卡牌，但如果与其他mod的ID冲突怎么办？

解决方案很简单。为你的ID添加 `yourmodname:` 前缀，使其看起来像这样：`yourmodname:strike_default`
这样，除非其他mod本身与你的mod同名，否则你的ID与其他mod冲突的可能性很小。

### 将你的资源文件放在以你的mod命名的子目录中

所有mod的资源文件夹被复制到同一个目录中，如果它们具有完全相同的路径，一个文件将覆盖另一个文件。

为防止这种情况，将所有资源文件移动到一个唯一的子目录中，这样路径就不会相同。所以，不是 `resources/localization/relics.json`，而是 `resources/yourmodname/localization/relics.json`。

如果你查看旧的mod并遵循它们的代码结构，这个问题非常常见（[示例1](https://github.com/Linzeyo/BaseMod/issues/151)，[示例2](https://github.com/kiooeht/ModTheSpire/issues/121)）。如果你需要好的示例，请查看 [StS-Default Mod Base](https://github.com/Gremious/StS-DefaultModBase), [Hubris](https://github.com/kiooeht/Hubris) 或 [Mystic](https://github.com/JohnnyDevo/The-Mystic-Project)。


## SpirePatch

### 除非绝对必要，你不应使用替换补丁

替换补丁将完全替换目标方法。如果你使用它，任何其他尝试补丁相同方法的mod将无法工作。


## 与其他流行mod的兼容性

### 当你需要最大手牌大小时使用 `BaseMod.MAX_HAND_SIZE`

在Slay the Spire的基础游戏中，你的手牌始终限制在10张。然而，BaseMod使得可以更改此值，许多内容mod都有改变它的遗物。为了让这些遗物正常工作，你需要检查 BaseMod.MAX_HAND_SIZE 而不是硬编码10作为最大手牌大小。

### 确保你的角色的起始遗物在其他角色上不会崩溃

基础游戏不允许你获取其他角色的起始遗物，所以你可能不会关心它们在其他角色上如何工作。然而，[InfiniteSpire](https://github.com/GraysonnG/InfiniteSpire) 的 Prism of Light 事件以及 [Hubris](https://github.com/kiooeht/Hubris) 的 Backtick 遗物允许这样做。如果一个角色的起始遗物在其他角色上崩溃或软锁定，这将是很糟糕的。

注意：这并不意味着你应该制作一个对其他角色有意义效果的起始遗物。决定权在你，但起始遗物交换很少见，这意味着无论你做什么迭代都不值得花费时间和增加复杂性。