# CustomCard 构造函数
`CustomCard(String id, String name, String img, int cost, String rawDescription, CardType type, CardColor color, CardRarity rarity, CardTarget target)`
* `id` - 卡牌的 id
* `name` - 卡牌的名称
* `img` - 卡牌的图片路径（图片路径从 `jar` 文件的根目录开始）（250px x 190px）；较大版本的图片路径应为 img + "_p"，例如，如果 img 是 "my_card.png"，则肖像版本应为 "my_card_p.png"。对于测试版艺术，文件名应为 "my_card_b.png"，肖像版本应为 "my_card_b_p.png"。
* `cost` - 卡牌的能量消耗
* `rawDescription` - 卡牌的描述
* `type` - 卡牌类型，例如 `ATTACK`、`SKILL`、`POWER`
* `color` - 卡牌颜色；基础游戏选项有 `RED`、`GREEN`、`COLORLESS`、`CURSE`、`STATUS`，但你也可以使用自定义颜色
* `rarity` - 卡牌稀有度，例如 `COMMON`、`UNCOMMON`、`RARE`
* `target` - 卡牌的目标类型，例如它是否针对 `ENEMY`、`ALL_ENEMIES`、`SELF` 等

## 自定义每张卡牌纹理
以下方法可以在构造函数中调用，但是如果你想在以后更改纹理，你可以随时调用这些方法来更改纹理。

### 卡牌背景
`setBackgroundTexture(String smallTexturePath, String largeTexturePath)`
* `smallTexturePath` - 纹理路径（512 x 512 像素）。
* `largeTexturePath` - 检查视图纹理路径（1024 x 1024 像素）。

### 卡牌能量球
`setOrbTexture(String smallTexturePath, String largeTexturePath)`
* `smallTexturePath` - 能量球纹理路径（512 x 512 像素）。
* `largeTexturePath` - 检查视图能量球纹理路径（164 x 164 像素）。

### 卡牌稀有度横幅
`setBannerTexture(String smallTexturePath, String largeTexturePath)`
* `smallTexturePath` - 纹理路径（512 x 512 像素）。
* `largeTexturePath` - 检查视图纹理路径（1024 x 1024 像素）。

# 注册
为了使用下面的方法添加或移除卡牌，你必须在主模组文件中实现 `EditCardsSubscriber`，然后重写 `receiveEditCards` 方法。在该方法内部，你应该添加或移除卡牌。

* `BaseMod.addCard(AbstractCard card)`（注意：`CustomCard` 继承自 `AbstractCard`）。
* `BaseMod.removeCard(AbstractCard card)` 从游戏中移除一张卡牌（注意：移除由事件使用的卡牌目前未经测试/未定义行为）

# CustomCard 示例

假设你想创建一张名为 `Flare` 的卡牌，该卡牌在未升级时对敌人造成 `3` 点伤害并使其受到 `1` 层易伤效果，升级后对敌人造成 `6` 点伤害并使其受到 `2` 层易伤效果。

如果卡牌将是 `RED`，并且其艺术位于 jar 文件中的 `img/my_card_img.png`，以下代码将创建此卡牌：

```java
import com.megacrit.cardcrawl.actions.AbstractGameAction;
import com.megacrit.cardcrawl.actions.common.ApplyPowerAction;
import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.cards.DamageInfo;
import com.megacrit.cardcrawl.characters.AbstractPlayer;
import com.megacrit.cardcrawl.dungeons.AbstractDungeon;
import com.megacrit.cardcrawl.monsters.AbstractMonster;
import com.megacrit.cardcrawl.powers.VulnerablePower;

import basemod.abstracts.CustomCard;

public class Flare
extends CustomCard {
    public static final String ID = "myModID:Flare";
    private static CardStrings cardStrings = CardCrawlGame.languagePack.getCardStrings(ID);
    // 获取包含显示在游戏中的字符串的对象。
    public static final String NAME = cardStrings.NAME;
    public static final String DESCRIPTION = cardStrings.DESCRIPTION;
    public static final String IMG_PATH = "img/my_card_img.png";
    private static final int COST = 0;
    private static final int ATTACK_DMG = 3;
    private static final int UPGRADE_PLUS_DMG = 3;
    private static final int VULNERABLE_AMT = 1;
    private static final int UPGRADE_PLUS_VULNERABLE = 1;

    public Flare() {
        super(ID, NAME, IMG_PATH, COST, DESCRIPTION,
        		AbstractCard.CardType.ATTACK, AbstractCard.CardColor.RED,
        		AbstractCard.CardRarity.UNCOMMON, AbstractCard.CardTarget.ENEMY);
        this.magicNumber = this.baseMagicNumber = VULNERABLE_AMT;
        this.damage=this.baseDamage = ATTACK_DMG;
        
        this.setBackgroundTexture("img/custom_background_small.png", "img/custom_background_large.png");

        this.setOrbTexture("img/custom_orb_small.png", "img/custom_orb_large.png");

        this.setBannerTexture("img/custom_banner_large.png", "img/custom_banner_large.png");
    }

    @Override
    public void use(AbstractPlayer p, AbstractMonster m) {
    	AbstractDungeon.actionManager.addToBottom(new com.megacrit.cardcrawl.actions.common.DamageAction(m,
				new DamageInfo(p, this.damage, this.damageTypeForTurn),
				AbstractGameAction.AttackEffect.SLASH_DIAGONAL));
    	AbstractDungeon.actionManager.addToBottom(new ApplyPowerAction(m, p, new VulnerablePower(m, this.magicNumber, false), this.magicNumber, true, AbstractGameAction.AttackEffect.NONE));
    }

    @Override
    public AbstractCard makeCopy() {
        return new Flare();
    }

    @Override
    public void upgrade() {
        if (!this.upgraded) {
            this.upgradeName();
            this.upgradeDamage(UPGRADE_PLUS_DMG);
            this.upgradeMagicNumber(UPGRADE_PLUS_VULNERABLE);
        }
    }
}
```

# 关于检查视图的注意事项

在编年史中的卡牌库屏幕中，有一个检查视图可以显示你的卡牌的较大版本。此视图位置会根据原始图像位置自动找到，并在名称中添加 `_p`。此艺术品的尺寸应为 500px x 380px。名称更改的一个示例为 `img/my_card.png` 变为 `img/my_card_p.png`。