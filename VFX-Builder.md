```markdown
# VFX 构建器

使用声明式原语构建您自己的视觉效果！这将快速轻松地构建简单的视觉效果，而不会陷入数学的困境。

## 如何使用：
您可以将方法链接在一起以描述所需的视觉效果行为，然后使用 `build()` 方法获取 AbstractGameEffect 实例。

示例：

向敌人发射一颗不断增长的星星。它始于玩家，持续 0.8 秒，大小从 80% 增长到 220%，
颜色为黄色，随着移动速度越来越快，并顺时针旋转。

```java
AbstractGameEffect shootStar = new VfxBuilder(ImageMaster.TINY_STAR, p.drawX, m.hb.cY, 0.8f)
    .scale(0.8f, 2.2f, VfxBuilder.Interpolations.SWING)
    .setColor(Color.GOLD)
    .moveX(p.drawX, m.drawX, VfxBuilder.Interpolations.EXP5IN)
    .rotate(-400f)
    .build()
```

从上方掉下一块石头。它会反弹并逐渐出现和消失。它还会在中途播放声音。
```java
AbstractGameEffect rockEffect = new VfxBuilder(rockTexture, m.hb.cX, 0f, 2f)
    .moveY(Settings.HEIGHT, m.hb.y + m.hb.height / 6, VfxBuilder.Interpolations.BOUNCE)
    .fadeIn(0.25f)
    .fadeOut(0.25f)
    .setScale(1.25f * m.hb.width / t.getWidth())
    .playSoundAt(0.35f,"BLUNT_HEAVY")
    .build();
```

一个球飞起并被拉到屏幕外。

```java
AbstractGameEffect ballEffect = new VfxBuilder(ballTexture, 1.5f)
    .velocity(MathUtils.random(45f, 135f), 300f)
    .gravity(1000f)
    .build();
```
## 可用方法

| 方法名称 | 描述 | 备注 |
| ----------- | ----------- | ------- |
| setX | 将水平位置设置为常量值 | 控制位置的函数 |
| setY | 将垂直位置设置为常量值 | 会相互覆盖。换句话说，调用 `.arc(...)` |
| moveX | 从一个点水平动画到另一个点 | 在调用 `.moveY(...)` 之后会导致未定义的行为。 |
| moveY | 从一个点垂直动画到另一个点 | |
| oscillateX | 水平来回动画 | |
| oscillateY | 垂直来回动画 | |
| arc | 沿着圆弧动画 | |
| gravity | 以恒定加速度向下（或向上）拉动 | |
| velocity | 以恒定速度朝一个方向动画 | |
| setColor | 为图像着色 | 颜色将被复制，因此可以使用 `Color.BLUE` |
| useAdditiveBlending | 渲染时使用加法混合 | |
| setAlpha | 将透明度设置为常量值 | |
| fadeIn | 从透明淡入到完全不透明 | |
| fadeOut | 淡出到完全透明 | |
| oscillateAlpha | 在两个值之间振荡透明度 | |
| setScale | 将绘制比例设置为常量值 | |
| scale | 动画绘制比例 | |
| oscillateScale | 在两个值之间振荡绘制比例 | |
| setAngle | 将绘制角度设置为常量值 | |
| rotateTo | 从一个值动画到另一个值 | |
| rotate | 以恒定速度旋转绘制角度 | |
| wobble | 在两个值之间来回动画绘制角度 | |
| playSoundAt | 播放音效 | |
| triggerVfxAt | 触发另一个（组）视觉效果 | 要使用这些函数触发视觉效果，您需要传递一个 `BiFunction` |
| emitEvery | 定期触发另一个视觉效果 | 它会使用当前的 x 和 y 位置并返回一个新的 `AbstractGameEffect` |
| andThen | 开始动画的一个新阶段 | |
| postRender | 在每帧渲染后调用一个函数 | 这可以帮助您进行任何自定义渲染，如文本或多个图像 |
| whenStarted | 在开始此动画阶段后调用一个函数 | |
| whenComplete | 在此动画阶段结束时调用一个函数 | |

## 插值

许多动画方法可以接受一个插值参数。请参阅 [libGDX 插值文档](https://libgdx.com/wiki/math-utils/interpolation) 以获取各种插值类型的有用图表。提供以下插值：

- LINEAR
- BOUNCE
- BOUNCEIN
- BOUNCEOUT
- CIRCLE
- CIRCLEIN
- CIRCLEOUT
- ELASTIC
- ELASTICIN
- ELASTICOUT
- EXP5
- EXP5IN
- EXP5OUT
- EXP10
- EXP10IN
- EXP10OUT
- FADE
- POW2
- POW2IN
- POW2IN_INVERSE
- POW2OUT
- POW2OUT_INVERSE
- POW3
- POW3IN
- POW3IN_INVERSE
- POW3OUT
- POW3OUT_INVERSE
- POW4
- POW4IN
- POW4OUT
- POW5
- POW5IN
- POW5OUT
- SINE
- SINEIN
- SINEOUT
- SMOOTH
- SMOOTH2
- SMOOTHER
- SWING
- SWINGIN
- SWINGOUT
```