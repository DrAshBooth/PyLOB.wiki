# Instantiating and input

> **Superseded 2026-08-14.** This page documented the 2013 API and every
> signature on it has since changed. It is replaced by
> [**Usage walkthrough**](Usage-walkthrough).
>
> What changed, for anyone arriving here from old code or an old search result:
>
> | This page said | Today |
> | --- | --- |
> | `OrderBook()` | `OrderBook(tick_size=0.01)` — the default tick is `0.0001` |
> | `lob.processOrder(quote, verbose)` | `processOrder(quote, fromData=False, verbose=False)`, and the quote must carry `instrument` |
> | `lob.cancelOrder(side, idNum)` | unchanged, and `side` may be `None` |
> | `lob.modifyOrder(idNum, update)` | unchanged, but `side`, `qty` and `price` are all required keys |
> | `lob.getVolumeAtPrice(side, price)` | `getVolumeAtPrice(instrument, side, price)` |
> | `lob.getBestBid()` | `getBestBid(instrument)` — likewise `getBestAsk`, `getWorstBid`, `getWorstAsk` |
> | `print lob` | `lob.print(instrument)`, which both prints and returns the text |
>
> The recommended entry point is now `submit(tid, instrument, side, order_type,
> qty, price)`, which returns `(order, trades)`. The dict-quote API is kept and
> supported, but it is no longer the one to reach for.
>
> One addition with no equivalent here: a book handles **many instruments**,
> which is why every call above grew an `instrument` argument.
