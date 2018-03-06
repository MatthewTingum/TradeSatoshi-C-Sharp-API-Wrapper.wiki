# Entities
```C#
TradeSatoshiAPI.Entities
```

[Balance](#balance)

[CancelOrder](#cancelorder)

[CurrencyList](#currencylist)

[Deposit](#deposit)

[GenerateAddress](#generateaddress)

[MarketHistory](#markethistory)

[MarketSummary](#marketsummary)

[Order](#order)

[OrderBook](#orderbook)

[Buy](#buy)

[Sell](#sell)

[SubmitOrder](#submitorder)

[SubmitWithdraw](#submitwithdraw)

[Transfer](#transfer)

[Withdrawl](#withdrawl)


## Balance

| Property | Type | Description|
|-------------|-------------|-------------|
| Currency | string |  |
| CurrencyLong | string |  |
| Avaliable | double |  |
| Total| double |  |
| HeldForTrades| double |  |
| Unconfirmed| double |  |
| PendingWithdraw| double |  |
| Address| string|  |


## CancelOrder

| Property | Type | Description|
|-------------|-------------|-------------|
| CanceledOrders | long[] | Array of canceled order ID's |


## CurrencyList

| Property | Type | Description|
|-------------|-------------|-------------|
| Currency | string |  |
| CurrencyLong | string |  |
| MinConfirmation | long |  |
| TxFee| double |  |
| Status| string |  |


## Deposit

| Property | Type | Description|
|-------------|-------------|-------------|
| Id| string |  |
| Currency | string |  |
| CurrencyLong | string |  |
| Amount| double |  |
| Status| string |  |
| Txid| string |  |
| Confirmations| long|  |
| Timestamp| DateTimeOffset|  |


## GenerateAddress

| Property | Type | Description|
|-------------|-------------|-------------|
| Currency | string |  |
| Address | string |  |


## MarketHistory

| Property | Type | Description|
|-------------|-------------|-------------|
| Id | long|  |
| TimeStamp| DateTimeOffset|  |
| Quantity| double|  |
| Price| double|  |
| OrderType| string|  |
| Total| double|  |



## MarketSummary

| Property | Type | Description|
|-------------|-------------|-------------|
| Market| string|  |
| High| double|  |
| Low| double|  |
| Volume| double|  |
| BaseVolume| double|  |
| Last| double|  |
| Bid| double|  |
| Ask| double|  |
| OpenBuyOrders| long|  |
| OpenSellOrders| long|  |


## Order

| Property | Type | Description|
|-------------|-------------|-------------|
| Id| string|  |
| Market| string|  |
| Type| string|  |
| Amount| double|  |
| Rate| double|  |
| Remaining| double|  |
| Total| double|  |
| Status| string|  |
| Timestamp| DateTimeOffset|  |
| IsApi| bool|  |


## OrderBook

| Property | Type | Description|
|-------------|-------------|-------------|
| Buy | Buy[] |  |
| Sell | Sell[] |  |


## Buy

| Property | Type | Description|
|-------------|-------------|-------------|
| Quantity | double |  |
| Rate | double |  |


## Sell

| Property | Type | Description|
|-------------|-------------|-------------|
| Quantity | double |  |
| Rate | double |  |


## SubmitOrder

| Property | Type | Description|
|-------------|-------------|-------------|
| OrderId| long|  |
| Filled| long[]| Array of filled order ID's |



## SubmitWithdraw

| Property | Type | Description|
|-------------|-------------|-------------|
| WithdrawalId| long|  |



## Ticker

| Property | Type | Description|
|-------------|-------------|-------------|
| Bid| double|  |
| Ask| double|  |
| Last| double|  |
| Market| string|  |


## Transfer

| Property | Type | Description|
|-------------|-------------|-------------|
| Data| string|  |



## Withdrawl

| Property | Type | Description|
|-------------|-------------|-------------|
| Id| string|  |
| Currency| string|  |
| CurrencyLong| string|  |
| Amount| double|  |
| Fee| double|  |
| Address| string|  |
| Status| string|  |
| Txid| string|  |
| Confirmations| long|  |
| Timestamp| DateTimeOffset|  |
| IsApi| bool|  |