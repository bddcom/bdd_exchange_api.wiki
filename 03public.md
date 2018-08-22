# Acquire Currency List
* Request description: Acquire real-time currencies
* Request type: GET
* Signature required: No
* Request Url:http://api.patinfo.cn/public/currencies
* Example:
``````
# Request
GET http://api.patinfo.cn/public/currencies
# Response
{
    "status": 0,
    "data": [
        "USDT",
        "BTC",
        "ETH"
    ]
}

``````