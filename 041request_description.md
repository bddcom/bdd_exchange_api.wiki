# Invocation Instruction
1. Link address for WebSocket: wss://socket.coinex.com/
1. API usage is based on plans in Websocket Protocol [JSON RPC](https://www.jsonrpc.org/specification_v1). Previous subscription will be cancelled if repeated 
   subscription is made for data of the same kind.
1. Not support mulit-market in websocket subscription.

## Request parameter description:
1. method: method, String.
1. params: parameter, Array.
1. id: Request id, Integer.

## Return value description
1. result: Json object, null for failure.
1. error: Json objesct, null for success, non-null for failure.
1. id: Request id, Integer.

## push value description
1. method: method, String
1. params: parameter, Array
1. id: Null