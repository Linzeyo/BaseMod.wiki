# 设置 Eclipse

## 下载

1. Eclipse IDE: [链接](https://www.eclipse.org/downloads/download.php?file=/oomph/epp/oxygen/R2/eclipse-inst-win64.exe)
2. Maven: [链接](https://maven.apache.org/download.cgi)

## 新建项目

如果这是你第一次使用 Eclipse，打开时会提示你选择一个*工作区*位置。对于*工作区*，**不要**使用默认工作区。相反，我们将使用你的 `my_mods` 文件夹作为工作区。如果你已经使用了默认工作区或之前使用过 Eclipse，我们将切换工作区到 `my_mods`。图片中的黑条只是为了遮住一些个人信息。 ![切换工作区](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/switch_workspace.png) ![新建工作区](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/new_workspace.png)

现在我们可以继续使用 Eclipse 所称的项目来创建我们的 mod。因此，我们将进入 `文件` -> `新建` -> `Java 项目`。 ![新建 Java 项目](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/new_java_project.png) 这将弹出一个模式窗口。在项目名称的位置输入 `example_mod`，然后点击 `完成`。 ![新建 Java 项目模式窗口](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/new_java_project_modal.png)。这将为你的 mod 创建一个新项目！然而我们还没有完成，因为我们必须配置它的**依赖项**。还记得我们之前将 `ModTheSpire.jar` 和 `BaseMod.jar` 放在 `lib` 文件夹中吗？好吧，现在我们必须告诉 Eclipse 我们实际上将依赖项放在那里，因为它不会自动知道。

## 依赖项
你的 mod 实际上还有一个我们之前没有下载的依赖项（因为如果我们之前下载它，那将是盗版）。这是因为我们现在需要 `desktop-1.0.jar` 作为依赖项。因此，从你的 **Slay The Spire** 目录中复制它到 `lib`，使你的 `lib` 文件夹现在看起来像这样。 ![最终的 Lib 文件夹](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/final_lib_folder.png)。

要告诉 Eclipse 这些依赖项，我们需要进入你的 `example_mod` 的设置。为此，右键点击 `example_mod`，然后下拉到 `属性`。 ![属性](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/mod_properties.png)。

从这里我们将进入 `Java 构建路径` -> `库`。 ![构建路径](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/build_path.png)。

现在使用 `添加外部 JARs...` 添加 `ModTheSpire.jar`、`BaseMod.jar` 和 `desktop-1.0.jar`。添加所有这些后点击确定。它应该看起来像这样： ![所有 Jars](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/all_jars.png)。

## Maven
Slay The Spire 的 mod 大部分使用 [Maven](https://maven.apache.org/) 进行构建。如果你还没有安装 Maven，请先安装它。Maven 要求你的 mod 的文件夹结构以特定方式设置。具体来说，所有的源代码都需要在 `src/main/java` 文件夹中。为此，请返回到你的 mod 的设置。 ![再次属性](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/mod_properties.png)。

从这里我们将进入 `Java 构建路径` -> `源代码`，然后高亮显示 `example_mod/src` 文件夹并点击 `移除` 将其移除。然后使用 `添加文件夹` 添加 `src/main/java` 作为源文件夹。完成后点击确定。它应该像这样： ![新源文件夹](https://raw.githubusercontent.com/Linzeyo/BaseMod/master/github_resources/wiki/new_source_folder.png)

你需要在顶级目录中有一个名为 `pom.xml` 的文件。这是 Maven 构建你的项目所必需的。一个示例 `pom.xml` 文件可以在这个 [gist](https://gist.github.com/alexdriedger/fb74397086ee80073417f19d6305bb05) 中找到。

确保你的依赖项指向正确的 `.jar` 文件位置。`${basedir}` 是 `pom.xml` 文件所在的目录。`..` 是父目录。

```Xml
<dependency>
    <groupId>basemod</groupId>
    <artifactId>basemod</artifactId>
    <version>2.10.0</version>
    <scope>system</scope>
    <systemPath>${basedir}/../lib/BaseMod.jar</systemPath> // systemPath 应该是 BaseMod.jar 所在的位置
</dependency>
```

使用 **`mvn package`** 构建你的 mod！Maven 将构建一个包含你 mod 的 `.jar` 文件。你的编译 `.jar` 文件位置在 `pom.xml` 文件中指定

```Xml
<target>
    <copy file="target/ExampleMod.jar" tofile="../lib/ExampleMod.jar"/> // tofile 位置是你可以找到编译 .jar 文件的位置
</target>
```

## 实际 Modding！

你可以在教程的下一部分开始制作你的 mod：

* 开始你的 Mod: [链接](https://github.com/Linzeyo/BaseMod/wiki/Starting-Your-Mod)