以下是来自[kambrik网站](https://kambrik.ejekta.io/mods/bountiful/)上的内容而非GitHub的wiki上的。

# Bountiful（赏金）

Bountiful is a mod that adds bounty boards and bounties to Minecraft.

赏金模组为游戏添加了让玩家通过劳动来获得奖励的悬赏，目前包含悬赏板和悬赏令两个内容。

You can find it on:

你可以在以下的网站上找到下载：

Forge：[点击前往](https://www.curseforge.com/minecraft/mc-mods/bountiful)

版本：1.19.4、1.16.5、1.16.4、1.15.2、1.14.4、1.12.2

Fabric：[点击前往](https://www.curseforge.com/minecraft/mc-mods/bountiful-fabric)

版本：1.19.4、1.19.3、1.19.2、1.18.1、1.18、1.17

Modrinth：[点击前往](https://modrinth.com/mod/bountiful)

You can also customize the objectives and rewards that Bountiful offers. See the sidebar for version-specific information.

如果你想知道如何自定义悬赏的需求和奖赏，请查看右边的侧边栏。

![image](https://user-images.githubusercontent.com/75552974/231672197-d6b62e1c-4ed8-492a-a3a6-9d9c2d9b9f45.png)


## Bounty Boards（悬赏板）

Bounty Boards are boards where you can pick up and turn in Bounties. They can be found throughout the world (as long as village generation is turned on in the config), or they can be crafted.

悬赏板是领取悬赏和提交悬赏的功能性方块，可以在主世界的各个村庄里找到，但前提是需要在创建新世界时将“生成结构”功能打开，默认情况下也可以通过合成表来获得。

![image](https://user-images.githubusercontent.com/75552974/231656187-2f8a4ea8-9575-4a84-ae35-d2665291193e.png)

Over time, new Bounties will come and go. The Bounties that show up on a given Board are dependent on that Board's [Decrees](https://kambrik.ejekta.io/mods/bountiful/general/decrees), and their rarity depends on the [Reputation](https://kambrik.ejekta.io/mods/bountiful/general/reputation) level of the Board itself.

根据时间的流逝，新的悬赏将会源源不断地生成，但是那些已经存在的悬赏也将会消失，生成的悬赏类型会受到[悬赏令](https://kambrik.ejekta.io/mods/bountiful/general/decrees)影响，而悬赏的稀有等级会受到[声望](https://kambrik.ejekta.io/mods/bountiful/general/reputation)影响。

The objectives and rewards that show up at a Bounty Board are themed based on an item called a [Decree](https://kambrik.ejekta.io/mods/bountiful/general/decrees). Every Board starts with it's own Decree, and up to three Decrees can fit on a Board at once.

悬赏板上的悬赏至少需要存在一种[悬赏令](https://kambrik.ejekta.io/mods/bountiful/general/decrees)，同时每个悬赏板在生成时都会随机生成悬赏令，一个悬赏板上最多只可以存在3种悬赏令，悬赏令可以是同种类型的也可以是不同种类型的。

One thing to note is that everyone 'sees' the same Bounties when viewing the inventory of a Bounty Board. However, players 'see' their own copy of the board's inventory. This means that you can take a Bounty from the Board and it won't disappear from your friend's board. This means that if you see a particularly good bounty, you can tell your friends so that they can pick up their own copy!

注意：所有人都可以查看到悬赏板内的悬赏，并且该悬赏的每位玩家互相独立的，每位玩家都可以领取同一个悬赏，所以当你在游戏内看到了一个不错的悬赏时，可以通知朋友来让他们也来领取该悬赏，因为内容是互相独立的，所以他们看到的都是副本也不需要担心A玩家领取了悬赏后而B玩家无法领取悬赏的情况发生。

## Reputation（声望）

Reputation is a stat attached to all Bounty Boards in Bountiful. As players turn in more bounties to the bounty board, their reputation increases. In turn, higher levels of reputation will increase the frequency of rare items to show up in bounties. For example, starting at reputation level 5, all Uncommon rewards are twice as likely to show up in the Bounty Board!

每个悬赏板都有一个互相独立的声望数据，当玩家在该悬赏板上完成悬赏时将会增加玩家在该悬赏板的声望。声望等级越高那么玩家也可以在该悬赏板上领取更高稀有度的悬赏，同时获得稀有物品的概率也会更高。例如：当玩家在该悬赏板内的声望等级达到5级时，所有稀有物品出现的概率都回比原来多至少200%。

Additionally, players receive a discount at any bounty board where they have accrued some reputation, scaling with the reputation level of the bounty board.

此外，当玩家的声望等级达到一定等级之后，也可以降低该悬赏的每次需求数量，并且声望等级越高那么降低需求的数量也会更多。

![image](https://user-images.githubusercontent.com/75552974/231672087-aaf2320d-8e33-48eb-9adf-b2f74a43dae4.png)

## Decrees（悬赏令）

Decrees are items in Bountiful that determine what bounties show up on a [Bounty Board](https://kambrik.ejekta.io/mods/bountiful/general/bounty-boards). They all adhere to a particular theme - for example, the "Armorer" Decree changes the Board so that all new bounties will have objectives and rewards related to armorsmithing. The "Farming" Decree adds new bounties related to farming. These Decrees can be mix-and-matched at a Board, too! If you put both an Armorsmithing and a Farming Decree on the same Board, you might see Bounties show up that ask you to bring back some wheat in return for iron armor!

悬赏令决定[悬赏板](https://kambrik.ejekta.io/mods/bountiful/general/bounty-boards)在生成悬赏时的类型，决定着从哪个文件里读取数据。例如：盔甲匠（armorer）悬赏会从`armorer.json`文件内读取来自`objectives`和`rewards`下方三个文件中的需求和奖赏文件内容，也可以将悬赏令理解为和原版村民工作方块一样的功能。每个悬赏板都会至少存在一种悬赏令，并且可以人工放置悬赏令，一个悬赏板内最多只能存在三个悬赏令，三种悬赏令可以是同种类型的也可以是混搭的。让你在悬赏板内放置一个盔甲匠的悬赏令和农民的悬赏令时，你将会看到该悬赏会随机读取来着这两个文件中的内容，可能会出现让你去收集一定数量的小麦来换取盔甲！！！

![image](https://user-images.githubusercontent.com/75552974/231673244-a1055bb6-222c-4907-b252-0c4769bab990.png)
![image](https://user-images.githubusercontent.com/75552974/231674411-e58483cc-631b-4ae5-be69-960cf136f89f.png)

# 高级信息

## Bounty Generation（生成悬赏）

Bountiful follows a specific set of rules when determining which objectives and rewards should get used for a given bounty.

当已经确定好了悬赏令的类型之后，悬赏板在生成悬赏时会遵循一套特定的生成规则。

## Pools（需求/奖赏池）

Pools are lists of objectives and rewards that can be chosen from. A good example is `farmer_objs`, which is a pool that contains some of the possible objectives in the Farming [Decree](https://kambrik.ejekta.io/mods/bountiful/general/decrees).

不同类型的池代表着不同的不同的需求目标和奖赏目标，下面就以`farmer_objs`为例子来作为讲解，这是一个[悬赏令](https://kambrik.ejekta.io/mods/bountiful/general/decrees)类型是农民的池。

## Decrees（悬赏令）

Decrees are simply items that determine a set of pools that can be chosen from when generating a new Bounty. For example, the `farmer` decree has these pools:

悬赏令是一个最简单的物品，决定悬赏板在生成悬赏时的选择池子的类型，以下以农民类型的悬赏令为例：

````
Objectives:

farmer_objs
_all_objs
Rewards:

farmer_rews
_all_rews
_gardening_rews
````

If multiple Decrees exist on a bounty board, all of their pools will be combined when determining which objectives and rewards to pick from.

如果一个悬赏板内存在多个不同种类的悬赏令时，悬赏板在生成时会随机选择一个类型的悬赏令之后在该悬赏令的对应文件内随机选择对应的需求和奖赏文件内的内容。

## Matching Objectives & Rewards（选择目标和奖赏）

Generating a new Bounty is fairly straightforward, this is what happens:

生成悬赏的速度很快，所以以下是会发生的情况：

### Reward Picking（选择奖励）

First, several rewards are picked at random. This is usually 1-2, but the upper range can be configured with the config file. I generally recommend keeping it at 2, as 1-2 rewards isn't too overwhelming.

首先会随机选择几个奖赏，该奖赏通常是1-2个，但是可以通过修改配置文件的方式来更改选择上限，作者个人建议将上限设置为2个，因为1-2个的奖励在实际情况上可能并不是那么理想。

For each of these picked rewards, a random amount is also picked, as determined by it's pool's min and max value amounts. For example:

对于每个可能会被选为奖赏的物品来说，会受到生成悬赏时的悬赏价值和物品价值影响，例如：

````
"farmer_rew_apple": {
    "type": "item",
    "content": "minecraft:apple",
    "amount": {
        "min": 1,
        "max": 4
    },
    "unitWorth": 250
},


"farmer_rew_cookie": {
    "type": "item",
    "rarity": "UNCOMMON",
    "content": "minecraft:cookie",
    "amount": {
        "min": 2,
        "max": 32
    },
    "unitWorth": 150
}
````
The Bounty system might pick these two rewards for the Farming decree. It might pick 3 apples and 10 cookies. Apples are worth 250, and cookies are worth 150, so the total "worth" of our Bounty will be `(3*250) + (10*150) = 750 + 1500 = 2250`.

生成悬赏时可能会选取来自农民类型悬赏令中的苹果和曲奇来作为奖赏，下面就以3个苹果和10个曲奇来作为例子来讲解。苹果的价值是250，曲奇的价值是150.那么该悬赏的总价值是：`(3*250) + (10*150) = 750 + 1500 = 2250`。

The odds of a specific reward being picked are dependent on the reward's rarity and the board's reputation. Rewards with higher rarity will be picked less often as rewards.

至于最后会选择什么物品来作为奖励这会受到该物品的稀有度和悬赏板的声望影响，稀有度越高那么被选为物品来作为奖赏的概率会更低。

### Objective Picking（选择需求目标）

Next, we generate some objectives to match the rewards that we've come up with. The total value of our rewards is `2250`, so our objectives should have a total value as close to `2250` as possible. We split the total value into 1-2 groups that sum up to `2250`. For example purposes, lets say that Group A has a value of `400` and Group B has a value of `1850`.

接下来，我们会生成一些需求目标来与该奖赏的价值匹配，假如需求的总价值是`2250`，那么在生成时会选择一个更接近`2250`的这个数值的物品来作为奖赏。目前暂时把总价值分为1-2组，总价值设置为`2250`，那么就会出现下面这种情况，A组的总价值是`400`，B组的总价值是`1850`。

Now, we go through each group and try to find an objective that can total up to each group's value:

现在开始，我们通过每组的目标来寻找价值综合：

* Group A will try to find an objective that sums up to `400` in `farmer_objs`
    * Wheat is worth 50, and the amount can be between 4-24. In this case, 8 wheat is perfect!
    * 8 wheat * 50 each = 400. We did it!

* A组会尝试在`farmer_objs`文件内寻找到总价值为`400`的目标。 
    * 小麦的单个价值是50，数量波动范围是4-24个，在该种情况下，数量选择8个是最完美的！
    * 8个小麦 * 50 = 400，该奖赏与需求的价值匹配，最后成功生成奖赏！

* Group B will try to find an objective that sums up to `1850` in `farmer_objs`
    * Hmmm.... 37 melon slices totals `1850`. But we can't use that, the max amount for melon slices is 32.
    * 8 melons is worth 1750. That's close!
    * 6 mushroom stew is worth 1800. That's also close!
    * Now we pick a random objective that will get us as close to 1850 as possible. In this case it might randomly pick the mushroom stew.
    * 6 mushroom stew * 300 each = 1800. We're 50 off!

* B组会在`farmer_objs`文件内寻找到总价值为`1850`的目标。
    * Hmmm.... 37个西瓜片的总价值是`1850`，但是不能选择该数量的西瓜片来作为奖赏，因为数量波动最大值为32个。
    * 8个西瓜片的总价值是`1750`，这和`1850`的目标十分相近。
    * 6个蘑菇煲的总价值是`1800`，这也和`1850`的目标十分相近。
    * 在这种情况下会随机挑选一个奖赏目标，让该奖赏的总价值尽可能的靠近`1850`的这个总价值，在目前看来，选择6个蘑菇堡的概率会比8个西瓜片的概率更大，因为蘑菇堡的总价值是大于西瓜片的。
    * 6个蘑菇堡 * 300的单个价值 = 1800的总价值，但是还缺少了50价值，缺失部分会被忽略！

Now, we came up with two objectives! We're still 50 worth away from meeting the reward value... But often times, this is considered close enough. Bounty generation is done!

现在，我们距离目标都会始终缺少50价值，但是在很多情况下被忽略的这个50价值都不会再次生成新的物品，因为一般到了这个步骤奖赏都已经生成了所以不会额外再生成物品！

At the end, we now have a Bounty with objectives:

最后，会生成一个带有需求和奖赏的悬赏：

· `8x Wheat`

· `6x Mushroom Stew`

And rewards:

`3x Apples`

`10x Cookies`

需求：8个小麦+6个蘑菇堡，奖赏：3个苹果+10个曲奇

But what if it's not enough?

如果觉得还不够呢？

In extreme cases, where the objective worth is still not close to the reward worth, Bountiful will aggressively continue to add objectives until it meets at least half of the reward worth. Generally, the only reason this would happen is if you have a couple of really big rewards and do not have objectives that are worth enough to satisfy these rewards - if you ever see more than three objectives on a bounty, you probably need some more high value objectives.

在某些极端情况下，如果需求的价值仍然没有与奖赏价值一致，那么悬赏会再次增加需求的数量，直到满足奖赏一半的价值。一般会出现这种情况的原因是：你设置了一个物品奖赏的价值与需求的奖赏差距过大的情况，例如：1个铁锭的价值是1万，而需求的价值是200。如果你在游戏中看到了超过3个类型的需求目标时，说明你可能需要设置一些更高价值的需求。

# 1.19.4或更高版本

## 数据文件结构

Customizing bounty objectives in Bountiful can be done in two different ways:

目前可通过两种方法来自定义悬赏目标和奖赏。

· 制作数据包

· 修改配置文件

It is recommended that you read up on both methods, because knowing how one system works will aid you with the other.

建议先阅读这两种方法，因为了解了如何制作之后会有助于了解如何根据另外一个来自定义悬赏。

### Data Packs（数据包）

You can create your own data pack using instructions from the [Minecraft wiki](https://minecraft.fandom.com/wiki/Data_pack). You should come to an understanding that data packs override data from the vanilla game, and from other mods. In this case, you want to create a data pack that overrides Bountiful's data files, which can be found [right here](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful).

你可以根据来自[我的世界wiki](https://minecraft.fandom.com/zh/wiki/%E6%95%B0%E6%8D%AE%E5%8C%85)中的数据包说明来制作你自己的数据包。如果你了解的话你应该可以明白这是通过覆盖原有文件的方式来制作某些酷似模组的内容，目前是需要覆盖赏金模组的数据文件，可以在[此处](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful)找到。

To aid in the creation of Data Packs, you may want to use a mod such as [Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader) that allows global data pack loading across all worlds.

为了让数据包制作时更加简单，建议安装[开放式加载](https://www.mcmod.cn/class/3002.html)，当安装了该模组之后只需要设置一次就可以始终让数据包在其他地图中生效。

### Config Pack（配置包）

A "config pack", as I call it, is nearly identical to a data pack, except the folder structure exists inside of the config folder. In the config folder, you will find two subfolders:

之所以叫配置包，是因为使用方法与数据包几乎一样，只是这个data文件是在模组的jar文件中的，在游戏根目录的config文件中会发现下面两个子文件夹：

· `bounty_decrees`

· `bounty_pools`

Just like with data packs, you can create Pools and Decrees, and add them here. However, unlike data packs, you do not need to create a subfolder for each mod you are adding compatibility for, since we are modifying the pool and decree data after it has already been loaded.

使用方法与数据包几乎一样，你可以自定义需求目标和奖赏物品，并且可以新增新的需求目标和奖赏物品。然而与数据包不同的是，通过修改配置文件的方式来自定义悬赏是不需要新建新的命名空间，因为在模组jar文件里的数据默认在启动游戏时都是已加载的。

E.g.:

例如：

````
config
    bountiful
        bounty_pools
            - new_pool.json
            - toolsmith.json
````
By default, adding a new file will add all of the file's elements into the game data. If you instead wish to replace the datapack/game data with your config data, you can add `"replace": true` to the top of your file's json object.

默认情况下只需要将新的文件添加到这两个文件夹内即可生效，但是如果你想让配置数据去替换数据包或者游戏数据的话，请在悬赏文件的顶部添加`"replace": true`。

### Changing Content（更改的内容）

Bountiful tries to balance itself against the vanilla game, but inevitably it's understandable that you've got some mods. Perhaps you want to make some things more expensive, or replace emeralds with a different type of currency. In that case, we can do what we call a "patch".

悬赏试图平衡与原版的关系，但有一些无法避免的问题，假如你是一名模组作者也许可以很好理解。也许你想让一些物品变得更珍贵或者想让不同的货币去替代绿宝石，在这种情况下也许我们可以去制作一种成为“补丁”的文件。

### Entry Patching（补丁条目）

Lets say we want to take the farmer objective that asks the player to bring back some saplings, and make the saplings worth more. Maybe 50 is too low, and we want to increase it to 100. To do that, we would create a new file at `config/bountiful/bounty_pools/farmer_objs.json` and put this in it:

假如我们想让玩家去带一些树苗给农民，但价值设置为50貌似有点太低但是我们想让它提高到100，因此我们需要在`config/bountiful/bounty_pools/farmer_objs.json`文件中新建一个文件并且输入以下内容：

````
{
	"content": {
        "farmer_obj_oak_sapling": {
            "unitWorth": 100
        }
    }
}
````
When Bounty data loads, Bountiful will look for the ID `farmer_obj_oak_sapling` in the `farmer_objs` pool, and overwrite the old `unitWorth` with the new one. Any JSON key can be patch-overwritten for any pool entry.

当赏金的数据加载时，会在`farmer_obj_oak_sapling`的池中选择ID为`farmer_objs`的文件并且使用新的`unitWorth`覆盖掉旧版的`unitWorth`数据，任何JSON文件都可以以补丁的形式将任何池子条目进行覆盖。

We could use this method to do any sort of updates we want, such as:

我们可以根据此方法来制作我们想要的任何更新，例如：

· Increase the worth of a reward or objective

· 提高需求或者奖赏的价值

· Make a reward more or less rare

· 让奖赏的数量获得更多或者降低

· Change how many of the objective/reward can be asked for / given

· 修改需求或者奖赏的目标，或者通过/give给予等

## Removing Content（删除内容）

### Removing a Single Entry（删除一个条目）

If we wanted to take the earlier example, and instead completely remove the oak sapling from the farmer objective pool, we just need to do this refer to it by its ID and set it to null in `config/bountiful/bounty_pools/farmer_objs.json`:

我们以前面的例子来举例，假如我们需要将树苗从农民的需求池中完全删除，我们只需要在`config/bountiful/bounty_pools/farmer_objs.json`文件中引用树苗的ID并且将其设置为null，如下：

````
{
	"content": {
        "farmer_obj_oak_sapling": null
    }
}
````
### Entire Pool Wipes（修改整个池的内容）

Removing all entries from a pool is simple. If you want to completely remove all entries from farmer_objs.json, write this text a new file at `config/bountiful/bounty_pools/farmer_objs.json`:

从一个池中删除所有条目都很简单，假如想要删除`farmer_objs.json`文件中的所有条目，只需要在`config/bountiful/bounty_pools/farmer_objs.json`文件中新增以下文本：

````
{
    "replace" true,
	"content": {}
}
````
This uses the `replace` key we mentioned earlier and replaces the entire contents of the `farmer_objs` pool with an empty list.

本次使用了之前提到过的`replace`键，使用了一个空列表替换了`farmer_objs`池中的所有内容。

### Bulk Removals（批量删除）

If you want to remove certain decrees and pools from the game, Bountiful's config allows you to specify certain datapack/game data files which you would like to exclude from loading. For example:

如果想从游戏中删除某些悬赏令或者池，可通过修改赏金的配置来让指定数据包或者数据文件加载或者删除，例如：

· `bounty_pools/bountiful/*` will exclude all Bountiful pools from loading

· `bounty_pools/bountiful/*` 删除所有悬赏池的加载

· `bounty_pools/*` will exclude all pools from loading

· `bounty_pools/*` 删除所有池的加载

· `bounty_*` or just `*` would exclude all pools and decrees from loading

· `bounty_*` 或者 `*` 删除所有池和悬赏令的加载

#### Localizing Content（本地化内容）

Some content (namely, decrees or objectives/rewards with custom translation keys) may require you to contribute a localization to the game. This can be done via a resource pack. If you'd like a more simple approach, then something such as Open Loader (mentioned above) will also work wonderfully.

有的内容允许使用自带的翻译键文件来将游戏制作成你所了解的本地化语言，也可以通过制作资源包的形式完成，如果你想使用一个更简单的方法来完成，也可以安装像上面提到的[开放式加载](https://www.mcmod.cn/class/3002.html)这种模组来让工作变得更简单。

## 自定义赏金

Customizing bounty objectives & rewards is quite easy. All you need to do is create a new file that matches the name of the pool/decree you are trying to override, and add your JSON entries there.

自定义本模组悬赏的需求和奖赏很容易，只需要新建一个后缀为`.json`的文件然后通过数据包或者修改模组数据文件的方式来覆盖原有的池/悬赏令文件即可。

You can view the existing file structure [here](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful).

也可以在[此处](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful)找到数据包的文件结构。

For example, if we want to add a new objective to all pools:

例如：我们想在需求池里添加一个新的悬赏目标：

1、Create a new file at `config/bountiful/bounty_pools/_all_objs.json`

2、Add this to the file:

1、在`config/bountiful/bounty_pools/_all_objs.json`文件内新建一个后缀为`.json`的文件。

2、在文件内输入以下内容：

````
{
    "content": {
        "a_new_torch_obj": {
            "type": "ITEM",
            "content": "minecraft:torch",
            "amount": {
                "min": 1,
                "max": 8
            },
            "unitWorth": 100
        }
    }
}
````
3、Save it!

4、If you are in the game, type `/reload`.

3、保存！

4、如果已经打开了游戏，输入`/reload`指令重载数据包。

## A Typical Entry（基础例子）

Lets break down what a typical entry is made of:

首先需要了解基础例子是由哪些内容组成的：

* type - the type of bounty we are making. Valid are: `ITEM`, `ITEM_TAG`, `ENTITY`, `COMMAND`.
* content - a textual representation of the content.
* amount - the minimum and maximum amount of this content that can be picked.
* unitWorth - how much a single amount of this objective is worth

* type - 设置悬赏的类型，有效类型总共有以下四种：`ITEM`、`ITEM_TAG`、`ENTITY`、`COMMAND`。
* content - 设置内容描述的字符串。
* amount - 设置该悬赏的最大数量和最小数量的波动范围。
* unitWorth - 设置该悬赏的价值。

Each entry also has an ID. In the above example, the entry's ID is `a_new_torch_obj`. The ID is used so that modpack makers can change or remove specific entries as they see fit.

如果你仔细发现的话你可以看到在上面的例子中的最前面是有一个ID的，在上述例子的ID是`a_new_torch_obj`，该ID是该悬赏的名称，设置ID的原因是让整合包作者更容易进行修改，包括但不限于通过该ID来删除悬赏或者根据该ID来制作本地化语言。

## Lesser Used Keys（不常用的键）

Here are some other keys that are used somewhat more infrequently:

下述的几个键是在日常使用时并不是那么常用的：

* `rarity` - how rare this entry is. more rare entries show up less often (but become more common at higher reputations). Valid values are `COMMON`, `UNCOMMON`, `RARE`, `EPIC` and `LEGENDARY`
* `weightMult` - in case you'd like to further tweak the weight a bit, for some reason
    * Use sparingly, and try stick with changing `rarity` if you can.
* timeMult - in case you want to give the user more time to complete this bounty
* name - literal text, in case you want an unlocalized name for this entry
    * If no name is supplied, some bounty types (e.g. `item_tag` and `criteria` will instead default to a localization key)
* icon - A reference to an item that you'd like to use in place of the default icon for this bounty.
* repRequired - sets a hard requirement on the board reputation needed to be given this entry.
    * Can be useful, but is almost never used in the default bounty data. Only works for rewards.
* `conditions` - Used only for `criteria` type bounties. See the Criteria entry type below.
* `forbids` - a list of other entries that you never want to see opposed to this one. E.g. if you never want an iron ingot to be an objective where iron blocks are a reward, you can do this:

* `rarity` - 设置该悬赏/物品的稀有度，越稀有的悬赏/物品的出现概率越低，但是玩家可以通过提高在悬赏板的声望来增加出现概率，有效的值是：`COMMON`、`UNCOMMON`、`RARE`、`EPIC`、`LEGENDARY`。
* `weightMult` - 如果因为某些原因想进一步修改权重占比，可使用该键。
    * 但是尽量少用，可能会出现问题，所以最好使用`rarity`来修改悬赏/物品的出现频率。
* timeMult - 当抽到该悬赏时可以使用该键来延长该悬赏的时间。
* name - 字面意思，使用该键可以直接命名悬赏的名称，而非本地化语言，使用了该键的悬赏无法通过在模组的语言文件内内置悬赏ID的方式进行修改。
    * 当然该键并非强制的，如果没有设置该键，那么可以在模组的语言文件内内置一个包含ID的语言，例如：`item_tag`和`criteria`。
* icon - 如果希望使用其他物品的图标来覆盖掉默认的图标可以使用该键。
* repRequired - 设置该悬赏在悬赏板内出现的声望等级。
    * 默认是生效的，但是在赏金的默认数据中从未使用过该键，所以仅适用于奖赏。
* `conditions` - 仅适用于类型为`criteria`的悬赏，详细内容参考下述的`标准条目`。
* `forbids` - 当你不希望出现需求需要成品而奖赏是给予成品合成前的物品这种情况的发生，想设置一个物品是某个悬赏的黑名单，例如：假如你需要让悬赏的需求是1个铁块，而奖赏的物品是1个苹果，但是你不想让铁锭成为该悬赏的奖赏物品，可以使用该键并根据以下格式来设置：
````
{
    "type": "ITEM",
    "content": "minecraft:iron_block",
    "amount": {
        "min": 1,
        "max": 1
    },
    "unitWorth": 9000,
    "forbids": [
        {
            "type": "ITEM",
            "content": "minecraft:iron_ingot"
        }
    ]
}
````
Note that `forbids` key accepts only an array of object with the keys `type` and `content`. No other keys are allows for the forbids list entries

注意：一个悬赏只能设置一个`forbids`，请不要设置多个`type`和`content`，并且在`forbids`列表中不允许添加其他的键。

## Entry Types（条目类型）

### Item Entries (`ITEM`) 物品条目 (`ITEM`)

Item entries can be objectives or rewards. Their content is defined by an itemstack. For example: `minecraft:torch` or `minecraft:diamond`.

物品条目是用于设置需求目标或者奖赏的内容，内容由`modid:itemid`（模组ID:物品ID）组成，例如：`minecraft:torch`（火把）、`minecraft:diamond`（钻石）

Item entries can also be [item tags](https://minecraft.fandom.com/wiki/Tag), prefixed with a hashtag. For example, you could make an item entry `#minecraft:beds`, and when the objective/reward is generated, it will substitute this with a random bed from the bed tag.

物品也可以包括[物品标签](https://minecraft.fandom.com/zh/wiki/%E6%A0%87%E7%AD%BE)，只需要添加上前缀标签即可。例如：添加一个`#minecraft:beds`标签可以让需求/奖赏在生成床时时会随机选择床的颜色。

Item entries also have an extra key: `nbt`. This contains a string representation of the NBT of the item asked for / given. Note: quotation marks must be backslash escaped. It may be easier to hold an item in your hand and type `/bo hand` to have the correct entry with the correct NBT copied to your clipboard.

物品也拥有一个额外的键：`nbt`，该键可以允许物品在需求/奖赏时自带NBT数据，例如：想让石剑在获得奖赏时自带附魔，就可以使用该键来设置。注意：当键内出现多个引号`"`时，请在多余的引号前面添加转义符号`/`，否则会报错。如果你想偷懒，也可以在手持物品时输入`/bo hand`指令来自动生成JSON文件格式的数据，该数据会自动复制到剪切板上。在使用时请务必仔细检查`NBT`数据，因为在生成数据时有的时候在将NBT数据转为JSON文件时会出现错误，例如：将长数字的`5`错误的转为`5L`，将短数字`5s`错误的转为`5b`，所以也请在使用时多留一个心眼避免出错。

### Entity Entries (`ENTITY`) 实体条目 (`ENTITY`)

Entity entries ask you to go out and kill a certain number of mobs. As such, they can only be rewards. Entity entries are defined by their entity type. E.g. `minecraft:husk` or `minecraft:cave_spider`.

实体需求是要求玩家去击杀指定实体，所以`ENTITY`仅适用于需求而不能用于奖赏，实体的格式是：`modid:entityid`（模组ID：实体ID），例如：`minecraft:husk`（尸壳）或`minecraft:cave_spider`（洞穴蜘蛛）

### Item Tag Entries (`ITEM_TAG`) 物品标签条目 (`ITEM_TAG`)

Item tag entries act like a wildcard objective entry for items. When given a valid tag (no hashtag, unlike ITEM), for example `minecraft:candles` or `minecraft:doors`, it will accept any combination of any valid items that the tag represents.

物品标签是是根据物品的通用标签来给需求/奖赏进行设置的，也可以理解为是有的物品属于同一种类型但是不同材质，例如：原版的蜡烛的通用标签是`minecraft:candles`、原版的门通用标签是`minecraft:doors`。当成功为需求/奖赏设置了物品标签后，玩家可以提交同种类型的不同材质的物品来完成悬赏，也可以随机获得同种类型但不同材质的物品。

### Command Entries (`COMMAND`) 指令条目 (`COMMAND`)

Command entries are rewards that allow you to specify a command that is run when you turn in the reward. Specifically, it is run as the server. Several strings will be auto-replaced in the final command, as follows:

指令条目仅能用于作为奖赏，当玩家提交悬赏后可以在游戏内执行一条指令并且指令允许自定义，一般来说指令都是基于服务器的，在指令中会有一些字符串可以被替换，如下：

· %PLAYER_NAME% -> the name of the player that submitted the bounty

· %PLAYER_NAME% -> 执行目标：提交悬赏的玩家。

· %PLAYER_NAME_RANDOM% -> the name of a random player on the server

· %PLAYER_NAME_RANDOM% -> 执行目标：服务器上的随机一名玩家

· %PLAYER_POSITION% -> gets replaced with the x y z coordinates of the submitting player

· %PLAYER_POSITION% -> 执行目标：提交悬赏玩家的附近x y z坐标

· %BOUNTY_AMOUNT% -> the amount that was assigned to this entry

· %BOUNTY_AMOUNT% -> 随机给予一定的本条目金额。

### Criteria Entries (`CRITERIA`) 标准条目 (`CRITERIA`)

Criteria objectives are special objectives that allow you to hook into the game's Criteria system. Minecraft emits trigger events when certain things occur in game - and we can hook check for these triggers in our bounties! For example:

标准条目属于特殊条目，允许将悬赏连接进游戏内的事件。当游戏触发了某些事之后悬赏可以在悬赏内添加上该时间，然后当游戏触发了该事件之后，那么该悬赏就会自动完成，例如：

````
"new_criteria_test": {
    "type": "criteria",
    "content": "minecraft:item_used_on_block",
    "conditions": {
        "location": {
            "block": {
                "tag": "minecraft:campfires"
            }
        },
        "item": {
            "items": [
                "minecraft:porkchop"
            ]
        }
    },
    "amount": {
        "min": 1,
        "max": 4
    },
    "unitWorth": 150,
}
````
This Criteria objective allows us to create an objective that asks players to use a Porkchop on a Campfire up to four times depending on the bounty. Each time a criteria trigger is activated, this objective increases by 1.

上述需求的目标是让玩家在篝火上烧制一个生猪排，最多烧制4次，每烧制一次都能激活触发器一次，每激活一次悬赏都可以完成并且需求目标会增加1点。

**提示**

Note: If we were to add this objective to the game, we would also want to add an `icon` and a `name` key. Otherwise, Bountiful doesn't know what to call your new Criteria objective or what icon to use for it!

注：如果要将目标添加到游戏中，也需要将`icon`和`name`这两个键也一起添加到游戏中，否则赏金模组将无法识别标准目标，也无法生成图标！！！

A list of triggers that can be used can be found [on the Minecraft wiki](https://minecraft.fandom.com/wiki/Advancement/JSON_format#List_of_triggers).

所有可添加的触发器都可以在[我的世界wiki](https://minecraft.fandom.com/zh/wiki/%E8%BF%9B%E5%BA%A6/JSON%E6%A0%BC%E5%BC%8F)中找到。

The trigger name will become the `content` key and the `conditions` are stored in the conditions key.

触发器的名称称为`content`键，`conditions`会存储到`content`键中。

**提示**

There are two triggers that cannot be used as Criteria objectives:

目前有两个触发器暂时无法添加到标准目标中，如下：

· `minecraft:enter_block`

· `minecraft:tick`

This is to prevent Bountiful from performing too many Criterion checks.

为了防止本模组执行太多标准检查，所以才未添加这两个触发器到游戏中。

It is also worth noting that unlike the Advancement system, these Criteria have no "memory". As such, certain conditions such as the `unique_entity_types` condition from the `minecraft:killed_by_crossbow` criteria trigger may may not function correctly, because they can not "remember" how many unique entity types have been killed.

与进度不一样的是，这些标准没有记忆功能，无法保存数据。假如某些触发器，如：`minecraft:killed_by_crossbow`标准触发器中的`unique_entity_types`条件可能无法正常运行，因为它们无法保存击杀了多少生物。

# 1.19.3或更低版本

## File Structure（文件结构）

Customizing bounty objectives in Bountiful can be done in two different ways:

目前可通过两种方法来自定义悬赏目标和奖赏：

· 制作数据包

· 修改配置文件

It is recommended that you read up on both methods, because knowing how one system works will aid you with the other.

建议先阅读这两种方法，因为了解了如何制作之后会有助于了解如何根据另外一个来自定义悬赏。

### Data Packs（数据包）

You can create your own data pack using instructions from the [Minecraft wiki](https://minecraft.fandom.com/wiki/Data_pack). You should come to an understanding that data packs override data from the vanilla game, and from other mods. In this case, you want to create a data pack that overrides Bountiful's data files, which can be found [right here](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful).

你可以根据来自[我的世界wiki](https://minecraft.fandom.com/zh/wiki/%E6%95%B0%E6%8D%AE%E5%8C%85)中的数据包说明来制作你自己的数据包。如果你了解的话你应该可以明白这是通过覆盖原有文件的方式来制作某些酷似模组的内容，目前是需要覆盖赏金模组的数据文件，可以在[此处](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful)找到。

To aid in the creation of Data Packs, you may want to use a mod such as [Open Loader](https://www.curseforge.com/minecraft/mc-mods/open-loader) that allows global data pack loading across all worlds.

为了让数据包制作时更加简单，建议安装[开放式加载](https://www.mcmod.cn/class/3002.html)，当安装了该模组之后只需要设置一次就可以始终让数据包在其他地图中生效。

### Config Pack（配置包）

A "config pack", as I call it, is nearly identical to a data pack, except the folder structure exists inside of the config folder. In the config folder, you will find two subfolders:

之所以叫配置包，是因为使用方法与数据包几乎一样，只是这个data文件是在模组的jar文件中的，在游戏根目录的config文件中会发现下面两个子文件夹：

· `bounty_decrees`

· `bounty_pools`

Just like with data packs, you can create Pools and Decrees, and add them here. However, unlike data packs, you do not need to create a subfolder for each mod you are adding compatibility for, since we are modifying the pool and decree data after it has already been loaded.

使用方法与数据包几乎一样，你可以自定义需求目标和奖赏物品，并且可以新增新的需求目标和奖赏物品。然而与数据包不同的是，通过修改配置文件的方式来自定义悬赏是不需要新建新的命名空间，因为在模组jar文件里的数据默认在启动游戏时都是已加载的。

E.g.:

例如：
````
config
    bountiful
        bounty_pools
            - farmer_objs.json
            - new_pool.json
````
By default, adding a new file will add all of the file's elements into the game data. If you instead wish to replace the datapack/game data with your config data, you can add `"replace": true` to the top of your file's json object.

默认情况下只需要将新的文件添加到这两个文件夹内即可生效，但是如果你想让配置数据去替换数据包或者游戏数据的话，请在悬赏文件的顶部添加`"replace": true`。

### Removing Content（删除内容）

If you want to remove certain decrees and pools from the game, Bountiful's config allows you to specify certain datapack/game data files which you would like to exclude from loading. For example:

如果想从游戏中删除某些悬赏令或者池，可通过修改赏金的配置来让指定数据包或者数据文件加载或者删除，例如：

* bounty_pools/bountiful/* will exclude all Bountiful pools from loading

· bounty_pools/bountiful/* 删除所有悬赏池的加载

* bounty_pools/* will exclude all pools from loading

· bounty_pools/* 删除所有池的加载

* bounty_* or just * would exclude all pools and decrees from loading

· bounty_* 或者 * 删除所有池和悬赏令的加载

There is currently no way of removing specific entries from a given pool.

目前暂时没有任何办法可以从池中删除指定内容。

### Localizing Content（本地化内容）

Some content (namely, decrees or objectives/rewards with custom translation keys) may require you to contribute a localization to the game. This can be done via a resource pack. If you'd like a more simple approach, then something such as Open Loader (mentioned above) will also work wonderfully.

有的内容允许使用自带的翻译键文件来将游戏制作成你所了解的本地化语言，也可以通过制作资源包的形式完成，如果你想使用一个更简单的方法来完成，也可以安装像上面提到的[开放式加载](https://www.mcmod.cn/class/3002.html)这种模组来让工作变得更简单。

## 自定义赏金

Customizing bounty objectives & rewards is quite easy. All you need to do is create a new file that matches the name of the pool/decree you are trying to override, and add your JSON entries there.

自定义本模组悬赏的需求和奖赏很容易，只需要新建一个后缀为`.json`的文件然后通过数据包或者修改模组数据文件的方式来覆盖原有的池/悬赏令文件即可。

You can view the existing file structure here.

也可以在[此处](https://github.com/ejektaflex/Bountiful-Fabric/tree/master/src/main/resources/data/bountiful)找到数据包的文件结构。

For example, if we want to add a new objective to all pools:

例如：我们想在需求池里添加一个新的悬赏目标：

1、Create a new file at `config/bountiful/bounty_pools/_all_objs.json`

2、Add this to the file:

1、在`config/bountiful/bounty_pools/_all_objs.json`文件内新建一个后缀为.json的文件。

2、在文件内输入以下内容：

````
{
    "content": [
        {
            "type": "ITEM",
            "content": "minecraft:torch",
            "amount": {
                "min": 1,
                "max": 8
            },
            "unitWorth": 100
        }
    ]
}
````
3、Save it!

4、If you are in the game, type `/reload`.

3、保存！

4、如果已经打开了游戏，输入/reload指令重载数据包。

### A Typical Entry（基础例子）

Lets break down what a typical entry is made of:

首先需要了解基础例子是由哪些内容组成的：

* `type` - the type of bounty we are making. Valid are: `ITEM`, `ITEM_TAG`, `ENTITY`, `COMMAND`.
* `content - a textual representation of the content.
* `amount` - the minimum and maximum amount of this content that can be picked.
* `unitWorth` - how much a single amount of this objective is worth

* `type` - 设置悬赏的类型，有效类型总共有以下四种：`ITEM`、`ITEM_TAG`、`ENTITY`、`COMMAND`。

* `content` - 设置内容描述的字符串。

* `amount` - 设置该悬赏的最大数量和最小数量的波动范围。

* `unitWorth` - 设置该悬赏的价值。

### Lesser Used Keys（不常用的键）

Here are some other keys that are used somewhat more infrequently:

下述的几个键是在日常使用时并不是那么常用的：

* rarity - how rare this entry is. more rare entries show up less often (but become more common at higher reputations). Valid values are `COMMON`, `UNCOMMON`, `RARE`, `EPIC` and `LEGENDARY`
* weightMult - in case you'd like to further tweak the weight a bit, for some reason
    * Use sparingly, and try stick with changing `rarity` if you can
* timeMult - in case you want to give the user more time to complete this bounty
* translation - a translation key, for if you want to give this entry a custom name. This takes precedence over the `name` key.
* name - literal text, in case you want an unlocalized name for this entry
    * Please stick with translation keys when you can so that your modpack can be localized. The name feature is intended for users who do not plan to release their configs as part of a public modpack.
* repRequired - sets a hard requirement on the board reputation needed to be given this entry. Can be useful, but is never used in the default bounty data. Only works for rewards.
* forbids - a list of other entries that you never want to see opposed to this one. E.g. if you never want an iron ingot to be an objective where iron blocks are a reward, you can do this:

* rarity -  设置该悬赏/物品的稀有度，越稀有的悬赏/物品的出现概率越低，但是玩家可以通过提高在悬赏板的声望来增加出现概率，有效的值是：`COMMON`、`UNCOMMON`、`RARE`、`EPIC`、`LEGENDARY`。
* weightMult - 如果因为某些原因想进一步修改权重占比，可使用该键。
    * 但是尽量少用，可能会出现问题，所以最好使用`rarity`来修改悬赏/物品的出现频率。
* timeMult - 当抽到该悬赏时可以使用该键来延长该悬赏的时间。
* translation - 该键是用于本地化语言的，如果有本地化语言的需求就可以使用该键，同时该键的优先级比`name`更高。
* name - 顾名思义，这是一个为悬赏设定名称的键。
    * 非必要请不要使用本该键，因为该键的命名不支持本地化，不管使用者使用的是何种语言都也只会显示`name`设置的名称，如果你是一名整合包作者并且打算将整合包分享到国际上，建议使用`translation`来设置一个本地化语言的键而非使用`name`。
* repRequired - 设置悬赏出现在悬赏板内的声望级别，由于本模组的数据默认并没有使用过该键，所以该键也仅适用于奖赏而无法在需求里生效。
* forbids - 当你不希望出现需求需要成品而奖赏是给予成品合成前的物品这种情况的发生，想设置一个物品是某个悬赏的黑名单，例如：假如你需要让悬赏的需求是1个铁块，而奖赏的物品是1个苹果，但是你不想让铁锭成为该悬赏的奖赏物品，可以使用该键并根据以下格式来设置：

````
{
    "type": "ITEM",
    "content": "minecraft:iron_block",
    "amount": {
        "min": 1,
        "max": 1
    },
    "unitWorth": 9000,
    "forbids": [
        {
            "type": "ITEM",
            "content": "minecraft:iron_ingot"
        }
    ]
}
````
Note that `forbids` key accepts only an array of object with the keys `type` and `content`. No other keys are allows for the forbids list entries

注意：一个悬赏只能设置一个`forbids`，请不要设置多个`type`和`content`，并且在`forbids`列表中不允许添加其他的键。

## Entry Types（条目类型）

### Item Entries (`ITEM`) 物品条目（`ITEM`）

Item entries can be objectives or rewards. Their content is defined by an itemstack. For `example: minecraft:torch` or `minecraft:diamond`.

物品条目是用于设置需求目标或者奖赏的内容，内容由`modid:itemid`（模组ID:物品ID）组成，例如：`minecraft:torch`（火把）、`minecraft:diamond`（钻石）

Item entries can also be item tags, prefixed with a hashtag. For example, you could make an item entry [#](https://kambrik.ejekta.io/mods/bountiful/1-19-3/CustomizingBounties#bounty-customization)`minecraft:beds`, and when the objective/reward is generated, it will substitute this with a random bed from the bed tag.

物品也可以包括[物品标签](https://minecraft.fandom.com/zh/wiki/%E6%A0%87%E7%AD%BE)，只需要添加上前缀标签即可。例如：添加一个`#minecraft:beds`标签可以让需求/奖赏在生成床时时会随机选择床的颜色。

Item entries also have an extra key: `nbt`. This contains a string representation of the NBT of the item asked for / given. Note: quotation marks must be backslash escaped. It may be easier to hold an item in your hand and type `/bo hand` to have the correct entry with the correct NBT copied to your clipboard.

物品也拥有一个额外的键：`nbt`，该键可以允许物品在需求/奖赏时自带NBT数据，例如：想让石剑在获得奖赏时自带附魔，就可以使用该键来设置。注意：当键内出现多个引号`"`时，请在多余的引号前面添加转义符号`/`，否则会报错。如果你想偷懒，也可以在手持物品时输入`/bo hand`指令来自动生成JSON文件格式的数据，该数据会自动复制到剪切板上。在使用时请务必仔细检查NBT数据，因为在生成数据时有的时候在将NBT数据转为JSON文件时会出现错误，例如：将长数字的`5`错误的转为`5L`，将短数字`5s`错误的转为`5b`，所以也请在使用时多留一个心眼避免出错。

### Entity Entries (`ENTITY`) 实体条目（ENTITY）

Entity entries ask you to go out and kill a certain number of mobs. As such, they can only be rewards. Entity entries are defined by their entity type. E.g. `minecraft:husk` or `minecraft:cave_spider`.

实体需求是要求玩家去击杀指定实体，所以ENTITY仅适用于需求而不能用于奖赏，实体的格式是：`modid:entityid`（模组ID：实体ID），例如：`minecraft:husk`（尸壳）或`minecraft:cave_spider`（洞穴蜘蛛）

### Item Tag Entries (`ITEM_TAG`) 物品标签条目（ITEM_TAG）

Item tag entries act like a wildcard objective entry for items. When given a valid tag (no hashtag, unlike ITEM), for example minecraft:candles or minecraft:doors, it will accept any combination of any valid items that the tag represents.

物品标签是是根据物品的通用标签来给需求/奖赏进行设置的，也可以理解为是有的物品属于同一种类型但是不同材质，例如：原版的蜡烛的通用标签是`minecraft:candles`、原版的门通用标签是`minecraft:doors`。当成功为需求/奖赏设置了物品标签后，玩家可以提交同种类型的不同材质的物品来完成悬赏，也可以随机获得同种类型但不同材质的物品。

### Command Entries (`COMMAND`) 指令条目（COMMAND）

Command entries are rewards that allow you to specify a command that is run when you turn in the reward. Specifically, it is run as the server. Several strings will be auto-replaced in the final command, as follows:

指令条目仅能用于作为奖赏，当玩家提交悬赏后可以在游戏内执行一条指令并且指令允许自定义，一般来说指令都是基于服务器的，在指令中会有一些字符串可以被替换，如下：

* `%PLAYER_NAME%` -> the name of the player that submitted the bounty

* `%PLAYER_NAME%` -> 执行目标：提交悬赏的玩家。

* `%PLAYER_NAME_RANDOM%` -> the name of a random player on the server

* `%PLAYER_NAME_RANDOM%` -> 执行目标：服务器上的随机一名玩家

* `%PLAYER_POSITION%` -> gets replaced with the `x y z` coordinates of the submitting player

* `%PLAYER_POSITION%` -> 执行目标：提交悬赏玩家的附近`x y z`坐标

* `%BOUNTY_AMOUNT%` -> the amount that was assigned to this entry

* `%BOUNTY_AMOUNT%` ->  随机给予一定的本条目金额
