# TradeSatoshi

```C#
public class TradeSatoshiAPI.TradeSatoshi
```

## Constructor

```C#
TradeSatoshi(string baseURL, string apiKey, string apiSecret)
```
| Parameter     | Description |
| ------------- |-------------|
| baseURL | Root address of TradeSatoshi's website including a slash after the TLD (https://tradesatoshi.com/) |
| apiKey | Your API key |
| apiSecret | Your API secret |


## Methods

### GetCurrencyList()

**Decription:**
Returns a list of all currencies available for trade.

```C#
Task<CurrencyList[]> GetCurrencyList()
```

**Returns:** [[ CurrencyList[] | entities#currencylist ]]



### GetTicker()

**Decription:**
Returns ticker data for a specified currency in a specified market.

```C#
Task<Ticker> GetTicker(string currency, TradingPair tradingPair)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |

**Returns:** [[ Ticker | entities#ticker ]]


### GetMarketHistory()

**Decription:**
Returns historical market data for a specified market.

```C#
Task<MarketHistory[]> GetMarketHistory(string currency, TradingPair tradingPair, int numRecords)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |
| numRecords | Number of historical data records to return |

**Returns:** [[ MarketHistory| entities#markethistory ]]


### GetMarketSummary()

**Decription:**
Returns summary data for a specified market.

```C#
Task<MarketSummary> GetMarketSummary(string currency, TradingPair tradingPair)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |

**Returns:** [[ MarketSummary| entities#marketsummary]]


### GetMarketSummaries()

**Decription:**
Returns summary data for a all markets.

```C#
Task<MarketSummary[]> GetMarketSummaries()
```

**Returns:** [[ MarketSummary[]| entities#marketsummary]]


### GetOrderBook()

**Decription:**
Returns order book data for a specified market.

```C#
Task<OrderBook> GetOrderBook(string currency, TradingPair tradingPair, OrderType orderType, int depth)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |
| orderType| Type of order (Buy, Sell, Both) |
| depth| Number of orders to return |

**Returns:** [[ OrderBook| entities#orderbook]]


### GetBalance()

**Decription:**
Returns user balance of a specified currency.

```C#
Task<Balance> GetBalance(string currency)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |

**Returns:** [[ Balance| entities#balance]]


### GetBalances()

**Decription:**
Returns user balance of all currencies.

```C#
Task<Balance[]> GetBalances()
```

**Returns:** [[ Balance[]| entities#balance]]

### GetOrder()

**Decription:**
Returns order data for a specified order ID.

```C#
Task<Order> GetOrder(long orderID)
```

| Parameter     | Description |
| ------------- |-------------|
| orderID| Order ID |

**Returns:** [[ Order| entities#order]]


### GetOrders()

**Decription:**
Returns order order data for a specified market.

```C#
Task<Order[]> GetOrders(string currency, TradingPair tradingPair, int count)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |
| count| Number of orders to return |

**Returns:** [[ Order[]| entities#order]]

### SubmitOrder()

**Decription:**
Places an order and returns data pertaining to the placed order.

```C#
Task<SubmitOrder> SubmitOrder(string currency, TradingPair tradingPair, OrderType orderType, double amount, double price)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |
| orderType| Type of order (Buy, Sell) |
| amount| Amount to buy or sell (in specified currency) |
| price| Price to buy or sell at (in Trading Pair) |

**Returns:** [[ SubmitOrder| entities#submitorder]]

### CancelOrder()

**Decription:**
Cancels an existing order and returns cancellation data

```C#
public async Task<CancelOrder> CancelOrder(CancelType cancelType, string orderID, string currency, TradingPair tradingPair)
```

| Parameter     | Description |
| ------------- |-------------|
| cancelType | Type of order(s) to cancel (Single, All Buys, All Sells, etc) |
| orderID | ID of the order to cancel |
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |

**Returns:** [[ CancelOrder| entities#cancelorder]]

### GetTradeHistory()

**Decription:**
Returns user trade history data for a specified market

```C#
Task<Order[]> GetTradeHistory(string currency, TradingPair tradingPair, int count, int pageNum)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| tradingPair | Currency pairing |
| count| Number of results to return |
| pageNum| Page number to begin retrieving data from |

**Returns:** [[ Order[]| entities#order]]

### GenerateAddress()

**Decription:**
Generates a wallet address for the specified currency and returns wallet data

```C#
Task<GenerateAddress> GenerateAddress(string currency)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |

**Returns:** [[ GenerateAddress| entities#generateaddress]]

### SubmitWithdraw()

**Decription:**
Requests a withdrawl of a specified currency and returns withdrawl data

```C#
Task<SubmitWithdraw> SubmitWithdraw(string currency, string address, double amount)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| address | Wallet address to recieve withdrawl |
| amount | Amount in currency to withdraw |

**Returns:** [[ SubmitWithdraw| entities#submitwithdraw]]

### GetDeposits()

**Decription:**
Returns deposit data for a specified currency

```C#
Task<Deposit[]> GetDeposits(string currency, int count)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| count | Number of results to return |

**Returns:** [[ Deposit[]| entities#deposit]]

### GetWithdrawls()

**Decription:**
Returns withdrawl data for a specified currency

```C#
Task<Withdrawl[]> GetWithdrawls(string currency, int count)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| count | Number of results to return |

**Returns:** [[ Withdrawl[]| entities#withdrawl]]


### SubmitTransfer()

**Decription:**
Transfers currency to a specified user

```C#
Task<Transfer> SubmitTransfer(string currency, string username, double amount)
```

| Parameter     | Description |
| ------------- |-------------|
| currency | Sign of the currency ("GRLC") |
| username | Username of recipient |
| amount | Amount of currency to transfer |

**Returns:** [[ Transfer| entities#transfer]]
