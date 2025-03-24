# 概述

屏幕后期处理器在所有内容渲染完成后生效。它将屏幕作为纹理输入，您可以通过任何转换重新渲染它到屏幕上。

## 实现后期处理器

一个基本的无操作后期处理器如下所示：

```java
import basemod.interfaces.ScreenPostProcessor;
import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.OrthographicCamera;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.graphics.g2d.TextureRegion;

public class NoOpScreenPostProcessor implements ScreenPostProcessor {
    @Override
    public void postProcess(SpriteBatch sb, TextureRegion textureRegion, OrthographicCamera camera) {
        sb.setColor(Color.WHITE);
        sb.setBlendFunction(GL20.GL_ONE, GL20.GL_ZERO);
        sb.draw(textureRegion, 0, 0);   // 按原样渲染帧
    }
}
```

您可能希望对帧进行转换，例如此示例水平翻转屏幕。

```java
import basemod.interfaces.ScreenPostProcessor;
import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.graphics.GL20;
import com.badlogic.gdx.graphics.OrthographicCamera;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.graphics.g2d.TextureRegion;

public class SampleScreenPostProcessor implements ScreenPostProcessor {
    @Override
    public void postProcess(SpriteBatch sb, TextureRegion textureRegion, OrthographicCamera camera) {
        sb.setColor(Color.WHITE);
        sb.setBlendFunction(GL20.GL_ONE, GL20.GL_ZERO);

        textureRegion.flip(true, false);
        // 渲染翻转后的屏幕
        sb.draw(textureRegion, 0, 0);
        textureRegion.flip(true, false);
    }

    // 此方法是可选的。
    // 优先级较高的后期处理器在优先级较低的后期处理器之后运行。
    @Override
    public int priority() {
        return 50;
    }
}
```

## 注册后期处理器

在您希望的任何地方运行以下代码。它将在当前帧中生效。

```java
ScreenPostProcessor postProcessor = new SampleScreenPostProcessor();
ScreenPostProcessorManager.addPostProcessor(postProcessor);
```

## 移除后期处理器

当不再需要后期处理器时，不要忘记清理它。

```java
ScreenPostProcessorManager.removePostProcessor(postProcessor);
```

## 额外的uniforms

BaseMod将一组额外的uniforms传递给自定义着色器。

```glsl
uniform float u_scale;
uniform vec2 u_screenSize;

// 这些uniforms在下方定义：
// u_scale = com.megacrit.cardcrawl.core.Settings.scale;
// u_screenSize = vec2(com.megacrit.cardcrawl.core.Settings.WIDTH, com.megacrit.cardcrawl.core.Settings.HEIGHT);
```