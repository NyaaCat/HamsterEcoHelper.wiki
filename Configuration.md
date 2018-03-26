Please walk through each configuration file in this article before bring this plugin to your production environment.

After the first restart of server, the plugin will generate some configuration files under `plugins/HamsterEcoHelper`.

`config.yml` - The main configuration file.

```
language: en_US # use en_US.yml as message translations. Edit that file if you need customize.
bidTimeoutTicks: 600 # default timeout after each new bid placed.
marketPlaySound: true # play sound when purchase items?
marketBroadcast: true # send broadcast when new item is offered to the global market?
marketBroadcastCooldown: 40 # how many ticks to wait before broadcast another offer on global market, use to prevent spam.
auctionMinimalPlayer: 1 # how many players required to activate auto system auction?
requisitionMinimalPlayer: 1 # how many players required to activate auto system requisition?
requisitionHintInterval: 1200 # ticks between next hint of currently requisitioning.
playerAuctionTimeoutTicks: 200 # ticks timeout for player auction
playerAuctionCooldownTicks: 200 # ticks to wait before one player can start another auction, use to prevent spam & ensure everyone have chance to auction
playerAuctionCommissionFee: 10 # percent tax(handling fee) to collect for each successful auction, based on final deal price.
playerRequisitionTimeoutTicks: 3600 # ticks to wait for player requisition to complete
playerRequisitionCooldownTicks: 600 # ticks to wait before one player can start another requisition
market_tax: 8 # percent tax for global market
market_offer_fee: 39 # fee to collect from seller for each slot of item offered to global market. Use to prevent abuse
market_placement_fee: 9 # fee to collect from seller for each slot of item placed in global market. Use to prevent abuse
marketSlot: # how many slots in global market a player can use. permission node: heh.offer.[group]
  default: 6
  vip: 12
requisitionIntervalTicks: 72000 # ticks to wait before next system requisition. 72000 ticks = 1 hour
requisitionMaxDelayTicks: 36000 # maximum ticks to wait in addition to 'requisitionIntervalTicks', the actual interval of system requisition is random between 1~2 hours.
auctionMaxDelayTicks: 72000  # same as above
auctionIntervalTicks: 72000  # same as above
enable_balance: true # enable system balance to help economy
balance_SaveIntervalTicks: 1200 # ticks to wait before write system balance value to disk
death_penalty: # when player die, collect cash penalty from this player's cash account.
  worlds:  # list of worlds that has penalty enabled
  - world
  - world_nether
  - world_the_end
  penalty:
    min: 100 # minimum value of penalty
    max: 10000 # maximum value of penalty
    percent: 20 # percent of player cash amount to collect, with limits 100~10000
signshop:
  tax: 2 # tax for transaction via sign shop
  sign_limit: # amount of shop signs a player can create. Permission node: heh.signshop_sign_limit.[group]
    default: 8
    vip: 12
  slot_limit: # amount of slots in sign shops a player can use. Permission node: heh.signshop_slot_limit.[group]
    default: 42
    vip: 45
ads:
  interval: 6000 # ticks to wait before broadcast next ads
  count-afk: false # account afk players into display count
  count-self: false # account advertiser into display count
  price: 1 # price for each valid display
  max_display: 400 # maximum allowed display amount for each ads
  min_display: 10 # minimum required display amount for each ads
  color: true # can use color in ads
  formatting: # can use the formatting codes listed here
  - l
  - m
  - n
  - o
  - r
  limit_total: 100 # global ads amount limit
  limit_text: 140 # text length limit for each ads
  limit_group: # how many ads can a player advertise?
    default: 2
    advanced: 3
lotto:
  force_locked: false # lotto (slot machine) signs must use a locked chest using LockettePro
search:
  cooldown_tick: 200 # ticks to wait before executing another search
  lore_additional_tick: 200
  ench_additional_tick: 200
__class__: cat.nyaa.HamsterEcoHelper.Configuration # DO NOT TOUCH THIS
system_balance_log: false
database_version: 1
```