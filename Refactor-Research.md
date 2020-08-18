Document per-exchange requirements
- authentication required
- single socket / multi-socket / per-socket limits
- subscription limits 

The goal of this research will be to determine how we can use a more generic base client and we can use composition to enable the required capabilities for an exchange.

- authenticate
- getSocket
- sendMessage
- message handling
- composite messages
- restRequests
- watcher (include ping/pong and heartbeat messages, allow better tune-ability)

Some features:
- emit raw message (possibly as third parameter) -> this will be useful for debugging
- emit `unhandled` message for debuugging -> this will be useful for seeing if anything is wrong



Poloniex 
- performs REST request on client initialization for market identifiers.
- treats some markets like rooms, subscribing to ticker, trades, and orderbook in a single call to the market feed

JEX 
- would benefit from event based pattern matching for subscribe as well as handling messages. It requires subscribing to `spotTrade`, `optionTrade`, or `contractTrade`. These emit similarly named events

Kucoin 
- limit of 100 subscriptions per socket
- asynchronous connection, REST provides a socket token

Bittrex 
- uses SignalR, requires an asynchronous connection
- batched tickers, subscribe to all markets
- supports heartbeat

#### Ping/Pong
- Coinex, Gateio, Kucoin, Liquid, OKEx
  - Coinex sends a ping every 30s
  - Gateio sends a pint every 30s
  - Kucoin sends a ping every 50s
  - Liquid sends a ping every 60s
  - OKEx sends a ping every 15s
  - uses `_beforeConnect` to attached event handlers for `connected`, `disconnected` and `closed` event handlers for startPing and stopPing
- Bibox, CEX, 
  - Bibox replies with a pong with identifier
  - CEX replies with an empty pong
  - Huobi replies with a pong with identifier

#### Heartbeat
  - Bittrex
    - subscribe to heartbeat
    - sends heartbeat every 5s, resets watcher
  - LedgerX
    - no subscribe required
    - sends heartbeat every 5s, resets watcher

#### Subscription Confirmation
  - Bittrex
    - subscription request has unique identifier
    - subscription response has unique identifier, success boolean, error code for failures


## General Thoughts
- convert this thing to typescript to make the refactor easier
- subscribe pushes subscriptions into central event subscriber for the client
- asynchronously acquire a connection which can be customized to meet the needs of the exchange
   - limits on subscriptions per socket
   - connection throttling
   - authentication (based on feed type)
- once a connection is provided for the subscription it can be placed into a "send" queue for the socket
- the send queue can customize behavior based on how the exchange works
   - throttling
   - batching
   - grouping
- event hooks??
- event handling is similar to a router

- subscription package should have unique identifier (for look up of failures)
  - subscription should be a state machine



