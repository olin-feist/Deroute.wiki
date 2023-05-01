Search requests are initiated by the browser extension and propagated to all connected peers. Upon receiving a search request for the first time, peers will process it on their [Local Search Engine](https://github.com/olin-feist/Deroute/wiki/Local-Search-Engine-Overview) to see if they have any relevant website urls to return back. Additionally, peers will propogate it on to their known peers. If they have received the search request recently (last 64 searches, configurable in [queue.mjs](https://github.com/olin-feist/Deroute/blob/main/Native/Holepunch/src/queue.mjs)), they will ignore it.

The search payload is built as follows:
```
 0: payload type
 1-65: original peer's public key
 65+: embedded search value in json format
```