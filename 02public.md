# Acquire Market List
* Request description: Acquire real-time market data
* Request type: GET
* Signature required: No
* Request Url:http://api.patinfo.cn/public/markets
* Example:
``````
# Request
GET http://api.patinfo.cn/public/markets
# Response
{
    "status": 0,
    "data": [
        "BTCUSDT",
        "ETHUSDT"
    ]
}
``````