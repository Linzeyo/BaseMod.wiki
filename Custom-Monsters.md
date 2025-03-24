# 添加怪物

实际上你并不是添加“怪物”，而是添加“遭遇”。添加一个遭遇是一个两步过程，首先你必须注册怪物，然后将遭遇添加到一个地牢。

这个 API 应该在 `receivePostInitialize` 中调用。

## 注册怪物

`addMonster(String encounterID, BaseMod.GetMonster monster)`

`addMonster(String encounterID, String name, BaseMod.GetMonster monster)`

`addMonster(String encounterID, BaseMod.GetMonsterGroup group)`

`addMonster(String encounterID, String name, BaseMod.GetMonsterGroup group)`

* `encounterID`：这组怪物的 ID。
* `name`（可选）：在运行历史屏幕上怪物应该被称为的名字。如果没有给出，BaseMod 会自动为你生成一个名字。
* `monster`：一个返回新创建的怪物实例的 lambda。
* `group`：一个返回包含你怪物的 `MonsterGroup` 新实例的 lambda。

## 将遭遇添加到地牢

`addMonsterEncounter(String dungeonID, MonsterInfo encounter)`

`addStrongMonsterEncounter(String dungeonID, MonsterInfo encounter)`

`addEliteEncounter(String dungeonID, MonsterInfo encounter)`

* `dungeonID`：你想将遭遇添加到其池中的地牢 ID。（例如 `Exordium.ID`，`TheCity.ID`，`TheBeyond.ID`）。
* `encounter`：一个包含你注册的 `encounterID` 和遭遇出现概率的 `MonsterInfo`。

## 示例
```Java
public void receivePostInitialize()
{
    // 添加一个单怪物遭遇
    BaseMod.addMonster(MyMonster.ID, () -> new MyMonster());
    // 添加一个多怪物遭遇
    BaseMod.addMonster("MyMonsters", () -> new MonsterGroup(new AbstractMonster[] {
            new MyMonster(),
            new MyMonster2()
    }));

    BaseMod.addMonsterEncounter(TheCity.ID, new MonsterInfo(MyMonster.ID, 5));
    BaseMod.addStrongMonsterEncounter(TheBeyond.ID, new MonsterInfo("MyMonsters", 10));
}
```

# 添加 Boss

添加一个新的 Boss 需要像注册怪物一样注册它（见上文“注册怪物”）。

注册 Boss 后，用以下方法将其添加到地牢中：

`addBoss(String dungeon, String bossID, String mapIcon, String mapIconOutline)`

* `dungeon`：你想将遭遇添加到其池中的地牢 ID。（例如 `Exordium.ID`，`TheCity.ID`，`TheBeyond.ID`）。
* `bossID`：用于用 `addMonster` 注册 Boss 的 ID。
* `mapIcon`：用于在地图上作为 Boss 图标的图像路径。
* `mapIconOutline`：用于在地图上作为 Boss 图标轮廓的图像路径。

## 示例
```Java
public void receivePostInitialize()
{
    BaseMod.addMonster(MyBoss.ID, () -> new MyBoss());

    BaseMod.addBoss(Exordium.ID, MyBoss.ID,
            "images/mymod/ui/map/boss/myBoss.png",
            "images/mymod/ui/map/bossOutline/myBoss.png");
}
```