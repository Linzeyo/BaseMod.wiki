模态选择卡允许卡片在使用时向玩家提供选择。

例如，如果您想要一张卡片，该卡片可以给玩家一个随机的红色、绿色或无色卡片，并且想让玩家选择他们得到的颜色卡片，这可以通过模态选择卡实现 (https://streamable.com/gxx7t)。此示例卡片的代码可在本页底部找到。

# API #

## ModalChoiceBuilder ##

要创建模态选择，必须使用 `ModalChoiceBuilder` 类。

#### `setTitle` ####
设置模态选择的横幅标题。如果不使用，横幅标题默认为“选择一个选项”。

#### `addOption` ####
添加选项有三种方式：
* `addOption(String description, AbstractCard.CardTarget target)`
  * 使用描述和目标添加选项卡。选项标题将为“选项X”，其中X是选项的编号。如果选择，将调用回调。受 `setColor` 和 `setCallback` 影响。
* `addOption(String title, String description, AbstractCard.CardTarget target)`
  * 使用标题、描述和目标添加选项卡。如果选择，将调用回调。受 `setColor` 和 `setCallback` 影响。
* `addOption(AbstractCard card)`
  * 添加自定义卡类型。如果选择该选项，将调用卡片的 `use()` 方法。

#### `setColor` ####
设置此模态选择的未来选项卡的颜色。

#### `setCallback` ####
设置此模态选择的未来选项卡的回调。

#### `create` ####
最终确定并返回 `ModalChoice` 对象。

## ModalChoice ##

#### `open` ####
打开模态选择屏幕，向玩家提供选项。通常在卡片的 `use()` 方法中使用。

#### `generateTooltips` ####
自动生成模态选项的工具提示。如果您的卡片继承自 `CustomCard`，请在 `getCustomTooltips()` 中使用。

#### `Callback` ####
回调必须实现 `ModalChoice.Callback` 接口。当选择自动选项卡时，将调用其回调，并传递所选卡片的索引。

# 示例模态卡片代码 #

```Java
import basemod.abstracts.CustomCard;
import basemod.helpers.ModalChoice;
import basemod.helpers.ModalChoiceBuilder;
import basemod.helpers.TooltipInfo;
import com.megacrit.cardcrawl.actions.common.MakeTempCardInHandAction;
import com.megacrit.cardcrawl.cards.AbstractCard;
import com.megacrit.cardcrawl.characters.AbstractPlayer;
import com.megacrit.cardcrawl.dungeons.AbstractDungeon;
import com.megacrit.cardcrawl.helpers.CardLibrary;
import com.megacrit.cardcrawl.monsters.AbstractMonster;

import java.util.List;

public class ModalTest extends CustomCard implements ModalChoice.Callback
{
  public static final String ID = "ModalTest";
  public static final String NAME = "模态测试";
  public static final String DESCRIPTION = "选择红色、绿色或无色。 NL 获得一张随机颜色的卡片。";
  private static final int COST = 0;
  private ModalChoice modal;

  public ModalTest()
  {
    super(ID, NAME, null, COST, DESCRIPTION, CardType.SKILL, CardColor.COLORLESS, CardRarity.BASIC, CardTarget.NONE);

    modal = new ModalChoiceBuilder()
            .setCallback(this) // 设置以下所有选项的回调为此
            .setColor(CardColor.RED) // 设置以下所有卡片的颜色为红色
            .addOption("将一张随机红色卡片添加到你的手牌中。", CardTarget.NONE)
            .setColor(CardColor.GREEN) // 设置以下所有卡片的颜色为绿色
            .addOption("将一张随机绿色卡片添加到你的手牌中。", CardTarget.NONE)
            .setColor(CardColor.COLORLESS) // 设置以下所有卡片的颜色为无色
            .addOption("将一张随机无色卡片添加到你的手牌中。", CardTarget.NONE)
            .create();
  }

  // 使用选项卡的标题和描述作为此卡片的工具提示
  @Override
  public List<TooltipInfo> getCustomTooltips()
  {
    return modal.generateTooltips();
  }

  @Override
  public void use(AbstractPlayer p, AbstractMonster m)
  {
    modal.open();
  }

  // 当选择一个选项卡时调用此方法
  @Override
  public void optionSelected(AbstractPlayer p, AbstractMonster m, int i)
  {
    CardColor color;
    switch (i) {
      case 0:
        color = CardColor.RED;
        break;
      case 1:
        color = CardColor.GREEN;
        break;
      case 2:
        color = CardColor.COLORLESS;
        break;
      default:
        return;
    }

    AbstractCard c;
    if (color == CardColor.COLORLESS) {
      c = AbstractDungeon.returnTrulyRandomColorlessCard(AbstractDungeon.cardRandomRng).makeCopy();
    } else {
      c = CardLibrary.getColorSpecificCard(color, AbstractDungeon.cardRandomRng).makeCopy();
    }
    AbstractDungeon.actionManager.addToBottom(new MakeTempCardInHandAction(c, true));
  }

  @Override
  public void upgrade()
  {
    if (!upgraded) {
      upgradeName();
    }
  }

  @Override
  public AbstractCard makeCopy()
  {
    return new ModalTest();
  }
}
```