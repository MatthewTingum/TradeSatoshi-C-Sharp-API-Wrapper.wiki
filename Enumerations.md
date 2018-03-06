# Enumerations
```C#
TradeSatoshiAPI.Enum
```

[CancelType](#canceltype)

[OrderType](#ordertype)

[TradingPair](#tradingpair)



## CancelType

| Name| Description|
| ------------- |-------------|
| Single      | An individual order |
| Market      | All orders for a currency-trading pair market|
| MarketBuys| All buy orders for a currency-trading pair market|
| MarketSells| All sell orders for a currency-trading pair market|
| *AllBuys| All buy orders for a currency in all trading pair markets|
| *AllSells| All sell orders for a currency in all trading pair markets|
| *All| All orders for a currency in all trading pair markets|
<p>* Need Clarification</p>

## OrderType

| Name| Description|
| ------------- |-------------|
| Buy| A buy order |
| Sell| A sell order|
| Both| Both buy and sell orders (Does not apply to placing orders)|

## TradingPair

| Name| Description|
| ------------- |-------------|
| BTC| Bitcoin |
| USDT| Tether|
| DOGE| Dogecoin|
| LTC| Litecoin|
| BCH| Bitcoin Cash|