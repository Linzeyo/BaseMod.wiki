# 设置 IntelliJ 以进行《杀戮尖塔》模组开发

IntelliJ 将是你进行所有模组开发的环境。你可以在[这里](https://www.jetbrains.com/idea/download/)下载它。

## 开始一个新项目

当你第一次启动 IntelliJ 时，你会看到这个非常重要的主题选择窗口。

![](https://cdn.discordapp.com/attachments/478705112773034004/482040748037111818/unknown.png)

建议使用 Darcula 主题，因为长时间盯着亮色主题会让你的眼睛感到疲劳。

之后，IntelliJ 会给你一个 `Create New Project` 的选项。

![](https://i.imgur.com/NxYFb6D.png)

将左侧的项目类型设置为 Maven，并将项目 SDK 设置为 Java 1.8。（导航到你安装 JDK 的文件夹。）

![](https://i.imgur.com/mZDhWhS.png)

继续并给你的模组设置一个你喜欢的 ID。

![](https://i.imgur.com/dWS14vM.png)

然后将其保存到你的 `my_mods` 目录中。

![](https://i.imgur.com/vdMDwW8.png)

它会打开你新生成的 `pom.xml` 文件。在该空间中复制粘贴这个示例 `pom.xml`。然后在右下角点击导入更改（Import Changes）。

示例 pom.xml: [链接](https://gist.github.com/alexdriedger/fb74397086ee80073417f19d6305bb05)

![](https://cdn.discordapp.com/attachments/398373038732738570/538281373019013130/unknown.png)

# 依赖项

将 `ModTheSpire.jar` 和 `BaseMod.jar` 复制到你之前创建的 `lib` 文件夹中。然后，转到你的《杀戮尖塔》文件夹，并将 `desktop-1.0.jar` 复制到 `lib` 文件夹中。

现在按下 Ctrl+Alt+Shift+S 打开项目结构，并点击左侧的模块。勾选所有的依赖项并点击 `Apply`。

![](https://i.imgur.com/zcsFzzJ.png)

所有的代码都将放到 `your_mod\src\main\java` 中。只需右键点击目录并选择 `New > Class` 创建一个新文件。你也可以通过选择 `New > Directory` 创建目录。

# 构建

你可以通过导航至 `View > Tool Windows > Maven Projects` 构建你的项目。它会打开这个侧边窗口：

![](https://i.imgur.com/7aaKFdc.png)

展开 `Lifecycle` 并双击 `package`

![](https://cdn.discordapp.com/attachments/398373038732738570/485632315901345802/idea64_2018-09-01_19-08-21.png)

它将输出一个 `.jar` 文件，你可以将其用作 `pom.xml` 指定目录中的模组。

```xml
<target>
    <copy file="target/ExampleMod.jar" tofile="../lib/ExampleMod.jar"/> // tofile 位置是你可以找到已编译的 .jar 文件的位置
</target>
```

## 实际进行模组开发！

你可以在教程的下一部分[这里](https://github.com/Linzeyo/BaseMod/wiki/Starting-Your-Mod)开始制作你的模组