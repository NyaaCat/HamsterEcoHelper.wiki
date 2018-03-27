## Auction

Hold item(s) and type

```
/heh auc [base price] [step price] [reversal price (optional)]
```

to start an auction of this item. Hover mouse to the item name will be able to see item details (tooltip).

Other players can respond to the auction by using:

```
/heh bid [price]
```

or short hand to place minimum bid:

```
/heh bid min
```

## Requisition

When you don't have such item, use

```
/heh req [item] [unit price] [amount]
```

E.g., ask others to purchase 10 stone for $1 each:

```
/heh req stone 1 10
```

When you have such item, hold it in hand and use

```
/heh req hand [unit price] [amount]
```

Other players can sell to this player by holding the items in hand and type 

```
/heh sell [amount]
```

Leave `amount` blank to sell maximum possible amount in hand.