ADAMANT InfoServices stores all rates in local database, which is updated from MOEX (fiat) and Coinmarketcap (crypto) with `refreshInterval` frequency.

## get

### Request

The only available endpoint is `get`, it allows to fetch latest available rates, all of them, or specific ones.

```
protocol://api.domain.com/get[?coin=list]
```

`coin` is optional argument, allowing to provide only specific tickers `list`, comma-separated.

### Response

`get` response format:

Response:
```
 {
 	"success": BOOLEAN,
 	"date": UNIXTIME_MS,
 	"result": {
 		"PAIR1": VALUE,
 		...,
 		"PAIR_N": 0.00000353
 	}
}
```

Types used:
- `BOOLEAN` — a boolean type, `true` or `false`
- `UNIXTIME_MS` — unixtime in ms. Divide by 1000 to get `unixtime` value
- `VALUE` — float ticker rate for `PAIR`. You should also expect values like `5.3e-7`

### Examples

Example to get all latest available tickers for ADM and CNY:

```
http://167.114.113.172:36668/get?coin=ADM,CNY
```

Response:
```
 {
 	"success": true,
 	"date": 1551646782431,
 	"result": {
 		"ADM/JPY": 0.01509405,
 		"ADM/BTC": 0.00000353,
 		"CNY/RUB": 9.8435,
 		...,
 		"USD/CNY": 6.69154772,
 		"BTC/CNY": 25792.65683239,
 	}
}
```

Example to get all latest available tickers for all coins:

```
http://167.114.113.172:36668/get
```

Response:
```
 {
 	"success": true,
 	"date": 1551646782431,
 	"result": {
 		"USD/RUB": 65.86825,
 		"RUB/USD": 0.01518182,
 		...,
 		"AT/ETH": 0.00002025,
 		"TUSD/ETH": 0.00761325
 	}
}
```
## getHistory

Получение ближайшей по дате записи к timestamp (sec)
### Request
```
/getHistory?timestamp=1557525409
```
Response:
```
 {
 	"success": true,
 	"date": 1551646782431,
 	"result": [{
            "date": 1551646782431,
            "currences":{
                "USD/RUB": 65.86825,
 		"RUB/USD": 0.01518182,
 		...,
 		"AT/ETH": 0.00002025,
 		"TUSD/ETH": 0.00761325
 	}]
}
```

Получение котировок в диапазоне _from_ - _to_ (sec). 
_limit_ - сколько последних записей в диапазоне отдать (не обязательный параметр, при его отсутствии массив будет содержать все записи диапазона). 
### Request
```
/getHistory?from=1557500093&to=1557500210&limit=10
```
Response:
```
 {
 	"success": true,
 	"date": 1551646782431,
 	"result": [{
            "date": 1551646782431,
            "currences":{
                "USD/RUB": 65.86825,
 		"RUB/USD": 0.01518182,
 		...,
 		"AT/ETH": 0.00002025,
 		"TUSD/ETH": 0.00761325
 	}, 
         {....},
         {....}
         ]
     }
```
All requests `/getHistory` may has field `&coin=ADM`.
