Welcome to the HamsterEcoHelper wiki!

HamsterEcoHelper is the complete economy management plugin for hamsters.

### Features

- Shopping
  - Global shop
  - Sign shop (buy/sell/slot)
  - Player Auction/Requisition
- Eco Helper
  - System Auction/Requisition
  - Taxes
  - Death Penalty
  - Ads
- System Balance & API

### Get started

##### Understanding System Balance Mechanism

System balance is the wallet of system, it's used to promote server currency circulation and makes server cash management easier.

All fees, including taxes, handling/placement fees, death penalties, system auction income, etc., are added to system balance. Meanwhile, system requisition will deduct the corresponding amount from system balance.

When balance is lower than 0, system auction will be started, and vice versa, when balance is higher than 0, system requisition will be started from time to time.

In this way, cash in server will not disappear but stored in system balance, and then distributed (return) to players.

##### Installation

1. Download [LangUtils](https://github.com/MascusJeoraly/LanguageUtils/releases) and [NyaaCore](https://github.com/NyaaCat/NyaaCore/releases) to your server `plugins` folder.
2. [Optional] Download [NyaaUtils](https://github.com/NyaaCat/NyaaCore/releases/download/v4.1.72-mc1.12/NyaaCore-v4.1.72-mc1.12.jar) to your server `plugins` folder.
3. Download HamsterEcoHelper to your server `plugins` folder.
4. Restart your server, and edit configuration files.
5. Use `/heh force-load` to forcibly load new config when finished editing.