# Spine/Dragonbones 动画（游戏原生）

**Spine** 是 Megacrit 用来创建动画的工具包，因此 Spine 在游戏引擎中的支持最好，相比于下面的两个选项，性能损失更小。然而，Spine 的许可证费用为 99 美元，这对于大多数人来说有点超出他们愿意为 Slay the Spire 模组支付的费用。如果你已经拥有它，那太好了！但对我们大多数人来说，有 **Dragonbones**，它可以导出为 Spine 格式。**[在此获取](https://docs.egret.com/dragonbones/en)**（[Dragonbones 也在 GitHub 上！](https://github.com/DragonBones)）

Dragonbones 主要用于骨骼动画，就像 Spine 和 Spriter 一样，不过你也可以[支持精灵动画](http://getting-started-dragonbones.blogspot.com/2018/12/how-to-animate-sequence-of-png.html)。无论哪种方式，确保在创建新项目时选择骨架模板 - 然后开始你的魔法吧！

![选择骨架模板的图片示例](https://i.imgur.com/u1qhbK7.png)

> 动画时的一些注意事项 -

> 线交叉的点应该是动画的“地板”。

> Slay the Spire 以 30fps 运行动画，而 Dragonbones 默认是 24fps。开始计时前请确保更新。

> 虽然 Dragonbones 支持每个动画曲线的多个点，但游戏引擎不支持，并且使用它们时不会正确渲染你的动画曲线。

![具有多个点的曲线](https://i.imgur.com/OcYJn2C.png)

> 上图这样的曲线在游戏引擎中会默认变为线性变换。因此你必须不幸地限制自己只能操作曲线的起点和终点。

一旦你的动画完成，使用这些设置导出

![Dragonbones 导出推荐设置的图片示例](https://i.imgur.com/eHkQRdm.png)

* **数据配置 - 类型** 必须是 **Spine**。
* **纹理配置 - 图片类型** 必须是 **纹理图集**。
* 虽然现在可能不再是这样，但旧版本的 Dragonbones 如果 **项目名称** 未设置为 **skeleton** 会导致问题，所以请记住这一点。

要将动画实际放入游戏中，就像下面的 Spriter 一样，在你的类 **继承** `CustomPlayer` 的构造函数中，使用 `CustomPlayer` 构造函数调用 `super()` - 插入你的自定义角色的相关数据。

![自定义角色构造函数示例](https://i.imgur.com/bMgWBNz.png)

然后使用 `AnimationState.TrackEntry e = state.setAnimation(0, "YourAnimationName", true);` 启动你的动画

然后你应该可以开始了！

# Spriter 动画

从 https://brashmonkey.com/forum/index.php?/files/category/8-software/ 获取 **Spriter** 并用它来创建你的动画。这将需要将你的角色模型拆分为单独的纹理，以便你可以单独移动它们，并且需要一些骨骼动画的知识。试着在 YouTube 上搜索“spriter tutorial”。这是 BrashMonkey 的官方教程播放列表 https://www.youtube.com/playlist?list=PL8Vej0NhCcI5sxOT64-Z31LW59VUyAVfr。一旦你制作了 spriter 文件，将其复制到你的模组资源目录中。然后在定义你的 **继承** `CustomPlayer` 的类时，当你调用 `super` 时，你会使用这个构造函数：

```Java
	public CustomPlayer(String name, PlayerClass playerClass, String[] orbTextures, String orbVfxPath, float[] layerSpeeds, AbstractAnimation animation)
```

对于 `animation` 参数，你需要传递一个 `basemod.animations.SpriterAnimation` 的实例，它有一个非常简单的构造函数：`public SpriterAnimation(String filepath)`。只需将 spriter 文件的路径传递给 `SpriterAnimation` 构造函数，你就应该可以使用 **Spriter** 制作的动画。

# G3DJ 动画（旧的，难用的，且有性能损失）

要制作自定义角色动画，你需要 Blender 和 fbx-conv：
* Blender (https://www.blender.org/)
* fbx-conv (https://github.com/libgdx/fbx-conv)

在 Blender 中，你应该只创建一堆带有角色艺术的纹理四边形。（你需要能够以平面形式导入图片）。查找一些 2D 动画教程，看看如何做到这一点并制作动画。你需要这些动画：（TODO 列出 StS 所需的动画）。

你必须在 xy 平面上制作角色四边形，纹理朝向负 Z 方向。在 Blender 中开启 `Backface Culling`，以便你可以判断你的纹理是否正确朝向。

从 Blender 导出到 `fbx` 时，你 **应该** 能够保持默认设置，但这里是要求：
* 初始比例应为 `1.0`，在测试时调整到看起来合适的比例
* `Y-up`
* `forward: -Z`

然后在使用 fbx-conv 将 fbx 转换为 g3db 或 g3dj 文件时，你需要使用 `-f` 标志来翻转纹理，因为否则一切都会倒置。

libgdx 支持两种文件格式：`g3db` 和 `g3dj`。`g3db` 是二进制格式，而 `g3dj` 是 json 格式。目前我们只支持从 json 格式加载，但我会尽快让 `g3db` 加载工作。

看看这个例子（https://github.com/gskleres/FruityMod-StS），了解一旦你制作了这些文件，如何让角色使用它们。这个特性目前支持不太好，所以如果你需要帮助，请加入 StS Discord 的 `unsupported-modding` 频道。

以下是加载 g3dj 文件的示例：

```java
		// 模型加载器需要一个二进制 json 读取器来解码
		JsonReader jsonReader = new JsonReader();
		
		// 创建一个传入我们的 json 读取器的模型加载器
		G3dModelLoader modelLoader = new G3dModelLoader(jsonReader);
		
		// 现在按名称加载模型
		myModel = modelLoader.loadModel(Gdx.files.internal("data/seeker.g3dj"));

                // 为了让透明纹理工作 - 我不知道为什么
 		for (Material mat : myModel.materials) {
 			mat.set(new BlendingAttribute(GL20.GL_SRC_ALPHA, GL20.GL_ONE_MINUS_SRC_ALPHA));
 		}
		
		// 现在创建一个实例。实例保存你模型的定位数据等
		myInstance = new ModelInstance(myModel, 0, 0, 10.0f);

		// fbx-conv 应该为你执行这个旋转... 它似乎没有
		myInstance.transform.rotate(1, 0, 0, -90);

		// 你使用 AnimationController 来控制动画。每个控制器绑定到模型实例
		controller = new AnimationController(myInstance);
		// 按名称选择当前动画
		controller.setAnimation("bottom|idle", 1, new AnimationListener() {

			@Override
			public void onEnd(AnimationDesc animation) {
				// 当当前动画完成时将调用此方法。
				// 排队另一个名为 "Jump" 的动画。
				// 传递一个负数到循环计数循环永远。1f 为正常速度。
				controller.queue("bottom|idle", -1, 1f, null, 0f);
			}

			@Override
			public void onLoop(AnimationDesc animation) {
				// TODO 自动生成的方法存根

			}

		});
```

`receiveModelRender(ModelBatch batch, Environment env)` 函数中需要的代码：

```java
		controller.update(Gdx.graphics.getDeltaTime());
        batch.render(myInstance, env);
```