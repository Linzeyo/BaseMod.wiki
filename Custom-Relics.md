# API
要添加遗物，您需要将遗物操作代码放在 `EditRelicsSubscriber` 的 `receiveEditRelics` 回调中。

* `addRelic(AbstractRelic relic, RelicType type)` - 这可用于将自定义遗物添加到共享池、铁族的池或寂静的池中；此方法**不应**用于向*自定义*角色添加特定遗物
* `addRelicToCustomPool(AbstractRelic relic, CardColor color)` - 这可用于将遗物添加到自定义角色的遗物池中。**不要**尝试使用此方法将遗物添加到共享池或原版角色的池中。

要从池中移除遗物，代码的位置取决于遗物是否在自定义角色的池中。注意：被移除的原版或共享遗物仍会出现在图鉴中，但不会在运行中出现。

* 对于原版或共享遗物，在 `PostInitializeSubscriber` 的 `receivePostInitialize` 回调中使用 `removeRelic(AbstractRelic relic)`
* 对于模组角色的遗物，在 `EditRelicsSubscriber` 的 `receiveEditRelics` 回调中使用 `removeRelicFromCustomPool(AbstractRelic relic, CardColor color)`

# RelicStrings
您**必须**设置 RelicStrings (参见: [Custom Strings](https://github.com/Linzeyo/BaseMod/wiki/Custom-Strings))，否则您的遗物在启动时会导致游戏崩溃。

# CustomRelic 类
可以扩展 `CustomRelic` 类以使遗物制作更容易。它为您处理加载纹理 (如果您扩展 AbstractRelic，您需要设置一个解决方法来加载纹理)。构造函数是：
* `CustomRelic(String id, Texture texture, RelicTier tier, LandingSound sfx)`

遗物纹理的大小应为 `128x128px`，其中遗物图像本身仅占据中心大约 48 到 64px 的方框。其余纹理应完全透明。

开发者提供的模板可以在[这里](https://cdn.discordapp.com/attachments/484898639391621143/529958811570798592/unknown.png)找到。将您的遗物紧密地放入最内侧的方框内。

# 示例
这是一个如何添加一个在玩家拾取时增加最大生命值的遗物的示例

```Java
public class Blueberries extends CustomRelic {
	public static final String ID = "Blueberries";
	private static final int HP_PER_CARD = 1;
	
	public Blueberries() {
		super(ID, MyMod.getBlueberriesTexture(), // 您可以在此类中创建纹理
				RelicTier.UNCOMMON, LandingSound.MAGICAL); // 这个遗物是不常见的，当您点击它时会发出魔法般的声音
	}
	
	@Override
	public String getUpdatedDescription() {
		return DESCRIPTIONS[0] + HP_PER_CARD + DESCRIPTIONS[1]; // DESCRIPTIONS 从您的本地化文件中提取
	}
	
	@Override
	public void onEquip() {
		int count = 0;
		for (AbstractCard c : AbstractDungeon.player.masterDeck.group) {
			if (c.isEthereal) { // 当装备（拾取）时，这个遗物会计算玩家的牌组中有多少张虚无牌
				count++;
			}
		}
		AbstractDungeon.player.increaseMaxHp(count * HP_PER_CARD, true);
	}
	
	@Override
	public AbstractRelic makeCopy() { // 始终重写此方法以返回您的遗物的新实例
		return new Blueberries();
	}
	
}
```