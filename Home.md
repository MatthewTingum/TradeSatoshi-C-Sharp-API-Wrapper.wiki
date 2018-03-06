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
| baseURL | The root address of TradeSatoshi's website including a slash after the TLD (https://tradesatoshi.com/) |
| apiKey | Your API key |
| apiSecret | Your API secret |


## Methods

### GetCurrencyList()
**Decription:**
Returns a list of all currencies available for trade.
```C#
Task<CurrencyList[]> GetCurrencyList()
```
