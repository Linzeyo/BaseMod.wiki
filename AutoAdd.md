# AutoAdd功能说明

AutoAdd模块允许模组开发者简化卡牌/遗物等内容的BaseMod注册流程，无需再手动逐个添加。例如替代以下传统写法：
```java
@Override
public void receiveEditCards()
{
    // 无需再这样手动添加
    BaseMod.addCard(new MyCard1());
    BaseMod.addCard(new MyCard2());
    BaseMod.addCard(new MyCard3());
    // 等等...
}
```

# 接口文档
### 配置方法
* `AutoAdd(String modID)`
  * `modID` : 指定要扫描类文件的模组ID
* `overrideClassPool(ClassPool pool)`
  * `pool` : 设置AutoAdd用于查找类的javassist类池
  * 默认使用`Loader.getClassPool()`
  * ***注意：** 通常仅在[Raw补丁](https://github.com/kiooeht/ModTheSpire/wiki/SpirePatch#raw)中使用AutoAdd时需要修改此参数*
* `setDefaultSeen(boolean seen)`
  * `seen` : 设置卡牌默认是否可见
  * 默认卡牌不可见
* `packageFilter(String packageName)`
  * `packageName` : 指定要扫描的包路径（如`"mymod.cards"`），此包外的类将被忽略
* `packageFilter(Class<?> packageClass)`
  * `packageClass` : 通过类对象指定要扫描的包（如`MyAbstractCard.class`），该包外的类将被忽略
* `filter(ClassFilter filter)`
  * `filter` : 自定义类过滤器，用于控制扫描过程中包含/排除哪些类

### 使用方法
* `<T> Collection<CtClass> findClasses(Class<T> type)`
  * 查找所有继承自`type`的非抽象类和非接口类
  * *包含*带有`@AutoAdd.Ignore`注解的类
* `<T> void any(Class<T> type, BiConsumer<Info, T> add)`
  * 类似`findClasses`查找类，获取其注解信息（见下文），然后调用给定的函数/lambda表达式`add`
  * *排除*带有`@AutoAdd.Ignore`注解的类（见下文）
  * 类必须具有无参构造函数（或被忽略），否则会导致崩溃
* `void cards()`
  * 查找所有卡牌并通过BaseMod注册（`BaseMod.addCard`），可设置是否可见

## 注解说明
以下注解可修饰类以改变AutoAdd的行为：
* `@AutoAdd.Ignore`
  * 带有此注解的类将被AutoAdd完全忽略
* `@AutoAdd.Seen`
* `@AutoAdd.NotSeen`
  * 这两个注解会覆盖AutoAdd的默认可见设置，强制标记卡牌为可见/不可见

# 使用示例
## 基础卡牌自动添加
```java
@Override
public void receiveEditCards()
{
    // 自动添加MyAbstractCard所在包（及子包）中的所有卡牌
    // 并将所有添加的卡牌设为可见状态
    new AutoAdd(MyModID)
        .packageFilter(MyAbstractCard.class)
        .setDefaultSeen(true)
        .cards();
}
```

## 为模组角色自动添加专属遗物
```java
@Override
public void receiveEditRelics()
{
  // 查找MyRelic所在包中所有继承CustomRelic的遗物
  // 保持默认不可见，仅标记了@AutoAdd.Seen的遗物可见
  new AutoAdd(MyModID)
          .packageFilter(MyRelic.class)
          .any(CustomRelic.class, (info, relic) -> {
            BaseMod.addRelicToCustomPool(relic, MY_CHARACTER_COLOR);
            if (info.seen) {
              UnlockTracker.markRelicAsSeen(relic.relicId);
            }
          });
}
```